# gradle 总览

![Gradle](Z:/Public/images/logo-gradle.svg)

Gradle 2007 年出现，定位很明确：既要 Maven 的约定与依赖管理，又不要 XML 的表达力天花板。它用 Groovy 或 Kotlin 写构建脚本，把「构建」建模成任务图，靠输入输出快照决定哪一步可以跳过。

本文按 Gradle 8.x 的语义写。本机没有安装 Gradle，命令部分只写稳定参数，没有逐条实测。

## 它把构建当成什么

### 任务图

Gradle 不看「阶段」，看任务。`compileJava`、`processResources`、`jar`、`test` 都是任务，任务之间有依赖关系，构成一张有向无环图。执行 `./gradlew build` 时，Gradle 先算出这张图，再按拓扑序执行。

这与 Maven 的阶段模型是根本差异：Maven 的阶段是固定的 23 个槽位，插件往里挂；Gradle 的任务可以任意增删，插件贡献的也只是任务。

### 三个阶段

![三个阶段，脚本只在中间那一段执行](Z:/Public/images/gradle-build-phases.svg)

初始化读 `settings.gradle(.kts)`，确定有哪些项目；配置阶段执行所有构建脚本，把任务注册出来并算图；执行阶段才真正跑任务动作。

关键点在第二段：构建脚本在每次构建时都会完整执行一遍，不是「声明一下就好了」。所以脚本里写耗时操作会拖慢每次构建，这也是 configuration cache 要解决的问题。

### 增量与缓存

每个任务可以声明输入与输出。Gradle 在执行前比对输入的哈希与上次的快照，没变就跳过，日志显示 `UP-TO-DATE`。本地构建缓存（`--build-cache`）还能跨项目、跨机器复用产物，日志显示 `FROM-CACHE`。

Maven 只有编译期的增量，Gradle 把「跳过」做成了任务级的一等能力，这是它在大项目上快的主要原因。

## 三个核心对象

### Project

一个 `Project` 对应一个模块，有 `build.gradle.kts`。根项目加上 `include` 进来的子项目构成一次构建的集合。

### Task

任务是可执行单元，有名字、类型、依赖、输入输出。自定义任务就是继承 `DefaultTask` 或者在 `tasks.register` 里写 lambda。

```kotlin
tasks.register("printVersion") {
    val v = project.version.toString()
    doLast { println("version = $v") }
}
```

`register` 是惰性注册，只有被需要时才创建对象；`create` 是立即创建。大项目里前者能明显减少配置阶段开销。

### Plugin

插件往项目里加任务、加配置、加扩展。应用一个插件就是一行 `plugins { java }`。`java` 插件贡献了 `compileJava`、`test`、`jar` 这一整套，以及 `implementation` 等配置。

## DSL 与 Wrapper

### Groovy 还是 Kotlin

两种 DSL 能力等价，Kotlin DSL（`.kts`）有类型检查与 IDE 补全，编译稍慢；Groovy DSL 写起来短，动态错误要到运行时才暴露。新项目用 Kotlin DSL 是当前的主流选择。

### Wrapper 是必需项

`gradlew` 与 `gradle/wrapper/` 一起提交进仓库，任何人克隆后不用装 Gradle 就能构建，版本由 `gradle-wrapper.properties` 里的 `distributionUrl` 决定。这条约定让「构建工具版本」跟代码一起被版本控制，比 Maven 靠文档约定 `MAVEN_HOME` 可靠。

### 版本目录

`gradle/libs.versions.toml` 集中声明依赖版本，脚本里用 `libs.spring.core` 引用。它是 Gradle 官方推荐的依赖版本管理方式，比在脚本里散落字符串好维护。

## 边界

Gradle 不自带 JDK，靠 `JAVA_HOME` 或 toolchain 指定。toolchain 机制能自动下载缺失的 JDK，这一点比 Maven 的 toolchains 更进一步，代价是首次构建要下载几百兆。

它也不是包管理器的替代品。依赖仍然来自 Maven 仓库或 Ivy 仓库，Gradle 只负责解析与缓存。

配置阶段的开销是它的固有成本。脚本越复杂，配置越慢，这也是为什么大项目都在推 configuration cache。

## 文档地图

- [[gradle 安装与 Wrapper]]：装 Gradle、配 Wrapper、管 JDK。
- [[gradle 核心概念]]：Project、Task、Plugin、Configuration 四个对象。
- [[gradle 依赖管理]]：配置、变体、平台、冲突与锁。
- [[gradle 任务与增量构建]]：任务图、输入输出、两种缓存。
- [[gradle 多项目构建]]：settings、子项目、约定插件。
- [[gradle 命令速查]]：按场景分组的命令。
- [[gradle 原理与数据结构]]：守护进程、缓存目录、解析器。
- [[gradle 实战与排错]]：容器、CI、常见报错。

如果只关心「怎么把项目跑起来」，读前两篇；要判断构建为什么慢，直接看任务与增量构建那篇。
