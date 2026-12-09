# maven 原理与数据结构

前面几篇讲的是怎么用，这一篇讲它内部怎么算。知道这些的好处是遇到「为什么选了这个版本」「为什么本地仓库里有文件却报没有」时，能直接定位到哪一层，而不是反复 clean 重来。

## 模型：从 POM 到对象图

### 四份输入合成一份模型

Maven 读到的第一个文件是当前目录的 `pom.xml`，但真正使用的模型由四份输入合成：

1. super POM，写在 Maven 发行包的 `lib/maven-model-builder-*.jar` 里，提供默认仓库、目录、插件版本。
2. 父 POM 链，按 `<parent>` 逐级向上。
3. 当前 POM。
4. settings 与命令行注入的 profile。

合成结果就是一个 `Model` 对象，随后被包装成 `MavenProject`，带上解析后的依赖、构建插件列表、realm（类加载器作用域）等信息。

### 插值发生在合并之后

`${project.version}`、`${env.JAVA_HOME}`、`${settings.localRepository}` 这些占位符不是读取时替换，而是在模型合并完成后统一插值。这解释了一个常见现象：父 POM 里定义的属性，子模块能用；而子模块覆盖属性后，父 POM 中引用该属性的地方也会跟着变。

### profile 注入的位置

profile 的内容在合并前被「注入」到模型里，而不是合并后再覆盖。所以 profile 里的 `<dependencyManagement>` 会参与正常的合并逻辑，与直接写在 POM 里的效果一致，只是激活条件不同。

## 依赖解析

### 解析器是独立的组件

Maven 3 之后，依赖解析交给 `maven-resolver`（早期叫 Aether）。它负责：从仓库取元数据、选版本、取产物、处理校验和与镜像。Maven 内核只调用它，不自己实现下载逻辑。

### 解析分两步

第一步收集依赖图：读每个 POM 的 `<dependencies>`，递归展开。这一步只需要 POM，不需要 jar，所以 `mvn dependency:tree` 很快。

第二步解析产物：对图里每个节点确定要下载哪些文件（jar、pom、sources、javadoc，取决于请求的 classpath）。这一步才真正下载。

失败信息里 `Could not resolve dependencies` 与 `Could not find artifact` 分别对应这两步。

### 冲突调解是图变换

解析完成后，依赖图会经过几轮变换：

- `NearestVersionSelector`：同一坐标多版本时，保留路径最短的。
- `JavaScopeSelector`：把用不到的 scope 从子树里剪掉，比如 `test` 依赖的 `compile` 传递链。
- `JavaScopeDeriver`：计算传递后的 scope 降级。

这三步都在内存里的图上做，不碰磁盘。所以 `-Dverbose` 能看到「被省略」的节点，但本地仓库里那些版本的 jar 可能根本不存在。

### 版本选择没有回溯

Gradle 在解析失败时会尝试其他版本组合，Maven 不会。它按调解规则定下一个版本就往下走，找不到就失败。这让 Maven 的解析快且可预测，代价是柔性差：一个传递依赖的版本被上调后，可能引入不兼容的 API，Maven 只会照单全收。

## 本地仓库的布局

### 坐标即路径

```
~/.m2/repository/
└── com/example/demo/1.0.0/
    ├── demo-1.0.0.jar
    ├── demo-1.0.0.pom
    ├── demo-1.0.0.jar.sha1
    ├── demo-1.0.0.pom.sha1
    ├── _remote.repositories
    └── demo-1.0.0.jar.lastUpdated
```

前两行是坐标展开，`groupId` 的点换成斜杠。

### _remote.repositories

这个文件记录每个产物来自哪个仓库 id，内容大致是：

```
demo-1.0.0.jar>central=
demo-1.0.0.pom>central=
```

等号右边是仓库 id，空表示本地安装（`mvn install` 产生的）。Maven 在解析时会检查这个 id 是否还在当前配置的仓库集合里，不在就认为缓存无效，重新下载。

换镜像后报「artifact has not been downloaded from the repository」，删掉这个文件或整个坐标目录即可。

### .lastUpdated

下载失败时生成，记录失败时间与原因。后续构建在默认策略下会跳过重试，这就是「明明网络好了却一直报同一个错」的原因。`-U` 会忽略它重新尝试，也可以直接删。

### 并发写

多个 Maven 进程同时往同一个本地仓库写下同一个坐标时，靠文件锁（`.lock` 文件）协调。锁文件残留会导致构建卡住，`kill` 进程后要手工删对应坐标目录下的 `.lock`。

## reactor 与执行计划

### 项目图

reactor 的核心是一个有向无环图 `ProjectDependencyGraph`，节点是 `MavenProject`，边是模块间依赖。构建顺序由拓扑排序得出，`ProjectSorter` 负责这个排序。

排序依据只有 POM 里声明的模块间依赖。写在 `<dependencyManagement>` 里的引用不算依赖边，靠反射或运行时的隐式依赖也不算，这两点在并行构建下最容易出问题。

### 执行计划

排序完成后，每个阶段会生成一个「每个项目要执行哪些插件目标」的列表，就是 `LifecycleExecutionPlan`。`mvn help:describe -Dcmd=package` 打印的就是这个表。

执行时按「阶段优先、项目其次」还是「项目优先、阶段其次」取决于是否并行：串行时一个项目跑完所有阶段再下一个，并行时按依赖图调度。

### 构建设备与并行

`-T` 启动的并行是通过 `mvns`（builder id）实现的，同一 builder 内的项目仍串行。默认 builder 是 `singlethreaded`，`-T` 会切换到多线程 builder。`-b` 可以显式指定 builder，插件生态里少数构建扩展会依赖这个机制。

## 并发与锁

### 本地仓库锁

单进程内，同一坐标的解析会被合并（同一 session 内只下一次）。跨进程靠仓库目录里的锁文件与原子重命名，Maven 先下载到临时文件名再 `rename`，避免读到半个文件。

### 构建输出目录的竞争

`target/` 是共享的。并行构建时，如果多个模块往同一个目录写资源（比如都配了同一个 `outputDirectory`），结果不可预测。这类问题不会报错，只会表现为「有时候产物里少了文件」。

### 网络层的并发

`-T 4` 时依赖下载也是并发，受 `maven-resolver` 的连接池限制。默认每个仓库最多 5 个连接，私服限流时会看到排队。`-Dmaven.resolver.transport=wagon` 可以切回旧传输实现，某些老私服只兼容它。

## 一条排查路径

构建行为不符预期时，按这个顺序查，基本能定位到层：

1. `mvn help:effective-pom` 看合并结果，确认配置真的生效了。
2. `mvn dependency:tree -Dverbose` 看依赖选型，确认版本来源。
3. `mvn -X` 看解析细节，搜 `Using mirror`、`Resolved`、`Downloading`。
4. 检查本地仓库里的 `_remote.repositories` 与 `.lastUpdated`。
5. 最后才怀疑缓存，`mvn clean` 加删坐标目录。

前四步都能给出具体证据，直接 clean 是把证据一起清掉了。
