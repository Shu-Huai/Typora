# gradle 核心概念

Gradle 的脚本看起来是配置，实际上是程序。理解这一点，才能明白为什么同样的写法有时生效有时不生效，以及为什么配置阶段的开销值得单独优化。

## Project 与 Settings

### 两个根对象

`settings.gradle.kts` 里的 `settings` 对象，决定「这次构建包含哪些项目」；每个项目自己的 `build.gradle.kts` 里的 `project` 对象，决定「这个项目怎么构建」。

```kotlin
// settings.gradle.kts
rootProject.name = "demo"
include("app", "lib")

// build.gradle.kts
plugins { java }
group = "com.example"
version = "1.0.0"
```

`include` 写的是目录名，可带嵌套路径 `include("services:order")`，对应 `services/order/`。

### 默认布局

应用 `java` 插件后，源码位置固定：`src/main/java`、`src/main/resources`、`src/test/java`、`src/test/resources`，产物进 `build/`。要改就配 `sourceSets`：

```kotlin
sourceSets {
    main {
        java.srcDirs("src/main/kotlin", "generated/java")
    }
}
```

### project 对象的属性

`group`、`version`、`description` 是构件坐标，打包与发布时用到。`project.name` 默认取目录名，`settings` 里的 `rootProject.name` 改的是根项目名。

## Task

### 任务的三要素

名字、类型、动作。名字在项目内唯一，类型决定有哪些属性与默认行为，动作是 `doLast`/`doFirst` 里的代码。

```kotlin
tasks.register<Copy>("copyDocs") {
    from("docs")
    into(layout.buildDirectory.dir("docs"))
}
```

这里用的是已有类型 `Copy`，它自带输入输出声明与增量支持。自己写 `DefaultTask` 时，增量要自己声明。

### 任务之间的四种关系

`dependsOn`：必须先执行。
`mustRunAfter`：顺序约束，只在两者都执行时生效。
`shouldRunAfter`：更弱的顺序建议，冲突时可被忽略。
`finalizedBy`：前者结束后无论如何都执行后者，适合清理。

这四者的区别在并行构建与失败场景下才有实际影响，日常只需要 `dependsOn`。

### 惰性注册

`tasks.register` 只在任务被需要时创建对象，`tasks.create` 立即创建。大项目有上千个任务时，惰性注册能显著缩短配置时间。同理，`providers` 与 `Property` 也是惰性的，取值时才计算。

```kotlin
val versionFile = layout.projectDirectory.file("version.txt")
val appVersion = providers.fileContents(versionFile).asText
```

上面这段在配置阶段不读文件，只有 `appVersion.get()` 被调用时才读。

### 任务属性的三种注解

`@Input`、`@OutputDirectory`、`@Internal` 决定任务是否参与增量与缓存。写错注解的后果是「该跳过的没跳过」或「不该跳过的被跳过」，后者更危险。

## Plugin

### 应用插件

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.4.1"
}
```

第一行是核心插件，不需要版本；第二行是社区插件，从插件门户或仓库解析。`plugins {}` 块必须在脚本最前面，不能包在条件里。

老写法 `apply(plugin = "...")` 仍可用，没有类型安全，新项目不要用。

### 插件做了什么

以 `java` 插件为例，它贡献了：`compileJava`、`processResources`、`classes`、`jar`、`test`、`build` 等任务；`implementation`、`api`、`testImplementation` 等配置；`java {}`、`testing {}` 等扩展；以及默认的目录布局。

理解插件就是理解这些贡献，出问题时用 `./gradlew tasks` 与 `./gradlew dependencies` 看实际结果。

### buildSrc 与约定插件

多个项目共享构建逻辑时，把代码放进 `buildSrc/`，它会在构建开始前被编译，脚本里可以直接用。更规范的方式是写约定插件（convention plugin），放在 `build-logic` 这类独立构建里，通过 `includeBuild` 引入。

约定插件的好处是逻辑可测试、可复用，坏处是初次搭建的学习成本。项目超过五个模块就值得做。

## Configuration

### 配置是什么

一个 configuration 是一组依赖的集合，有名字、有属性、可被解析。`implementation`、`compileOnly`、`runtimeOnly`、`testImplementation` 都是配置。

```kotlin
dependencies {
    implementation("org.springframework:spring-core:6.2.0")
    testImplementation("org.junit.jupiter:junit-jupiter:5.11.4")
}
```

### 可解析与可声明

有些配置只用于声明（`implementation`），有些可以被解析成文件集合（`compileClasspath`、`runtimeClasspath`）。`./gradlew dependencies --configuration runtimeClasspath` 看的是后者。

这个区分很重要：给 `implementation` 加属性没有意义，因为它不参与解析；变体选择发生在解析时，看的是 `compileClasspath` 的属性。

### 配置的继承

`testImplementation` 继承 `implementation`，所以主代码的依赖在测试里也能用。`api` 与 `implementation` 的区别在于是否暴露给下游，写库时才有意义。

## 脚本与 API

### 脚本就是 Kotlin/Groovy 代码

可以在里面写函数、循环、条件、读文件。这份自由带来两个后果：配置阶段可能变慢，configuration cache 可能失效。

判断标准很简单：这段代码在每次构建时都必须执行吗？如果是「声明」，放配置阶段；如果是「做事」，放进任务动作。

### 扩展与约定

插件通过 extension 暴露配置入口，比如 `java { }`、`springBoot { }`。写自己的插件时，用 `extensions.create` 注册，脚本里就能用同样的方式配置。

### Provider 与惰性

`Provider<T>` 是一个延迟计算的容器，`map`、`flatMap`、`zip` 可以组合。任务输入用 Provider 表达，Gradle 才知道依赖关系，才能正确排序与缓存。直接传 `String` 或 `File` 会丢失这层信息。
