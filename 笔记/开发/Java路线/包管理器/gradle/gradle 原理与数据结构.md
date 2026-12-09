# gradle 原理与数据结构

![磁盘上到底存了什么](Z:/Public/images/gradle-cache-layout.svg)

Gradle 的行为最终落在三类磁盘状态上：用户级缓存、项目级缓存、构建产物。理解它们的布局，能解释大部分「为什么没命中缓存」「为什么清不干净」的问题。

## 守护进程

### 它在做什么

`./gradlew build` 启动的不是一次性的 JVM，而是一个常驻的守护进程。它保留 JIT 编译后的代码、脚本的编译结果、依赖图的缓存，所以第二次构建快很多。

### 进程的取舍

守护进程默认 3 小时空闲后退出，内存不够时可以 `--no-daemon` 强制单次进程。CI 里通常加 `--no-daemon`，因为流水线机器只跑一次，常驻进程没有收益，反而占内存。

JVM 参数（`org.gradle.jvmargs`）不同的构建不能共用守护进程，Gradle 会另起一个。同一台机器上出现多个守护进程，多数是参数不一致。

```bash
./gradlew --status    # 看有哪些守护进程，各自状态
./gradlew --stop      # 全部停掉
```

### 单次守护进程

`--no-daemon` 实际启动的是一个「单次使用」的进程，仍然走同样的初始化流程，只是结束后退出。它比守护进程慢在启动与预热，不是完全不同的路径。

## 构建的三个阶段与内部对象

### 初始化

读 `settings.gradle.kts`，构建 `Settings` 对象，确定项目树。这一步会创建 `BuildLayout`，决定缓存目录、构建目录、根目录。

### 配置

对每个项目执行 `build.gradle.kts`，生成 `ProjectInternal` 对象，注册任务与配置。阶段结束时得到 `TaskGraph`。

这一阶段的所有 `dependencies {}`、`tasks.register` 都是在构造对象，不是在执行。脚本里写 `println` 会在每次构建时打印，就是这个原因。

### 执行

`TaskGraph` 被交给执行器，按拓扑序执行。每个任务执行前走一遍「up-to-date 判定」，执行后写快照。

### configuration cache 存的是什么

它把 `TaskGraph` 与配置阶段产生的所有值序列化成一个文件，存在项目 `.gradle/configuration-cache/` 下。下次构建如果脚本、属性、输入没变，直接反序列化执行。

序列化要求所有值可序列化，所以脚本里持有不可序列化的对象（文件句柄、网络连接、`Project` 引用）会让缓存失效。

## 依赖解析

### 元数据的优先级

Gradle 解析一个模块时，先找 Gradle Module Metadata（`.module` 文件），找不到再退回 POM。`.module` 里有变体与属性，POM 里只有 scope，所以能拿到 `.module` 时解析更精确。

### 缓存里的两级结构

`caches/modules-2/files-2.1/<group>/<module>/<version>/<sha1>/<file>` 是产物，按内容哈希分目录。`caches/modules-2/metadata-<n>/<group>/<module>/<version>/*.bin` 是元数据索引。

哈希分目录的好处是同一个文件只存一份，不同版本共用。坏处是手工找文件很麻烦，通常用 `find` 或 `--info` 里的路径。

### 解析顺序

仓库按 `repositories {}` 里的声明顺序找，第一个命中的赢。`content {}` 过滤可以把某些组限制在特定仓库，减少请求。

版本选择默认取最高，冲突解决没有回溯，与 Maven 类似。区别在于 Gradle 会把「为什么选这个版本」记录下来，`dependencyInsight` 能完整回溯。

## 缓存目录

### 用户级

```text
~/.gradle/
├── caches/
│   ├── modules-2/         下载缓存与元数据
│   ├── transforms-3/      转换产物，如解压后的 jar
│   ├── build-cache-1/     本地构建缓存
│   ├── jars-9/            生成的 jar 缓存
│   └── journal-1/
├── jdks/                  toolchain 下载的 JDK
├── wrapper/dists/         Wrapper 下载的发行版
├── daemon/                守护进程日志
└── init.d/                全局初始化脚本
```

`init.d/` 里的脚本对所有构建生效，企业环境常用它统一配镜像与缓存。

### 项目级

`<project>/.gradle/` 存文件监听状态、任务历史、configuration cache。它跟项目目录走，删掉只会让下次构建变慢，不会丢产物。

`<project>/build/` 是产物目录，`clean` 删的就是它。

### 哪些能删

`modules-2` 删了要重下，`transforms` 删了会重算，`build-cache-1` 删了只是丢缓存。`jdks` 删了下次 toolchain 会重新下载。清空间时优先删 `build-cache-1` 与 `transforms`。

## toolchain 与 JDK 探测

### 探测顺序

Gradle 先看 `org.gradle.java.installations.paths`，再扫常见安装目录（注册表、`/usr/lib/jvm`、`JAVA_HOME`），最后看 `org.gradle.java.installations.fromEnv` 指定的环境变量。

### 自动下载

没有合适的 JDK 时，如果配了 `foojay-resolver` 或显式下载源，Gradle 会下载到 `~/.gradle/jdks/`。内网环境要关掉自动下载，改用 `paths` 指定本地 JDK，否则构建会卡在下载超时上。

### 与构建缓存的关系

不同 JDK 编译出的 class 文件可能不同，所以 JDK 版本是构建缓存键的一部分。升级 JDK 后缓存全部失效，这是预期行为。

## 构建缓存键

### 由什么组成

任务类型、任务路径、输入文件的哈希（含路径敏感性设置）、输出声明、JVM 版本、操作系统相关属性、以及任务类实现的哈希。

任何一个变了，缓存键就变。这也是为什么「改了一行注释导致全量重编」有时会发生：注释在源文件里，源文件哈希变了。

### 远程缓存

`HttpBuildCache` 把键值对存在 HTTP 服务上，团队共享。键相同就能命中，与机器无关。限制是产物必须可序列化且无副作用，否则会把错误结果扩散到整个团队。

### 排查未命中

```bash
./gradlew build --info
```

输出里搜 `Caching disabled` 与 `Build cache key for task`。前者说明任务不可缓存，后者给出键，可以对照两次构建的键看哪部分变了。

## 一条排查路径

构建慢或行为异常时，按这个顺序：

1. `./gradlew --status` 看守护进程是否复用。
2. `./gradlew build --profile` 看哪个任务最慢。
3. `--info` 看任务是否 `UP-TO-DATE`，未命中的原因。
4. `./gradlew -m build` 确认任务图符合预期。
5. 最后才清缓存，且只清 `build-cache-1` 与 `transforms`。
