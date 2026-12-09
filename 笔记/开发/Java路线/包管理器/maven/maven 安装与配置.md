# maven 安装与配置

![Apache Maven](Z:/Public/images/logo-maven.svg)

Maven 本身是一个 Java 程序，装起来麻烦的地方不在解压，而在它要和 JDK 版本、`JAVA_HOME`、以及一份不在项目里的配置文件对齐。这三处哪个不对，表现都是「命令能跑但结果不对」。

## 装之前

### JDK 与 Maven 的版本关系

Maven 3.9 系列要求 JDK 8 及以上即可运行，编译目标由 `maven.compiler.release` 或 `source`/`target` 决定，与运行 Maven 的 JDK 可以不同。实际上大多数人用 JDK 17 或 21 跑 Maven，把 `release` 设成 17，产物就能在 17 上跑。

本机的情况是 Maven 3.8.5 跑在 JDK 23 上，这没问题，但 JDK 23 编译出来的 class 文件版本很高，`release` 不写就会把 23 作为目标，下游用 17 的项目直接 `UnsupportedClassVersionError`。

### 磁盘与环境变量

Maven 安装包解压后就是一个目录，没有安装程序。约定俗成的做法是放到没有空格、没有中文的短路径下，本机是 `C:\Maven`。路径里有空格会让某些老插件在拼接命令行时出错。

需要两个环境变量：

- `JAVA_HOME` 指向 JDK 根目录，不是 `bin` 目录。
- `PATH` 里加入 `%MAVEN_HOME%\bin`，其中 `MAVEN_HOME` 指向 Maven 根目录。

`M2_HOME` 是 Maven 2 时代的变量，3.x 已经不用了，只留着会让一些老脚本误判版本。

## 安装 Maven

### 手工解压

从官方下载页取 `apache-maven-3.9.x-bin.zip`，解压到目标目录，配好 `PATH` 即可。这是最可控的方式，也是本机采用的方式。

```powershell
# 解压后确认
$env:MAVEN_HOME
mvn -v
```

`mvn -v` 输出四行：Maven 版本、Maven 主目录、Java 版本与 JDK 路径、系统信息。第二行与第三行必须和你以为的一致，不一致就说明 `PATH` 或 `JAVA_HOME` 指错了。

### 包管理器

Windows 上可以用 `winget install Apache.Maven`，macOS 用 `brew install maven`，Debian 系用 `apt install maven`。包管理器装出来的版本通常滞后，且会把 Maven 装到系统目录，`conf/settings.xml` 也跟着到那里，改配置时容易找错位置。

Linux 上还有一个坑：发行版仓库里的 `maven` 包可能把 Maven 拆成多个包，`/usr/share/maven` 与 `/etc/maven` 分离，`mvn -v` 里的 Maven home 指向 `/usr/share/maven`，而配置在 `/etc/maven/settings.xml`。

### 直接跑 jar

Maven 的发行包本质是 `maven-embedder` 加一堆 jar，可以用 `java -cp` 手工启动，但没必要。真正有用的是它的核心 jar `maven-core`，写自定义工具时才会碰。

### IDE 自带的版本

IntelliJ IDEA 自带一份捆绑的 Maven（在 IDE 安装目录的 `plugins/maven/lib/maven3`），默认使用它。这意味着命令行 `mvn -v` 和 IDE 里跑的 Maven 可能不是同一个版本，`settings.xml` 也可能不同。排查「命令行能过、IDE 不过」时先看这一项。

## settings.xml 的两个副本

Maven 的配置分散在两个层级：

| 位置 | 作用范围 | 典型用途 |
| --- | --- | --- |
| `%MAVEN_HOME%\conf\settings.xml` | 本机所有用户 | 公司统一镜像、代理 |
| `~/.m2/settings.xml` | 当前用户 | 个人账号、私服凭据 |

两份同时存在时按元素合并，用户级覆盖全局级。改错位置是常见事故：在用户级改了镜像，换一台机器或换一个账号就失效；在全局级写了个人密码，则会泄露给同机所有用户。

