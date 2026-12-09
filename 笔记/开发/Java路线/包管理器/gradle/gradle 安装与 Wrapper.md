# gradle 安装与 Wrapper

Gradle 的安装比 Maven 多一件事：版本要和项目对齐。Maven 的版本通常由机器决定，Gradle 的版本由项目决定，靠 Wrapper 固定在仓库里。这个差别决定了团队协作时不会出现「我的 Maven 是 3.6，你的是 3.9」这类问题。

## 装之前

### JDK

Gradle 8.5 起要求 JDK 8 及以上运行，8.10 起对 JDK 8 的支持移到了更旧的发行版。实际项目多用 JDK 17 或 21。编译目标由 toolchain 或 `sourceCompatibility`/`targetCompatibility` 决定，与运行 Gradle 的 JDK 解耦。

### 磁盘与缓存位置

Gradle 的用户级目录默认在 `~/.gradle`，里面有下载缓存、JDK、构建缓存、守护进程日志。这个目录可以长到几个 G，挪到别的盘用 `GRADLE_USER_HOME` 环境变量或 `-g` 参数。

### 要不要全局安装

只为开发某个项目，可以不装全局 Gradle：仓库里有 `gradlew`，它会自己下载对应版本。全局安装的意义在于方便初始化新项目（`gradle init`）和排查工具本身的问题。

## 安装 Gradle

### 手工解压

下载 `gradle-8.x-bin.zip`，解压到 `C:\Gradle` 这类短路径，把 `bin` 加进 `PATH`。发行版有 `-bin` 与 `-all` 两种，后者带源码与文档，IDE 索引源码时用得上。

```powershell
gradle -v
```

输出会列出 Gradle 版本、Kotlin 与 Groovy 版本、JVM、操作系统。

### 包管理器

`winget install Gradle.Gradle`、`brew install gradle`、`sdk install gradle` 都可以。包管理器装出来的版本更新慢，需要新版本时还是手工解压或改 Wrapper。

### 用 Wrapper 代替安装

已有项目直接：

```bash
./gradlew -v
```

第一次执行会按 `gradle-wrapper.properties` 下载发行版，存放在 `~/.gradle/wrapper/dists/`。这一步需要网络，离线环境要预先把发行版拷进去。

## Wrapper

### 三个文件

```text
gradle/wrapper/gradle-wrapper.properties
gradle/wrapper/gradle-wrapper.jar
gradlew
gradlew.bat
```

`gradlew` 是引导脚本，读 properties 决定下载哪个版本，校验后启动。`gradle-wrapper.jar` 是引导代码，必须提交。

### properties 的字段

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.10.2-bin.zip
# distributionSha256Sum=<该发行版 zip 的 sha256，从官方校验页取>
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

`distributionSha256Sum` 是可选的，写上能防止下载被篡改或损坏。`validateDistributionUrl` 默认开启，用来挡住畸形 URL。`networkTimeout` 在慢网络下可以调大。

上面那段示例里的 sha256 是示意，实际值要从官方校验页取，写错会导致 Wrapper 直接拒绝启动。

### 升级 Wrapper

```bash
./gradlew wrapper --gradle-version 8.10.2
./gradlew wrapper --gradle-version 8.10.2 --distribution-type all
```

执行两遍是官方建议：第一遍换版本，第二遍让新版本的脚本重写 `gradlew` 与 `gradle-wrapper.jar`，保证引导脚本与发行版匹配。

### 校验与离线

`--gradle-distribution-sha256-sum` 可以在运行时校验。完全离线时，把 `distributionUrl` 改成 `file:///...` 指向内网镜像的 zip，或提前把 dists 目录拷好。

## toolchain 与 JDK

### 声明 toolchain

```kotlin
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}
```

Gradle 会去找本机已安装的 17，找不到就按配置下载（需要 `foojay-resolver` 插件或显式指定下载源）。这比手工切 `JAVA_HOME` 稳定，CI 与本地行为一致。

### 本机已有 JDK 的登记

Gradle 自动扫描常见安装路径。装在非标准位置时，在 `gradle.properties` 里写：

```properties
org.gradle.java.installations.paths=C:\\Java\\jdk-17,C:\\Java\\jdk-21
org.gradle.java.installations.auto-detect=true
```

`auto-download=false` 可以关掉自动下载，避免在内网里卡在下载环节。

### 编译目标与 toolchain 的关系

toolchain 决定用哪个 JDK 编译，`sourceCompatibility` 决定语法级别，`targetCompatibility` 决定 class 文件版本。三者都设成同一个值最省心，混设会得到「编译通过但运行报 `UnsupportedClassVersionError`」。

## 配置与自检

### gradle.properties

```properties
org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=512m
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
```

这四行是性能相关的最常用配置。`jvmargs` 要给守护进程足够内存，否则大项目会 OOM；`parallel` 与 `caching` 默认关闭，开了才有收益；`configuration-cache` 在 8.x 里已可用，老项目可能要先修脚本。

### 自检命令

```bash
./gradlew -v                        # 版本与 JVM
./gradlew --version                 # 同上，详细些
./gradlew help                      # 能跑通说明项目可配置
./gradlew tasks --all               # 看所有任务
./gradlew projects                  # 看项目结构
```

`./gradlew help` 失败说明配置阶段有问题，此时任何任务都跑不了，先修脚本。

### 环境变量

`GRADLE_USER_HOME` 改用户目录，`GRADLE_OPTS` 传 JVM 参数，`JAVA_HOME` 在没配 toolchain 时决定用哪个 JDK。三者优先级：命令行 `-g` > `GRADLE_USER_HOME` > 默认。
