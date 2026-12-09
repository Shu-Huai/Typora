# maven 依赖管理

![冲突不是报错，而是被悄悄挑一个](Z:/Public/images/maven-dependency-mediation.svg)

依赖管理的难点不在写声明，而在预测结果。POM 里写三行依赖，实际会拉进来几十个 jar，其中某些坐标出现多个版本，Maven 只挑一个且不告诉你。这就是为什么同一个项目在不同机器上可能编译出不同行为。

## 传递依赖与调解

### 传递是怎么展开的

A 依赖 B，B 依赖 C，那么 A 的 classpath 上会出现 C。展开过程是递归的，深度没有上限，遇到循环依赖会自己截断。展开的结果可以看：

```bash
mvn dependency:tree
```

输出是一棵树，每个节点是一个坐标，缩进表示深度。加上 `-Dverbose` 会多出被省略的节点，这是排查冲突最重要的开关。

### 两条调解规则

多个版本竞争时，Maven 按固定顺序裁决：

1. 路径最短者优先。深度 2 的 `C:1.0` 胜过深度 3 的 `C:2.0`，与版本号大小无关。
2. 深度相同则先声明者优先。谁在 POM 里先出现，谁赢，也不是版本号大的赢。

这意味着「升级依赖」不一定生效：如果旧版本路径更短，升级声明会被无视。正确的做法是直接声明想要的版本，把它提到深度 1，或者用 `dependencyManagement` 统一约束。

### 覆盖的三种手段

直接声明：在 `<dependencies>` 里写明想要的坐标与版本，它就成了深度 1，必然胜出。

`dependencyManagement`：只声明版本与 scope，不引入依赖。它对本项目与所有子项目生效，且优先级高于传递依赖的调解结果。

`exclusions`：切断某条传递路径。

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>service-sdk</artifactId>
  <version>2.1.0</version>
  <exclusions>
    <exclusion>
      <groupId>commons-logging</groupId>
      <artifactId>commons-logging</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```

`exclusion` 的粒度是 groupId 加 artifactId，不能只排除某个版本。排除后如果别处也需要它，要自己补一条声明。

## scope 与可选依赖

### scope 的传递规则

scope 在传递时会降级，规则不难，但要背下来：

| 直接依赖的 scope | 传递到下游变成 |
| --- | --- |
| `compile` | `compile` |
| `runtime` | `runtime` |
| `provided` | 不传递 |
| `test` | 不传递 |
| `system` | 不传递 |

`provided` 不传递这条经常导致运行期 `NoClassDefFoundError`：本地编译没问题，因为 provided 在编译 classpath 上；打出来的包不含它，部署到容器里才有。

### optional

`optional=true` 表示「这个依赖我用得到，但下游不一定要」。它不会被传递，下游想用必须自己声明。这个标记适合「只有部分功能才需要的依赖」，典型例子是数据库驱动。

```xml
<dependency>
  <groupId>com.mysql</groupId>
  <artifactId>mysql-connector-j</artifactId>
  <version>9.1.0</version>
  <optional>true</optional>
</dependency>
```

`optional` 与 `provided` 的区别：前者是「不传给下游」，后者是「运行环境提供」，语义完全不同。

### system scope 尽量别用

`system` 要求写绝对路径 `systemPath`，换机器就失效，且不参与仓库解析。它存在是为了兼容远古项目，新项目应该用 `install:install-file` 把本地 jar 装进仓库。

## 版本约束与 BOM

### 版本范围

`version` 可以写范围：`[1.0,2.0)`、`[1.0,]`、`(,1.5]`。方括号是闭区间，圆括号是开区间。范围解析会去读 `maven-metadata.xml`，选范围内的最高版本，结果不稳定，构建不可复现。生产项目不要用范围。

`LATEST` 与 `RELEASE` 也被官方标记为不推荐，原因相同。

### BOM 与 import

BOM（Bill of Materials）是一个 `packaging=pom` 的工程，只做一件事：在 `dependencyManagement` 里把一组相关构件的版本固定好。使用时用 `import` scope 引入：

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>3.4.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

`import` 只能用在 `dependencyManagement` 里，且必须配 `type=pom`。它的效果是把 BOM 的 `dependencyManagement` 内容并进来，不是引入一个依赖。

多个 BOM 之间有版本冲突时，先声明的赢，与依赖调解规则一致。

### 属性与版本集中管理

```xml
<properties>
  <spring.version>6.2.0</spring.version>
</properties>
```

然后在依赖里写 `${spring.version}`。这是最轻量的集中管理方式，缺点是 IDE 跳转支持一般，重构时容易漏。

## 冲突排查

### 看树

```bash
mvn dependency:tree -Dverbose -Dincludes=com.google.guava:guava
```

`-Dincludes` 用 `groupId:artifactId` 过滤，冒号是分隔符，`*` 可作通配。

### 看谁引入了它

```bash
mvn dependency:tree -Dincludes=org.slf4j:slf4j-api -Dverbose
```

输出里会写明路径，比如 `com.example:a:1.0 -> org.slf4j:slf4j-api:1.7.36`。

### 强制统一

`maven-enforcer-plugin` 的 `dependencyConvergence` 规则会在构建时检查所有坐标是否只有一个版本，有分歧就失败。这个规则在大型项目里很有用，缺点是老项目一开就红一片，需要先清债。

```xml
<plugin>
  <artifactId>maven-enforcer-plugin</artifactId>
  <executions>
    <execution>
      <id>enforce-convergence</id>
      <goals><goal>enforce</goal></goals>
      <configuration>
        <rules><dependencyConvergence/></rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

### 看有没有声明了却没用

```bash
mvn dependency:analyze
```

它报告「声明了但代码没用到」与「用到了但没声明」两类问题。前者可以删，后者说明你在依赖传递，风险是上游哪天去掉这个传递依赖，你的构建就断了。

## 快照与发布

### SNAPSHOT 的语义

`1.0-SNAPSHOT` 在仓库里被存成 `1.0-20250101.120000-1` 这样的时间戳文件，同时 `maven-metadata.xml` 记录最新的是哪个。Maven 默认每天检查一次更新，`-U` 强制检查，`-nsu` 强制不检查。

本地构建时，`install` 会把快照装到本地仓库并记录时间戳。团队协作时「我明明改了为什么你没拿到」基本都是这条链的缓存问题。

### 发布版本不可覆盖

同一组坐标的发布版本一旦上传，仓库通常拒绝覆盖（中央仓库直接拒绝，私服可配）。所以发布前要确认版本号已改，否则只能发新版本。

### relocation

老项目迁移坐标时，可以在旧 POM 里写 `<relocation>` 指向新坐标，Maven 会给出警告并自动改指。这是少数能平滑迁移坐标的手段。
