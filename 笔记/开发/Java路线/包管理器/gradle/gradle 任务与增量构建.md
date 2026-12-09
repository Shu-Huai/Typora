# gradle 任务与增量构建

![任务图决定顺序，输入输出决定要不要重跑](Z:/Public/images/gradle-task-graph.svg)

Gradle 快的地方不在编译本身，而在于它能证明「这一步不用做」。证明的依据是输入输出快照，把这件事用对，构建时间可以降一个数量级。

## 任务图

### 图的形状

一次构建是一张有向无环图，节点是任务，边是依赖。`./gradlew build` 会拉进 `jar`、`test`、`check` 等一长串任务。

```bash
./gradlew build --dry-run      # 只打印将要执行的任务，不执行
./gradlew build -m             # 同上，简写
```

`--dry-run` 只走完配置阶段，所以它也能用来验证脚本能否配置成功。

### 依赖的四种表达

`dependsOn` 是硬依赖，写在任务定义里或者用 `tasks.named("a") { dependsOn("b") }`。`mustRunAfter` 只约束顺序，不强制两者都执行。`finalizedBy` 用于清理类任务，即使前面失败也会跑。

### 并行与排序

`--parallel` 允许多项目并行，`--max-workers` 控制线程数。任务能否并行取决于依赖图与项目边界：同一项目内的任务默认串行，除非声明了 `mustRunAfter` 之外的并行许可。

## 输入输出

### 三种注解

`@Input`、`@InputFile`、`@InputDirectory` 声明输入，`@OutputFile`、`@OutputDirectory` 声明输出，`@Internal` 表示不参与哈希，`@Nested` 表示嵌套对象展开。

```kotlin
abstract class GenerateVersion : DefaultTask() {
    @get:Input abstract val version: Property<String>
    @get:OutputFile abstract val outputFile: RegularFileProperty

    @TaskAction
    fun run() {
        outputFile.get().asFile.writeText("version=${version.get()}")
    }
}
```

抽象属性加 `Property` 是推荐写法，Gradle 会自动注入实现。

### 路径敏感性

默认情况下，输入文件的**路径**也参与哈希，文件挪个位置就会失效。用 `@PathSensitive(PathSensitivity.NAME_ONLY)` 或 `RELATIVE` 可以让缓存更宽松，适合「内容一样就算一样」的场景。

### 快照存在哪

执行历史存在项目目录的 `.gradle/` 下，构建缓存存在 `~/.gradle/caches/build-cache-1/`。前者决定 up-to-date，后者决定能否复用别人的产物。

## up-to-date 与 build cache

### 两条判定

执行前 Gradle 先看本地历史：这个任务的输入输出与上次相比有没有变化。没变就跳过，日志 `UP-TO-DATE`。

如果本地历史没有，或者任务被标记为可缓存，就去构建缓存里按输入哈希找产物。命中就解压覆盖输出目录，日志 `FROM-CACHE`。

### 开启构建缓存

```properties
org.gradle.caching=true
```

默认只开本地缓存。团队共享要配 remote cache：

```kotlin
buildCache {
    remote<HttpBuildCache> {
        url = uri("https://cache.example.com/cache/")
        isPush = System.getenv("CI") != null
    }
}
```

`isPush` 只在 CI 上写，本地只读，避免开发者机器把半成品推上去。

### 什么时候不缓存

任务有副作用（发请求、写数据库、部署）、输出不确定（时间戳、随机数）、输入无法完整声明时，不应该参与缓存。用 `outputs.upToDateWhen { false }` 或 `outputs.cacheIf { false }` 关掉。

反过来说，缓存被误开时会出现「代码改了但产物没变」，这时用 `--rerun-tasks` 强制重跑，比 `clean` 快。

### 缓存失效的常见原因

输入里有绝对路径；任务读了环境变量却没声明为输入；用了 `System.currentTimeMillis()`；`doLast` 里读了未声明的文件。这些都会让哈希每次都不同，表现为缓存永不命中。

## configuration cache

### 它省的是什么

配置阶段要执行所有构建脚本，大项目可能花几秒到几十秒。configuration cache 把「任务图 + 配置结果」序列化下来，下次构建直接反序列化执行，跳过脚本。

```bash
./gradlew build --configuration-cache
```

在 `gradle.properties` 里写 `org.gradle.configuration-cache=true` 可以默认开启。

### 什么会破坏它

脚本在配置阶段读环境变量、调外部命令、访问 `project` 对象（在执行阶段）、用 `Task.project`，都会让缓存失效。Gradle 会给出具体行号：

```bash
./gradlew build --configuration-cache-problems=fail
```

`fail` 让问题直接失败而不是降级，适合在 CI 里强制约束。

### 与 build cache 的分工

configuration cache 省配置时间，build cache 省执行时间，两者独立，可以只开一个。大项目通常两个都开。

## 自定义任务与调试

### 写一个可缓存的任务

关键是输入输出声明完整，动作里不依赖外部状态。任务类用 `@CacheableTask` 标记，Gradle 才允许它进构建缓存。

### 调试任务

```bash
./gradlew :app:compileJava --info        # 看为什么没跳过
./gradlew :app:build --profile           # 生成性能报告到 build/reports/profile
./gradlew build --scan                   # 上传扫描，分析最慢的任务
```

`--info` 的输出里会写 `Caching disabled for task ... because ...`，原因写得很直白，比猜快。

### 任务执行顺序的坑

`doFirst` 与 `doLast` 都只是往动作列表里加，顺序取决于注册顺序。`dependsOn` 只保证任务级顺序，不保证动作级。需要精细控制时，应该拆成多个任务而不是在一个任务里排队。
