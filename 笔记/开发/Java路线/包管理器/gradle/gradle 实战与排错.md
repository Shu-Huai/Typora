# gradle 实战与排错

Gradle 的报错通常长、信息量大，但结论藏在最后几行。这一篇按「先分层、再看现象」组织，最后给一张按关键字查的表。

## 排错的分层

### 三个阶段对应三类问题

配置阶段失败：脚本语法错误、插件找不到、属性缺失。表现为任何任务都跑不了，`./gradlew help` 直接报错。

执行阶段失败：任务动作抛异常、测试失败、编译错误。表现为具体任务名加错误信息。

环境层失败：网络、JDK、磁盘、权限。表现可能是任一层，但换个项目也复现。

判断方法：`./gradlew help` 能过说明配置阶段没问题；`./gradlew -m build` 能打出任务图说明任务依赖没写错；剩下就是执行与环境。

### 一个例子

现象：`Could not resolve all files for configuration ':app:compileClasspath'`。

先看冒号后面的配置名，说明是编译期解析失败。往下看 `Could not find com.example:lib:1.0`，说明产物没找到。此时查三处：仓库是否声明了 `com.example` 这个私服、私服里是否真的有这个版本、`content {}` 过滤是否把它挡在了别的仓库外。

## 网络与私服

### 认证

私服的账号密码写在 `repositories` 的 `credentials` 里，或者 `gradle.properties` 里引环境变量。不要把密码写进脚本提交。

```kotlin
maven {
    url = uri("https://nexus.example.com/repository/maven-public/")
    credentials {
        username = providers.gradleProperty("nexusUser").get()
        password = providers.gradleProperty("nexusPass").get()
    }
}
```

`gradle.properties` 里的属性可以来自 `~/.gradle/gradle.properties`，那个文件不进仓库。

### 代理

`gradle.properties` 里配：

```properties
systemProp.http.proxyHost=proxy.example.com
systemProp.http.proxyPort=8080
systemProp.https.proxyHost=proxy.example.com
systemProp.https.proxyPort=8080
systemProp.http.nonProxyHosts=localhost|*.internal
```

`systemProp.` 前缀是关键，没有它属性不会进 JVM。

### 超时与重试

慢网络下 `--refresh-dependencies` 会很慢，可以调 `systemProp.org.gradle.internal.http.connectionTimeout` 与 `socketTimeout`，单位毫秒。

### 证书

内网私服用自签证书时，Gradle 默认拒绝。正确做法是把证书导入 JDK 的 `cacerts`，而不是关掉校验。`-Dmaven.wagon.http.ssl.insecure=true` 这类参数在 Gradle 里不适用。

## 构建速度

### 先量

```bash
./gradlew build --profile
```

报告在 `build/reports/profile/`，能看到配置耗时与各任务耗时。`--scan` 的信息更全，但要上传。

### 常见瓶颈

配置慢：脚本里有耗时逻辑，或者项目数太多。开 configuration cache，把逻辑挪进任务。

执行慢：缓存没开。`org.gradle.caching=true` 与 `--build-cache` 都确认过。

依赖解析慢：仓库顺序不对，或者每次都在 `--refresh-dependencies`。

测试慢：`test` 任务默认单 fork。配 `maxParallelForks` 与 `forkEvery`，前提是测试无共享状态。

### 并行

`--parallel` 只对多项目生效，单项目内没有收益。`--max-workers` 控制线程数，机器核少时调低反而稳。

## 容器与 CI

### 分层缓存

```dockerfile
FROM gradle:8.10-jdk17 AS build
WORKDIR /app
COPY settings.gradle.kts build.gradle.kts ./
COPY gradle ./gradle
RUN ./gradlew --no-daemon dependencies
COPY src ./src
RUN ./gradlew --no-daemon build -x test
```

先拷脚本跑一次依赖解析，再拷源码，这样改代码不会重新下载。

### CI 参数

```bash
./gradlew --no-daemon --console=plain --stacktrace build
```

`--no-daemon` 避免容器里的守护进程常驻占内存，`--console=plain` 让日志干净，`--stacktrace` 在失败时给出完整堆栈。

### 缓存目录

GitHub Actions 缓存 `~/.gradle/caches` 与 `~/.gradle/wrapper`，key 带 `gradle/libs.versions.toml` 的哈希。缓存太大时可以只缓存 `wrapper` 与 `caches/modules-2`，构建缓存交给远程。

### 内存

容器里默认堆可能不够，`org.gradle.jvmargs=-Xmx1g` 起步，大项目给 2g 到 4g。堆太小会报 `Daemon disappeared` 或 `OutOfMemoryError: Metaspace`。

## 常见报错对照

| 报错关键字 | 大概率原因 | 处理 |
| --- | --- | --- |
| `Could not find method implementation()` | 没应用 `java` 插件 | 加 `plugins { java }` |
| `Plugin [id: ...] was not found` | 插件仓库没配，或版本不存在 | 检查 `pluginManagement` 与版本 |
| `Could not resolve ...` | 仓库、坐标、网络 | 看下一行具体坐标，核对私服 |
| `No matching variant` | 变体属性不匹配 | 看错误里列出的 attributes |
| `Unsupported class file major version` | 依赖编译版本高于当前 JDK | 升 JDK 或降依赖 |
| `Daemon disappeared` | 内存不足或被 OOM killer 杀 | 调大 `jvmargs`，容器加内存 |
| `Timeout waiting to lock` | 上一个进程残留锁 | 停守护进程，删 `.gradle` 锁文件 |
| `Configuration cache problems found` | 脚本里有不可序列化操作 | 按提示行号改，或临时禁用 |
| `No tests found for given includes` | 测试框架没配 | `tasks.test { useJUnitPlatform() }` |
| `Task ... not found in project` | 任务名写错或项目路径不对 | `./gradlew tasks --all` 确认 |
| `Build cache is disabled` | 没开 `org.gradle.caching` | 加配置或用 `--build-cache` |

## 迁移

### 从 Maven 迁到 Gradle

Gradle 有 `gradle init` 的转换能力，能读 `pom.xml` 生成 `build.gradle.kts`，但只覆盖依赖与基础插件，`<build>` 里的自定义配置要手工搬。

映射关系：`<dependencies>` 到 `dependencies {}`，`<pluginManagement>` 到根项目 `plugins`，`<profiles>` 到 `if` 判断或属性，`<modules>` 到 `settings` 的 `include`。scope 映射在依赖管理篇的表里。

迁移后最大的行为差异是版本选择：Maven 最近者优先，Gradle 最高版本优先。迁移完先跑 `dependencyInsight` 对比关键依赖的版本。

### 从 Gradle 迁回 Maven

反向没有工具。好在 Gradle 的项目结构基本符合 Maven 约定，手工写 POM 即可，工作量主要在插件配置的翻译。

### 升级 Gradle 大版本

先升 Wrapper，再跑 `--warning-mode all`，把弃用 API 一个个修掉。8.x 里 configuration cache 与 Kotlin DSL 的默认行为变化较多，升级前在分支上跑完整构建。
