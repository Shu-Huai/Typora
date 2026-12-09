# gradle 多项目构建

多模块项目的组织方式，Gradle 给了比 Maven 更多的自由度，代价是要自己决定「共享配置放在哪」。这一步没设计好，脚本会随模块数增长而失控。

## settings 与项目结构

### 声明项目

```kotlin
// settings.gradle.kts
rootProject.name = "shop"
include("common", "order", "payment")
include("services:order-api")
```

`include` 里用冒号表示嵌套，`services:order-api` 对应磁盘上的 `services/order-api`。项目路径与目录结构默认一致，也可以用 `project(":x").projectDir = file("...")` 改。

### 目录形态

```text
shop/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle/libs.versions.toml
├── common/build.gradle.kts
├── order/
│   ├── build.gradle.kts
│   └── order-api/
└── payment/build.gradle.kts
```

根项目可以有 `build.gradle.kts`，也可以没有。只有 `settings.gradle.kts` 时，根项目仍存在，只是没有任务。

### 项目间依赖

```kotlin
// order/build.gradle.kts
dependencies {
    implementation(project(":common"))
}
```

用 `project(":路径")` 引用，Gradle 会建立项目依赖，自动保证构建顺序，并把对应产物放进 classpath。

## 共享配置的三种做法

### allprojects 与 subprojects

```kotlin
subprojects {
    apply(plugin = "java")
    group = "com.example"
    java { toolchain { languageVersion = JavaLanguageVersion.of(17) } }
}
```

写起来最短，问题是所有子项目被迫接受同样的配置，且 `subprojects` 块在根项目的脚本里执行时，子项目脚本可能还没配置，容易踩顺序。新项目不建议用。

### 根项目的 plugins 加 apply false

```kotlin
// 根 build.gradle.kts
plugins {
    java apply false
    id("org.springframework.boot") version "3.4.1" apply false
}
```

根项目只声明插件与版本，不应用；子项目写 `plugins { java }` 时就能拿到同一个版本。这是官方推荐的版本统一方式，避免每个子项目重复写版本号。

### 约定插件

真正规模化的做法是把共享逻辑写成插件，放在 `build-logic/` 这个独立构建里，通过 `pluginManagement { includeBuild("build-logic") }` 引入。子项目只需要一行 `id("shop.java-conventions")`。

好处是逻辑有类型、可测试、可复用；坏处是初次搭建有学习成本，模块少于五个时收益不明显。

## 版本目录

### libs.versions.toml

```toml
[versions]
spring = "6.2.0"
junit = "5.11.4"

[libraries]
spring-core = { module = "org.springframework:spring-core", version.ref = "spring" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }

[plugins]
spring-boot = { id = "org.springframework.boot", version = "3.4.1" }
```

脚本里用 `libs.spring.core`、`libs.plugins.spring.boot` 引用，IDE 有补全，改版本只改一处。

### 生成的访问器

`libs` 是按 TOML 的键生成的类型安全访问器，键名里的短横线会变成点。`[libraries]` 里的 `spring-core` 在脚本里是 `libs.spring.core`。

### 与 platform 的分工

版本目录管「声明时写什么版本」，`platform` 管「解析时最终用哪个版本」。两者可以一起用：目录里只写依赖，不写版本，版本由 BOM 决定。

## 构建逻辑复用

### buildSrc

`buildSrc/` 是一个独立的 Gradle 构建，编译产物自动加到所有项目脚本的 classpath。适合放少量工具函数与常量。

缺点是任何改动都会导致整个构建的配置缓存失效，且它与主构建的 Gradle 版本耦合。规模上去之后应迁移到 `build-logic`。

### convention plugin 的骨架

```kotlin
// build-logic/src/main/kotlin/shop.java-conventions.gradle.kts
plugins { java }
java { toolchain { languageVersion = JavaLanguageVersion.of(17) } }
dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.11.4")
}
tasks.test { useJUnitPlatform() }
```

子项目脚本只剩：

```kotlin
plugins { id("shop.java-conventions") }
```

新增模块的成本从「复制三十行配置」变成「写一行」。

### 复合构建

`includeBuild` 可以引入另一个独立仓库作为构建的一部分，改那边的代码能直接生效，适合多仓库协作。代价是构建变慢，且依赖关系变成隐式的。

## 常见问题

### 子项目找不到根项目的配置

根项目 `build.gradle.kts` 里的 `subprojects` 块在子项目脚本执行前运行，有时候顺序不对。用 `configure(subprojects)` 或者干脆改用约定插件。

### 插件版本冲突

根项目应用了插件 A 的 1.0，子项目应用了 2.0，Gradle 会按类路径上先出现的算，行为不可预测。统一用根项目的 `plugins` 块声明版本，子项目只写 `id` 不加版本。

### 项目依赖与模块坐标混用

`implementation(project(":common"))` 让 Gradle 用源码构建；`implementation("com.example:common:1.0")` 用仓库里的 jar。同一个模块两种写法同时存在时，可能出现版本不一致。多模块仓库内统一用 `project(...)`。

### 构建缓存跨项目污染

并行构建时，两个项目往同一个输出目录写文件，缓存会记录错误的产物。检查 `outputs` 是否指向共享目录，`build/` 下每个模块应各自独立。
