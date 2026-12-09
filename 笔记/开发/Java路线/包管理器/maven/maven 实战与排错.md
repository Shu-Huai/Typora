# maven 实战与排错

Maven 的报错往往只有一行结论，原因藏在几层之外。这一篇按「先定位层、再看现象」的顺序组织，最后给一张按报错关键字查的表。

## 排错的分层

### 四层归因

出问题时先问一句「卡在哪一层」，比直接搜报错有用：

1. 命令层：参数写错、阶段写错、`-P` 没激活、在错误的目录执行。
2. 配置层：effective POM 与 effective settings 和你以为的不一致。
3. 解析层：依赖图选出了非预期版本，或者根本解析不出来。
4. 环境层：JDK 版本、网络、私服权限、磁盘权限。

判断方法很直接：`mvn help:effective-pom` 与 `mvn help:effective-settings` 能排除第 2 层，`dependency:tree` 能排除第 3 层，剩下就是第 1 与第 4 层。

### 一个例子

现象：`mvn package` 报 `package javax.servlet does not exist`。

先看第 2 层，`effective-pom` 里有没有 servlet-api 依赖，scope 是不是 `provided`。有且 scope 对，说明编译期应该能看到，于是看第 3 层，`dependency:tree -Dincludes=javax.servlet` 确认它真的被解析进来了。如果树里没有，说明声明写错或被 `exclusion` 切掉了。如果树里有但编译仍报错，看第 4 层，很可能是 `maven-compiler-plugin` 的 `release` 设成了 17，而 `javax.servlet` 是 Java EE 8 时代的包，在 17 下被移除，需要换成 `jakarta.servlet`。

## 网络与私服

### 认证失败

`401 Unauthorized` 表示 `settings.xml` 里没有对应 `id` 的 `<server>`，或者用户名密码错了。Maven 按仓库的 `id` 找 server，`id` 必须完全一致。

`403 Forbidden` 表示账号认证通过但没有该仓库的读权限，或者仓库要求用 token 而不是密码。

### 镜像把私服吞了

`mirrorOf` 写 `*` 时，`deploy` 也会被改写，于是发布请求发到了阿里云，返回 `405 Method Not Allowed`。正确写法是排除自己的私服：

```xml
<mirrorOf>*,!company-nexus</mirrorOf>
```

### Maven 3.8.1 之后的 http 阻断

3.8.1 起，`settings.xml` 里声明的仓库如果走 http，会被默认拒绝（`blocked mirror for repositories`）。解决办法是给镜像加 `<blocked>false</blocked>`，或者把私服换成 https。这个改动是安全修复，不要用降级 Maven 来绕过。

### 校验和失败

`Checksum validation failed` 有两种原因：下载过程中断导致文件损坏，或仓库本身的内容与 `.sha1` 不符。先删对应坐标目录重下，仍然失败就找仓库管理员。`-c` 让校验失败只警告，可用于临时排障，不要写进 CI。

### 代理

`settings.xml` 的 `<proxies>` 只对 Maven 生效，不影响 JDK 的其他网络调用。`<active>true</active>` 必须写，`nonProxyHosts` 用 `|` 分隔域名，写 `*.example.com` 这种形式不生效，要写 `example.com`。

## 构建速度

### 先量再优化

```bash
mvn -B -ntp clean package -DskipTests
```

记下耗时，再看时间花在哪。`-X` 太啰嗦，用 `mvn ... -Dorg.slf4j.simpleLogger.showDateTime=true` 加时间戳，或者直接看各模块的 `Total time`。

### 常见瓶颈

依赖下载慢：配镜像，`-T` 提高并发，必要时预先 `dependency:go-offline`。

编译慢：`maven-compiler-plugin` 的增量编译默认开着，但 `clean` 会全量。CI 里可以不做 clean，用工作区缓存。

测试慢：`surefire` 的 fork 数默认 1，多核机器上配 `parallel` 能提速，前提是测试之间没有共享状态。