`settings.xml` 里最常改的四块：

```xml
<settings>
  <localRepository>D:\m2repo</localRepository>

  <mirrors>
    <mirror>
      <id>aliyun</id>
      <mirrorOf>central</mirrorOf>
      <url>https://maven.aliyun.com/repository/central</url>
    </mirror>
  </mirrors>

  <servers>
    <server>
      <id>company-nexus</id>
      <username>deployer</username>
      <password>{加密串}</password>
    </server>
  </servers>

  <profiles>
    <profile>
      <id>jdk17</id>
      <activation><activeByDefault>true</activeByDefault></activation>
      <properties><maven.compiler.release>17</maven.compiler.release></properties>
    </profile>
  </profiles>
</settings>
```

`localRepository` 改到别的盘是常见需求，`D:\m2repo` 这类短路径没问题。注意改完之后旧仓库里的东西不会自动搬过去，要么手工拷，要么重新下载。

密码不要写明文，用 `mvn --encrypt-password` 生成加密串。这只是防止肩窥，不是真正的加密，能读到 `settings.xml` 的人仍然可以解密。

## 仓库与镜像

### mirrorOf 的写法

`<mirrorOf>` 支持几种模式：

- `central`：只接管中央仓库。
- `*`：接管所有仓库，包括 POM 里声明的私服。
- `external:*`：接管所有外部仓库，但排除 `localhost` 与 `file://`。
- `*,!company-nexus`：接管所有但排除指定 id。

第三种与第四种是给「既有私服又有镜像」的场景准备的。写成 `*` 之后，私服地址被改写，`mvn deploy` 会往镜像发，报 405 或 401。

### 镜像与仓库不是一回事

`<repositories>` 在 POM 或 profile 里声明「可以去哪里找包」，`<mirrors>` 在 `settings.xml` 里声明「把这些地址换成另一个」。前者是项目需求，后者是环境适配。把两者混为一谈，就会出现「我在 POM 里加了仓库，为什么还是走阿里云」这种困惑。

### 一份国内可用的配置

```xml
<mirrors>
  <mirror>
    <id>aliyun-public</id>
    <mirrorOf>central</mirrorOf>
    <url>https://maven.aliyun.com/repository/public</url>
  </mirror>
</mirrors>
```

`public` 这个仓库聚合了 central 与 jcenter 的镜像，命中率高。需要 snapshot 时再加一条 `mirrorOf` 为 `*` 的私服镜像，或者用 profile 单独声明。

代理则在 `<proxies>` 里配，`<active>true</active>` 才会生效，`nonProxyHosts` 用 `|` 分隔。

## 多 JDK 与 toolchains

机器上装了多个 JDK 时，`JAVA_HOME` 只能指一个。Maven 的 toolchains 机制允许构建时按需选择 JDK：

```xml
<!-- ~/.m2/toolchains.xml -->
<toolchains>
  <toolchain>
    <type>jdk</type>
    <provides>
      <version>17</version>
      <vendor>oracle</vendor>
    </provides>
    <configuration>
      <jdkHome>C:\Program Files\Java\jdk-17</jdkHome>
    </configuration>
  </toolchain>
</toolchains>
```

POM 里用 `maven-toolchains-plugin` 声明要哪个版本，插件就会把路径注入编译器。这条路比「切 `JAVA_HOME` 再跑」稳定，适合 CI。

## 装完自检

按顺序跑四条，每条对应一个可能的错位：

```bash
mvn -v                       # 版本、Maven home、JDK 路径
mvn help:effective-settings  # 两份 settings 合并后的结果
mvn help:system              # 系统属性、环境变量、本地仓库位置
mvn help:active-profiles     # 当前激活了哪些 profile
```

`help:effective-settings` 是最有用的一条，它把用户级与全局级合并后的配置打印出来，镜像、服务器、代理都在里面，比逐个文件对照快得多。

如果 `mvn -v` 的 Java version 与 `java -version` 不一致，说明 `JAVA_HOME` 和 `PATH` 指向了不同的 JDK，先修这个，再看别的。
