# gradle 命令速查

Gradle 的命令形态是 `./gradlew [任务] [选项]`。任务名可以缩写，只要前缀唯一，`./gradlew t` 在只有 `test` 时会执行 `test`，但缩写容易误伤，脚本里不要用。

## 常用任务

| 命令 | 说明 |
| --- | --- |
| `./gradlew build` | 编译、测试、打包，等于 `assemble` 加 `check` |
| `./gradlew assemble` | 只打包，不跑测试 |
| `./gradlew check` | 跑所有校验，含测试 |
| `./gradlew test` | 只跑测试 |
| `./gradlew clean` | 删 `build/` |
| `./gradlew clean build` | 清掉再构建 |
| `./gradlew run` | 运行应用，需要 `application` 插件 |
| `./gradlew bootRun` | 运行 Spring Boot 应用 |
| `./gradlew jar` | 只打 jar |

跳过测试：`./gradlew build -x test`。`-x` 是排除任务，可以重复写。

## 依赖分析

| 命令 | 说明 |
| --- | --- |
| `./gradlew dependencies` | 打印所有配置的依赖树 |
| `./gradlew dependencies --configuration runtimeClasspath` | 只看某个配置 |
| `./gradlew dependencyInsight --dependency guava --configuration runtimeClasspath` | 解释某个依赖为何是这个版本 |
| `./gradlew dependencyInsight --dependency guava --configuration runtimeClasspath --all` | 带上被替换的路径 |
| `./gradlew buildEnvironment` | 看构建脚本自身的依赖 |

`dependencyInsight` 是排查版本冲突的首选，输出里会写明「被谁引入」「为什么选中这个版本」。

## 缓存与性能

| 命令 / 选项 | 说明 |
| --- | --- |
| `--build-cache` | 启用构建缓存 |
| `--no-build-cache` | 本次禁用 |
| `--configuration-cache` | 启用配置缓存 |
| `--configuration-cache-problems=fail` | 配置缓存失效即失败 |
| `--parallel` | 多项目并行构建 |
| `--max-workers=4` | 限制并行线程数 |
| `--rerun-tasks` | 忽略 up-to-date，强制重跑所有任务 |
| `--profile` | 生成构建耗时报告到 `build/reports/profile` |
| `--scan` | 上传构建扫描，需要同意服务条款 |
| `--offline` | 离线，只用缓存 |
| `--refresh-dependencies` | 忽略缓存，重新检查远程 |

`--rerun-tasks` 与 `clean` 的区别：前者跳过 up-to-date 判定但保留输出目录，后者删掉产物。怀疑缓存坏掉时先用前者，省时间。

## 项目与任务查看

| 命令 | 说明 |
| --- | --- |
| `./gradlew projects` | 列出所有项目 |
| `./gradlew tasks` | 列出可执行任务 |
| `./gradlew tasks --all` | 含子项目与隐含任务 |
| `./gradlew properties` | 列出项目属性 |
| `./gradlew help --task build` | 看某个任务的详细说明 |
| `./gradlew -m build` | dry run，只打印将执行的任务 |

`-m` 与 `--dry-run` 等价，但它仍会执行配置阶段，所以也能用来验证脚本有没有写错。

## 发布与工具

| 命令 | 说明 |
| --- | --- |
| `./gradlew publish` | 发布到 `publishing` 里配置的仓库 |
| `./gradlew publishToMavenLocal` | 装进 `~/.m2/repository` |
| `./gradlew wrapper --gradle-version 8.10.2` | 改 Wrapper 版本 |
| `./gradlew init` | 新建项目，交互式选类型与 DSL |
| `./gradlew dependencies --write-locks` | 生成依赖锁文件 |
| `./gradlew --write-verification-metadata sha256 help` | 生成依赖校验清单 |
| `./gradlew dependencyUpdates` | 列出可升级依赖，需要 ben-manes 插件 |

`init` 支持非交互：`./gradlew init --type java-application --dsl kotlin --test-framework junit-jupiter`。

## 通用选项

| 选项 | 说明 |
| --- | --- |
| `-p <dir>` / `--project-dir` | 指定项目目录 |
| `-g <dir>` | 指定 Gradle 用户目录 |
| `-P key=value` | 传项目属性，脚本里用 `providers.gradleProperty` 读 |
| `-D key=value` | 传 JVM 系统属性 |
| `--init-script <file>` | 加载初始化脚本，常用于企业统一配置 |
| `--console=plain` | 关掉彩色与进度，CI 用 |
| `--warning-mode all` | 显示所有弃用警告 |
| `--stacktrace` | 出错时打印堆栈 |
| `--continue` | 某任务失败后继续执行其他任务 |
| `-q` | 只输出错误 |

## 几条组合

```bash
# CI 里的标准命令
./gradlew --no-daemon --console=plain build

# 排查「为什么这个依赖是这个版本」
./gradlew dependencyInsight --dependency jackson-databind --configuration runtimeClasspath

# 确认任务图是否符合预期
./gradlew -m build

# 缓存失效时强制重跑
./gradlew build --rerun-tasks

# 首次准备离线缓存
./gradlew build --refresh-dependencies
```

`--no-daemon` 只在 CI 或容器里用，本机开着守护进程才会快。`--console=plain` 能避免日志里出现光标控制字符，很多 CI 平台不加会显示乱码。