打包慢：`assembly` 或 `shade` 解压合并大依赖时很慢，能用 `spring-boot-maven-plugin` 的 repackage 就别用 shade。

### 别在本地开 clean

`clean` 的代价是全量重编译。日常开发用 `mvn package` 即可，改代码后编译是增量的。只有在怀疑旧 class 残留或切换分支后才 `clean`。

## 容器与 CI

### 分层缓存

Dockerfile 里把 `pom.xml` 先拷进去再 `dependency:go-offline`，最后拷源码，这样改代码不会触发依赖重新下载：

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -B -ntp dependency:go-offline
COPY src ./src
RUN mvn -B -ntp package -DskipTests
```

`go-offline` 不保证拉全所有插件依赖，某些项目还要额外跑一次 `mvn -B package -DskipTests` 预热。

### CI 里的固定参数

```bash
mvn -B -ntp -Dstyle.color=never clean verify
```

`-B` 关掉交互与颜色，日志才好看；`-ntp` 去掉下载进度条，能减少几万行噪声；`verify` 而不是 `package`，因为集成测试挂在 `verify` 之前。

### 缓存目录

GitHub Actions 用 `actions/cache` 缓存 `~/.m2/repository`，key 里带上 `pom.xml` 的哈希，父 POM 改了能失效。GitLab CI 用 `cache: paths: - .m2/repository` 加 `MAVEN_OPTS=-Dmaven.repo.local=.m2/repository`。

## 常见报错对照

| 报错关键字 | 大概率原因 | 处理 |
| --- | --- | --- |
| `Non-resolvable parent POM` | 父 POM 不在本地，`relativePath` 又找不到 | 检查 `relativePath`，或先安装父 POM |
| `Could not find artifact` | 坐标写错、仓库没配、版本不存在 | `dependency:tree` 确认，检查仓库与镜像 |
| `Could not resolve dependencies` | 传递依赖里某个坐标缺失 | 看 `-X` 里的具体坐标，补仓库或加 exclusion |
| `dependency convergence` | enforcer 检出多版本共存 | `dependency:tree -Dverbose` 定位后统一版本 |
| `invalid target release: 17` | 运行 Maven 的 JDK 低于 17 | 换 JDK 或改 `release` |
| `Unsupported class file major version` | 用了高版本编译的插件/依赖 | 升级 Maven 或降插件版本 |
| `NoClassDefFoundError` 运行期 | 依赖是 `provided` 或 `optional`，没打进包 | 改 scope 或显式打包 |
| `blocked mirror for repositories` | 3.8.1+ 的 http 阻断 | 私服换 https，或加 `blocked=false` |
| `Checksum validation failed` | 文件损坏或仓库内容不符 | 删坐标目录重下 |
| `Cannot access ... in offline mode` | 本地仓库缺产物 | 去掉 `-o`，或先 `go-offline` |
| `.lock` 残留导致卡住 | 上次构建被强杀 | 删对应坐标目录下的锁文件 |

## 迁移与升级

### 从 Maven 2 到 3

多数项目不用改 POM。需要注意的是插件版本，Maven 2 时代的插件在 3 下可能不兼容，`mvn versions:display-plugin-updates` 能列出来。

### 从 Ant 迁移

Ant 没有依赖模型，迁移等于重写。可以用 `maven-antrun-plugin` 把原有 `build.xml` 里的步骤包进来，先能跑，再逐步换成 Maven 原生插件。`ant:ant` 目标甚至能从 `build.xml` 生成 POM 草稿，只适合极简单的项目。

### 从 Gradle 迁移

没有自动工具。可以按模块逐个搬，先让 Maven 产出同样的 jar，再切换流水线。依赖声明需要手工翻译，`implementation` 对应 `compile`，`compileOnly` 对应 `provided`，`testImplementation` 对应 `test`。

### 升级 Maven 本身

升级到 3.9 系列后，`maven.compiler.release` 的行为更严格，一些隐式依赖 JDK 内部 API 的构建会暴露问题。升级前先在一台机器上跑完整 `verify`，再看 CI。
