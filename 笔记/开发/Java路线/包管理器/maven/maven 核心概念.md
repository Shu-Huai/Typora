# maven 核心概念

![三套生命周期与阶段上的插件绑定](Z:/Public/images/maven-lifecycle.svg)

Maven 的配置写在 XML 里，语法不复杂，难的是几个概念之间的包含关系：坐标约束什么、仓库怎么定位、生命周期管什么、插件又挂在哪里。把这四层关系理清，绝大多数报错都能对上号。

## 坐标与 POM

### 坐标的组成

一个构件由 `groupId`、`artifactId`、`version` 定位，加上 `packaging` 与可选的 `classifier` 才唯一。`classifier` 用来区分同一版本的不同产物，比如 `demo-1.0-sources.jar` 里的 `sources`，或者 `demo-1.0-jdk17.jar` 里的 `jdk17`。

`version` 有两种形态：固定版本 `1.0.1`，与快照版本 `1.0-SNAPSHOT`。快照不是「版本号里带 SNAPSHOT 的固定版本」，Maven 会把它解析成带时间戳的实际文件，并定期检查更新。这个差别在依赖管理篇细说。

### POM 的层级

POM 的元素大致分四组：坐标与元信息、依赖、构建配置（`<build>`）、与其他 POM 的关系（`<parent>`、`<modules>`、`<profiles>`）。

`<build>` 下面再分 `plugins`、`pluginManagement`、`resources`、`finalName` 等。`pluginManagement` 只提供默认配置，不激活插件；`plugins` 才真的把插件加入构建。这一对关系与 `dependencies` 和 `dependencyManagement` 完全对应，混淆了会得到「配置写了但没生效」的结果。

### packaging 决定默认绑定

`packaging` 不只是产物后缀，它还决定生命周期上默认挂哪些插件。`jar` 挂 jar 插件，`war` 挂 war 插件，`pom` 什么都不挂（聚合工程用）。写 `pom` 的工程如果直接 `mvn package`，什么产物也不会产生，这是正常现象。

## 仓库与产物

### 坐标即路径

本地仓库里的目录结构就是坐标展开：

```
~/.m2/repository/
└── org/springframework/spring-core/6.2.0/
    ├── spring-core-6.2.0.jar
    ├── spring-core-6.2.0.pom
    ├── spring-core-6.2.0.jar.sha1
    ├── spring-core-6.2.0.pom.sha1
    └── _remote.repositories
```

`.pom` 文件必须存在，哪怕只有一个 jar 也要有对应 POM，否则 Maven 无法知道它的传递依赖。手工往仓库里塞 jar 却不写 POM，是「依赖装上了但传递依赖丢了」的常见原因。

`_remote.repositories` 记录这份产物来自哪个仓库 id。换了镜像或改了仓库配置后，这个文件里的 id 对不上，Maven 会认为本地文件不可信，转而重新下载，甚至直接报错。删掉整个坐标目录是安全的做法。

### 三类元数据

`maven-metadata.xml` 记录一个构件有哪些版本、最新版本是哪个。它只在解析版本范围（`[1.0,2.0)`）或 `LATEST`/`RELEASE` 时用到，写固定版本时不读它。

`_remote.repositories` 记录来源。`.sha1`/`.md5` 用来校验下载完整性，`-C` 与 `-c` 两个开关控制校验失败时是报错还是警告。

### 仓库的查找顺序

本地仓库优先，然后是镜像与 POM 声明的远程仓库，顺序由声明顺序决定。多个远程仓库里都有同一个坐标时，先命中的赢，这就是「仓库顺序敏感」的来源。

## 生命周期与阶段

### 三套生命周期

Maven 定义了三条互相独立的生命周期：

- `clean`：清理，阶段是 `pre-clean`、`clean`、`post-clean`。
- `default`：构建，从 `validate` 到 `deploy` 共 23 个阶段。
- `site`：生成站点文档。

它们之间没有顺序关系。`mvn clean package` 是把两条生命周期串起来跑，先 clean 再 package，不是一个阶段。

### 阶段是顺序执行的

执行某个阶段时，同一条生命周期里它之前的阶段都会执行。`mvn install` 会跑完 `compile`、`test`、`package` 直到 `install`。想跳过测试用 `-DskipTests`（编译测试但不运行）或 `-Dmaven.test.skip=true`（连编译都跳过），两个开关语义不同。

### 阶段与插件目标的区别

`mvn compile` 里 `compile` 是阶段，由绑定的插件目标实现。`mvn compiler:compile` 里 `compiler` 是插件前缀，`compile` 是目标，它直接执行目标，不跑阶段链。写目标适合临时验证，正式构建应该写阶段，否则会漏掉前置动作。

## 插件与目标

### 插件也是构件

插件本身有坐标，从仓库下载，所以在离线环境里第一次用某个插件会失败。`mvn help:describe -Dplugin=compiler` 可以看一个插件有哪些目标、参数是什么。

### 执行与配置

一个插件目标可以被绑定到多个阶段，也可以被配置多份 `<execution>`：

```xml
<plugin>
  <artifactId>maven-compiler-plugin</artifactId>
  <version>3.13.0</version>
  <configuration>
    <release>17</release>
  </configuration>
  <executions>
    <execution>
      <id>compile-tests-early</id>
      <phase>process-test-sources</phase>
      <goals><goal>testCompile</goal></goals>
    </execution>
  </executions>
</plugin>
```

`<configuration>` 写在 plugin 层是全局默认，写在 execution 层只对该次执行生效。同一个目标绑定多次时，`execution` 的 `id` 必须唯一。

### 版本不能省

插件不写 `<version>` 时用 Maven 内置的默认版本，那个版本通常很旧，行为和文档对不上。`mvn versions:display-plugin-updates` 可以列出现有插件的可用更新。

## 依赖与 scope

### scope 的作用

`compile`、`provided`、`runtime`、`test`、`system`、`import` 六种 scope 决定一个依赖出现在哪条 classpath 上，也决定它是否传递给下游。`provided` 是最容易误解的：编译时可见、运行时不打包，典型用途是 Servlet API，容器会提供。

### 直接依赖与传递依赖

POM 里写的叫直接依赖，它们自己声明的叫传递依赖。传递依赖默认会被引入，scope 会按规则降级：`compile` 传递后仍是 `compile`，`runtime` 传递后是 `runtime`，`provided` 与 `test` 不传递。

### 冲突调解

同一个坐标出现多个版本时，Maven 不做合并，直接按「路径最短优先、同深度先声明优先」挑一个。这个行为不报错、不警告，只在 `dependency:tree -Dverbose` 里能看到 `omitted for conflict`。依赖管理篇会展开怎么定位与覆盖。
