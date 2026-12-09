# maven 生命周期与插件

![三套生命周期与阶段上的插件绑定](Z:/Public/images/maven-lifecycle.svg)

Maven 的执行模型只有一句话：按阶段顺序调用绑定在阶段上的插件目标。所有「为什么这一步先跑」「为什么我没写却在编译」的疑问，答案都在这个模型里。

## 三套生命周期

### default

从 `validate` 到 `deploy`，共 23 个阶段。完整顺序是：

```
validate → initialize → generate-sources → process-sources
→ generate-resources → process-resources → compile → process-classes
→ generate-test-sources → process-test-sources
→ generate-test-resources → process-test-resources
→ test-compile → process-test-classes → test → prepare-package
→ package → pre-integration-test → integration-test
→ post-integration-test → verify → install → deploy
```

多数项目只需要关心其中六个：`validate`、`compile`、`test`、`package`、`install`、`deploy`。其余阶段是给代码生成、资源处理、集成测试留的挂载点。

### clean

`pre-clean`、`clean`、`post-clean` 三个。默认 `clean` 删 `target` 目录，目录由 `${project.build.directory}` 决定，改过 `outputDirectory` 时行为会跟着变。

### site

`pre-site`、`site`、`post-site`、`site-deploy`。生成项目文档站点，需要 `maven-site-plugin`。这个生命周期在今天的项目里用得少，但它的 `site-deploy` 会往 `distributionManagement` 里配的站点地址发布，与 `deploy` 是两回事。

### 生命周期之间没有顺序

`mvn clean install` 是两条独立命令的串联，Maven 依次执行 clean 生命周期与 default 生命周期。如果你只写 `mvn install`，`target` 目录里的旧文件会保留，某些情况下会出现「改了代码没生效」的假象，因为增量编译没有清理旧 class。

## 阶段的实际执行

### 阶段是「到这儿为止」

`mvn compile` 执行的是从 `validate` 到 `compile` 的全部阶段。`mvn verify` 会跑完 `package` 再往后到集成测试与校验。所以命令里写一个阶段，实际跑的可能是一长串。

### 阶段可以重复出现在参数里

`mvn clean package clean` 是合法的，Maven 会按顺序执行两遍。这种写法偶尔用于「打两次包，第二次基于清理后的状态」，但更常见的用法是错误的。

### 阶段与目标可以混写

```bash
mvn clean compile dependency:tree
```

Maven 先跑 clean 生命周期，再跑 compile 阶段，再执行 `dependency:tree` 目标。混写时顺序就是参数顺序。

## 插件绑定的两种方式

### 靠 packaging 的默认绑定

`packaging=jar` 时，Maven 有一个内置的绑定表，决定每个阶段挂什么目标：

| 阶段 | 目标 |
| --- | --- |
| `process-resources` | `maven-resources-plugin:resources` |
| `compile` | `maven-compiler-plugin:compile` |
| `process-test-resources` | `maven-resources-plugin:testResources` |
| `test-compile` | `maven-compiler-plugin:testCompile` |
| `test` | `maven-surefire-plugin:test` |
| `package` | `maven-jar-plugin:jar` |
| `install` | `maven-install-plugin:install` |
| `deploy` | `maven-deploy-plugin:deploy` |

这套表是 `packaging` 的真正含义。`packaging=war` 会把 `package` 换成 `maven-war-plugin:war`，`packaging=pom` 则几乎不挂东西。

### 自己绑定

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-antrun-plugin</artifactId>
  <version>3.1.0</version>
  <executions>
    <execution>
      <id>copy-config</id>
      <phase>prepare-package</phase>
      <goals><goal>run</goal></goals>
      <configuration>
        <target>
          <copy file="${project.basedir}/config/app.yml"
                tofile="${project.build.outputDirectory}/app.yml"/>
        </target>
      </configuration>
    </execution>
  </executions>
</plugin>
```

`<phase>` 决定挂在哪，`<goals>` 决定执行什么，`<id>` 保证唯一。同一个插件在不同阶段多次执行，就是写多个 `<execution>`。

### 插件版本的默认值很旧

不写 `<version>` 时使用 Maven 内置的默认版本。3.8.5 内置的 `maven-compiler-plugin` 是 3.8.1 一代的版本，`release` 参数支持不全，`maven-jar-plugin` 也不支持一些新参数。所有插件都写死版本是基本纪律。

## 常用插件

### 编译与打包

`maven-compiler-plugin` 的最关键参数是 `release`，它同时约束语法与 class 文件版本，比 `source`+`target` 更严格。`maven-jar-plugin` 负责打 jar，加 `maven-assembly-plugin` 或 `maven-shade-plugin` 才能打带依赖的 fat jar。

`maven-shade-plugin` 与 `assembly` 的区别在重定位：shade 能把依赖的包名改掉避免冲突，assembly 只是把 jar 解压合并。

### 测试

`maven-surefire-plugin` 跑单元测试，`maven-failsafe-plugin` 跑集成测试（`*IT.java`）。两者的差别是 failsafe 在 `integration-test` 阶段失败不立即中止，到 `verify` 才汇总报告，这样容器能正常关闭。

跳过测试有两个开关：

```bash
mvn package -DskipTests              # 编译测试，不执行
mvn package -Dmaven.test.skip=true   # 连测试代码都不编译
```

### 依赖与质量

`maven-dependency-plugin` 提供 `tree`、`analyze`、`copy-dependencies`、`unpack` 等目标。`maven-enforcer-plugin` 做规则检查。`maven-versions-plugin` 批量改版本号。`maven-source-plugin` 与 `maven-javadoc-plugin` 用来产出源码包与文档包，发布到中央仓库时是必需的。

### 打包与部署

`maven-install-plugin` 把产物装进本地仓库，`maven-deploy-plugin` 推到 `distributionManagement` 配的地址。`deploy` 依赖 `distributionManagement` 的 `repository` 与 `snapshotRepository` 两段，快照与发布走不同地址。

## 自定义执行与跳过

### 跳过某次执行

每个 `<execution>` 都可以用属性开关控制：

```xml
<configuration>
  <skip>${skip.extra}</skip>
</configuration>
```

然后 `-Dskip.extra=true` 跳过。很多插件自带 `skip` 参数，不必自己造。

### 只在特定 profile 下执行

把插件放进 `<profile>` 的 `<build>` 里，配合 `-P` 激活。这是「本地要跑、CI 不跑」这类需求的常规解法。

### 用 exec 插件调外部命令

```bash
mvn exec:exec -Dexec.executable="npm" -Dexec.args="run build"
```

适合在 Maven 构建里嵌一步前端构建。缺点是它绕过了 Maven 的依赖模型，产物不会被 `install` 收录。

## 阶段与产物的对应

`package` 之后产物在 `target/` 下，文件名默认是 `${artifactId}-${version}.jar`。`install` 把它复制到本地仓库的坐标路径，`deploy` 上传到远程。三个动作对应的产物是同一份，`install` 与 `deploy` 不重新打包。

这也是「本地能跑、同事拉不到」的一个来源：本地仓库里有你昨天 `install` 的旧快照，同事拉的是远程的最新快照，两边内容不同却版本号相同。
