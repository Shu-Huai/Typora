# maven 多模块与继承

![effective POM：声明与最终生效之间隔了三层](Z:/Public/images/maven-pom-merge.svg)

一个仓库放多个模块，是 Java 后端的常态。Maven 用两个独立机制支撑它：`<parent>` 做配置继承，`<modules>` 做聚合构建。两者常一起用，但解决的是不同问题，混为一谈会在「为什么改了父 POM 不生效」这类问题上卡很久。

## 聚合与继承

### 各自的职责

继承是把父 POM 的配置带到子项目，靠子 POM 里的 `<parent>` 元素声明。聚合是让一次 `mvn` 命令能构建多个项目，靠父 POM 里的 `<modules>` 声明。

父 POM 不一定被聚合，被聚合的也不一定是父。只是实践里两者常合并在同一个 `pom.xml` 里，看起来像一回事。

### 一个典型结构

```text
demo/
├── pom.xml                    <!-- 父 + 聚合 -->
├── demo-api/
│   └── pom.xml
├── demo-service/
│   └── pom.xml
└── demo-web/
    └── pom.xml
```

父 POM 的 `<packaging>` 必须是 `pom`，因为它不产出 jar。

### parent 与 relativePath

```xml
<parent>
  <groupId>com.example</groupId>
  <artifactId>demo-parent</artifactId>
  <version>1.0.0</version>
  <relativePath>../pom.xml</relativePath>
</parent>
```

`relativePath` 默认值是 `../pom.xml`，指向上一级。如果父 POM 不在本地目录结构里，要写成 `<relativePath/>` 空元素，Maven 才会去仓库找。

留空（不是空元素，而是省略）与空元素的区别很关键：省略时 Maven 先按默认路径找本地文件，找到且坐标匹配就用本地的；写空元素则直接去仓库。改了父 POM 却不生效，多数是这里指向了仓库里的旧版本。

## 父 POM 的写法

### 只放共享配置

父 POM 适合放：`dependencyManagement`、`pluginManagement`、`properties`、`repositories`、`distributionManagement` 的结构、编码与资源过滤设置。

不适合放：具体依赖（除非所有子模块都必须有）、具体插件执行（除非确实通用）。父 POM 塞太多，子模块会失去选择权。

### dependencyManagement 与 dependencies 的分工

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.11.4</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

子模块要用时只写 `groupId` 与 `artifactId`，版本与 scope 从父级继承。注意 `dependencyManagement` 里的 `scope` 会被继承，子模块想改成 `compile` 必须显式覆盖。

### pluginManagement

与上面同理，只提供默认配置，子模块在 `<plugins>` 里引用时才生效。好处是统一版本，坏处是子模块不引用就没有。

## 属性与版本管理

### project.version

子模块引用同项目其他模块时，写 `${project.version}` 而不是写死版本号，发布时改父 POM 一处即可。但 `${project.version}` 在子模块里指向子模块自己的版本（继承来的），效果一样。

### 继承的属性可以被覆盖

父 POM 里的 `<properties>` 是默认值，子模块写同名属性就覆盖。批量改版本时常见的写法是父 POM 里定义一堆 `xxx.version`，子模块通过 `${xxx.version}` 引用。

### CI 友好的版本

传统做法是每次发布改所有 POM 的版本号，产生大量改动。`flatten-maven-plugin` 配合 `${revision}`、`${sha1}`、`${changelist}` 属性可以做到只改一处，插件在打包时把占位符替换成真实版本再发布 POM。

### 版本范围与 SNAPSHOT

多模块项目内部互相依赖用 SNAPSHOT 是常态，但发布时要确认 SNAPSHOT 已被替换，否则下游拿到的是不稳定版本。

## reactor

### 什么是 reactor

一次构建里被 Maven 处理的模块集合就是 reactor，顺序由模块间的依赖关系决定，不是 `<modules>` 里的书写顺序。串行构建时，被依赖的模块先构建。

### 常用筛选参数

```bash
mvn -pl demo-service -am install        # 只构建 service 及其依赖的模块
mvn -pl demo-web -amd package          # web 及依赖它的模块
mvn -pl demo-api,demo-web install      # 指定多个
mvn -rf demo-web install               # 从 web 开始，跳过前面已成功的
```

`-am`（also make）向上游扩展，`-amd`（also make dependents）向下游扩展。`-rf` 用于失败后续跑，前提是前面的模块产物还在本地仓库。

### 并行构建

`-T 1C`（每个 CPU 核一个线程）能显著缩短多模块构建时间，前提是模块之间没有隐藏的构建顺序依赖。某些插件会写共享文件（比如统一往 `target` 拷资源），并行时互相覆盖，表现为随机失败。遇到随机失败先关掉 `-T` 复现。

### 模块构建顺序的陷阱

reactor 只认 POM 里声明的依赖。如果 A 依赖 B，但 B 是通过 `<dependencyManagement>` 或 `optional` 引入的，reactor 仍会排对顺序；如果是靠反射或运行时约定，顺序就不可靠。这类隐式依赖在并行构建下最容易出问题。

## profile

### profile 的三种位置

可以写在 POM、`settings.xml`、以及 `%USERPROFILE%\.m2\settings.xml` 的 profile 里。POM 级 profile 影响构建配置，settings 级 profile 影响仓库与属性，后者对所有项目生效。

### 激活方式

```bash
mvn -Pjdk17 package
mvn -P '!dev' package
```

`-P` 后面加 `!` 是排除。多个 profile 可以用逗号分隔。条件激活靠 `<activation>` 里的 `jdk`、`os`、`property`、`file`。

### 优先级

命令行 `-P` 高于 `activeByDefault`，条件激活高于默认。多个 profile 同时激活时，后定义的覆盖先定义的，POM 里的覆盖 settings 里的（同名元素）。

### 不要用 profile 做环境切换

用 profile 切数据库地址、切打包内容，会让同一份代码在不同环境下产生不同产物，构建不可复现。这类差异应该外置到配置文件或环境变量，profile 只留给「编译期确实不同」的场景，比如 JDK 版本相关配置。
