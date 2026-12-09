# gradle 依赖管理

![同一个依赖，编译和运行拿到的东西可能不同](Z:/Public/images/gradle-variants.svg)

Gradle 的依赖模型比 Maven 复杂一层：它区分「声明依赖的配置」与「解析依赖的配置」，还引入了变体与属性的概念。理解这一层，才能解释为什么 `implementation` 里的库在编译期看不到某些类。

## 配置与声明

### 常用配置

| 配置 | 参与编译 | 参与运行 | 暴露给下游 |
| --- | --- | --- | --- |
| `implementation` | 是 | 是 | 否 |
| `api` | 是 | 是 | 是（仅库项目） |
| `compileOnly` | 是 | 否 | 否 |
| `runtimeOnly` | 否 | 是 | 否 |
| `testImplementation` | 测试编译 | 测试运行 | 否 |
| `annotationProcessor` | 编译期处理器 | 否 | 否 |

`api` 只有应用了 `java-library` 插件才有，`java` 插件里没有这个配置。这是很多人写库时踩的第一个坑。

### 为什么默认是 implementation

`implementation` 的依赖不出现在下游的编译类路径上，下游不会因为你的库换了一个传递依赖而被迫跟着改。这是 Gradle 相对 Maven 的一个改进：Maven 的 `compile` 会把整棵传递树暴露给下游。

代价是下游如果需要某个类型，必须自己声明。写库时如果公开 API 里出现了某个第三方类型，那个依赖就必须是 `api`，否则下游编译不过。

### 声明方式

```kotlin
dependencies {
    implementation("com.google.guava:guava:33.3.1-jre")
    implementation(project(":lib"))
    implementation(files("libs/local.jar"))
    implementation(platform("org.springframework.boot:spring-boot-dependencies:3.4.1"))
}
```

四种来源：远程坐标、项目、本地文件、平台（BOM）。文件依赖不参与冲突解决，也不会被传递，只能自己保证版本。

## 传递与冲突

### 默认策略

同一个模块出现多个版本时，Gradle 默认选**最高版本**，与 Maven 的「最近者优先」相反。这条差异经常导致从 Maven 迁过来后行为变化。

```bash
./gradlew dependencyInsight --dependency guava --configuration runtimeClasspath
```

这条命令会打印：哪些路径引入了它、每个路径要求的版本、最终选了哪个、为什么。

### 强制与替换

```kotlin
configurations.all {
    resolutionStrategy {
        force("com.google.guava:guava:32.1.3-jre")
        eachDependency {
            if (requested.group == "commons-logging") {
                useTarget("org.slf4j:jcl-over-slf4j:2.0.16")
            }
        }
    }
}
```

`force` 无条件覆盖版本，`eachDependency` 按规则改写坐标。前者简单粗暴，后者适合统一替换某个废弃库。

### 排除

```kotlin
implementation("com.example:sdk:2.0") {
    exclude(group = "commons-logging", module = "commons-logging")
}
```

也可以对某个配置全局排除，但要小心把真正需要的依赖也排掉。

### 拒绝与冲突失败

`resolutionStrategy.failOnVersionConflict()` 让多版本共存直接失败，适合要求严格的项目。`dependencySubstitution` 可以在不改 POM 的情况下替换整个模块，常用于把内部快照换成发布版。

## 变体选择

### 属性匹配

Gradle 在解析时会看每个候选变体的属性，包括 `usage`（`java-api` 或 `java-runtime`）、`org.gradle.jvm.version`、`org.gradle.category` 等。请求方用配置的属性去匹配，匹配不上就失败。

典型报错：

```text
No matching variant of com.example:lib:1.0 was found.
The consumer was configured to find a library for use during runtime,
compatible with Java 17, preferably optimized for standard JVM...
```

这段信息已经把匹配条件列全了，逐条对照即可。最常见的原因有两个：库要求的 JVM 版本高于当前 target，或者库只发布了 Android 变体。

### 为什么编译和运行拿到的依赖不同

`compileClasspath` 的 `usage` 是 `java-api`，`runtimeClasspath` 是 `java-runtime`。库可以给这两个变体声明不同的依赖：编译期需要注解处理器，运行期需要具体实现。这就是「同一个依赖，编译和运行拿到的东西可能不同」的机制。

### 平台属性

Kotlin 多平台项目会声明 `org.jetbrains.kotlin.platform.type` 等属性，Java 项目解析 KMP 库时可能因为平台属性缺失而不匹配。解决方式是加 `kotlin("jvm")` 这类适配插件，或者在依赖上显式指定 `attributes`。

## 平台与约束

### platform 与 enforcedPlatform

```kotlin
implementation(platform("org.springframework.boot:spring-boot-dependencies:3.4.1"))
implementation(enforcedPlatform("com.fasterxml.jackson:jackson-bom:2.18.2"))
```

`platform` 只提供版本建议，你的显式声明可以覆盖；`enforcedPlatform` 强制使用平台里的版本，覆盖无效。前者适合一般项目，后者适合需要严格一致的场景。

### 约束

```kotlin
dependencies {
    constraints {
        implementation("com.google.guava:guava") {
            version { strictly("33.3.1-jre") }
            because("统一到 33.x 以避开 CVE-2023-2976")
        }
    }
}
```

`constraints` 不引入依赖，只约束版本。`strictly` 是硬性要求，`require` 是默认，`prefer` 是建议，`reject` 显式排除某些版本。`because` 会出现在 `dependencyInsight` 的输出里，是给未来的自己看的注释。

### 富版本与动态版本

`1.+`、`latest.release`、`[1.0,2.0)` 都支持，但不推荐用于生产构建：结果不稳定，缓存失效频繁。需要动态版本时，用 `--refresh-dependencies` 配合锁文件。

## 锁与验证

### 依赖锁

```bash
./gradlew dependencies --write-locks
```

生成 `gradle.lockfile`，记录每个配置解析出的精确版本。之后构建默认使用锁文件，版本变化会导致失败并提示重新生成。开启方式是在 `dependencyLocking` 里配置要锁的配置。

锁文件在 application 项目里价值大，在库项目里要谨慎：锁住版本会限制下游的选择。

### 依赖验证

```bash
./gradlew --write-verification-metadata sha256 help
```

生成 `gradle/verification-metadata.xml`，记录每个产物的校验和。之后任何未被记录的产物都会导致构建失败，这是防供应链攻击的手段。升级依赖时要重新生成，维护成本不低，适合对安全敏感的项目。

### 仓库声明

```kotlin
repositories {
    mavenCentral()
    google()
    maven {
        url = uri("https://nexus.example.com/repository/maven-public/")
        credentials { ... }
        content { includeGroup("com.example") }
    }
}
```

`content` 过滤能让 Gradle 只在需要的仓库里找某个组，减少无谓请求，也避免同名包被错误仓库命中。私服在前、公共仓库在后是常规顺序。
