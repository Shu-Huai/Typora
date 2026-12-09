# maven 总览

Maven 是 Java 生态里最老的构建与依赖管理工具之一，2004 年从 Apache Jakarta 项目里分出来。它解决的问题在今天看仍然成立：一个 Java 项目需要编译、测试、打包、发布，还要从几十个仓库里取几百个 jar，这些事如果每次都手写，项目之间就没法复用经验。

本文按 3.8 与 3.9 系列的语义写，命令与开关都用本机 `mvn 3.8.5` 核对过。

## 它固定了什么

Maven 最核心的贡献是把「项目长什么样」写死成约定，而不是留给每个项目自己决定。

### 约定优于配置

标准布局只有一套：源码在 `src/main/java`，测试在 `src/test/java`，资源文件在 `src/main/resources`，产物进 `target/`。照这个布局放，POM 里几乎不用写路径；不照这个布局，就得在 `<build>` 里一条条声明 `sourceDirectory`、`testSourceDirectory`、`outputDirectory`。

约定带来的是可迁移性：换一个项目，不用重新学它怎么组织目录，`mvn test` 在任何遵循约定的项目里含义都一样。

### 生命周期是固定的

`compile`、`test`、`package`、`install`、`deploy` 这些名字不是命令，是生命周期里的阶段名，顺序固定、不能跳着跑。执行 `mvn package` 时，它前面的 `compile`、`test` 已经跑过了，不需要也不能「只打包不编译」。这件事对理解 Maven 的行为很关键，后文单独展开。

### 插件负责具体动作

Maven 内核只做三件事：读 POM、算依赖、按阶段调度。真正编译 Java 的是 `maven-compiler-plugin`，打 jar 的是 `maven-jar-plugin`，跑测试的是 `maven-surefire-plugin`。所谓「写构建配置」，多数时候是在配置插件的 `<execution>` 与 `<configuration>`。

## 三个坐标与 POM

任何一个构件在 Maven 世界里都用三个值定位：

$$\text{groupId} : \text{artifactId} : \text{version}$$

例如 `org.springframework:spring-core:6.2.0`。再加上 `packaging`（默认 `jar`，还可以是 `war`、`pom`、`ear` 等）与可选的 `classifier`，就是完整的唯一标识。

项目根目录必须有一个 `pom.xml`，根元素是 `<project>`。开头几行是模型版本声明：

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>demo</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>
</project>
```

`modelVersion` 一直是 `4.0.0`，不要改，它不是 Maven 的版本。

POM 里还有两个容易混淆的结构：`<parent>` 让本项目继承另一个 POM 的配置，`<modules>` 让本项目把子目录里的项目聚合成一次构建。前者传配置，后者只决定构建范围，两者可以同时用，也可以只用其一。

## 一次 `mvn` 命令发生了什么

![一次依赖查找走过的四层](Z:/Public/images/maven-repo-flow.svg)

从敲下 `mvn package` 到看到 `BUILD SUCCESS`，中间大致是这条链：

1. 找到当前目录（或 `-f` 指定）的 `pom.xml`，与 super POM、父 POM、激活的 profile 合并成 effective POM。
2. 解析依赖：读直接依赖，再递归展开传递依赖，按调解规则每个坐标只留一个版本。
3. 逐个去本地仓库找产物，找不到就按仓库顺序去远程下载，下载完写回本地并校验 `.sha1`。
4. 为 `jar` 这种 packaging 绑定默认插件，按阶段顺序执行到 `package` 为止。

依赖解析和仓库查找是两条独立的链，出问题时要先分清卡在哪一条。第 4 步只发生在前面都成功之后。

## 仓库的四层

Maven 找包只认坐标，不认「哪个网站」。坐标拼成路径后，依次在几个位置查找：

| 位置 | 默认路径 | 命中即停 |
| --- | --- | --- |
| 本地仓库 | `~/.m2/repository` | 是 |
| 私服或镜像 | 由 `settings.xml` 的 `mirrorOf` 决定 | 是 |
| 中央仓库 | `https://repo.maven.apache.org/maven2` | 是 |
| POM 里声明的其他仓库 | `<repositories>` | 是 |

镜像的语义常被误解：`mirrorOf` 一旦匹配，Maven 会把**所有**匹配请求改写到镜像地址，原来那个仓库根本不会被访问。所以配了 `mirrorOf` 为 `*` 之后，POM 里写的公司私服也会被吞掉，表现为「明明配了仓库却下不到」。

## 边界

Maven 不做的事和它做的事一样重要。

它不管 JDK 的安装。`JAVA_HOME` 指向哪个 JDK，`mvn` 就用哪个，版本对不上时只会在编译期报 `invalid target release`。多 JDK 场景要靠 toolchains 或外部工具切换。

它没有真正的增量编译。`mvn compile` 会重新编译变化的源文件，但不是 Gradle 那种基于输入输出哈希的任务级缓存；构建慢主要慢在这里。

它不提供构建脚本语言。POM 是声明式的 XML，想加自定义逻辑只能写插件或用 `exec-maven-plugin` 调外部命令，写复杂逻辑会很别扭。这也是 Gradle 出现的原因之一。

## 文档地图

这套笔记按从「是什么」到「为什么这样」的顺序排：

- [[maven 安装与配置]] 讲装在哪、`settings.xml` 怎么写、国内网络怎么配。
- [[maven 核心概念]] 把坐标、仓库、生命周期、插件、scope 这几个对象说清楚。
- [[maven 依赖管理]] 处理传递依赖、冲突调解、BOM 与 SNAPSHOT。
- [[maven 生命周期与插件]] 展开三套生命周期与插件绑定的细节。
- [[maven 多模块与继承]] 讲父子 POM 与聚合工程。
- [[maven 命令速查]] 是按场景分组的命令表。
- [[maven 原理与数据结构]] 拆 effective POM、本地仓库布局、reactor 与并发。
- [[maven 实战与排错]] 收容器、CI、私服与常见报错。

如果只想先跑起来，读前两篇就够；要判断一个构建为什么慢、为什么选了那个版本，直接看原理与排错。
