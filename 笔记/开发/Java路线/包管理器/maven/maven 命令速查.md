# maven 命令速查

命令的形态只有一种：`mvn [选项] [阶段或目标]...`。阶段与目标的区别在前面的篇目讲过，这里按使用场景分组，只列常用与容易记混的。

## 日常构建

| 命令 | 说明 |
| --- | --- |
| `mvn validate` | 只做基本校验，不编译 |
| `mvn compile` | 编译主代码到 `target/classes` |
| `mvn test` | 跑单元测试，顺带编译 |
| `mvn package` | 打包到 `target/` |
| `mvn install` | 装进本地仓库，供其他项目引用 |
| `mvn verify` | 跑完集成测试与校验，不装仓库 |
| `mvn clean` | 删 `target` |
| `mvn clean package` | 清掉旧产物再打包 |
| `mvn deploy` | 推到远程仓库 |

`mvn package -DskipTests` 只跳过执行，测试代码照样编译；`-Dmaven.test.skip=true` 连编译都跳过。

## 依赖分析

| 命令 | 说明 |
| --- | --- |
| `mvn dependency:tree` | 打印依赖树 |
| `mvn dependency:tree -Dverbose` | 带上被省略、被调解掉的节点 |
| `mvn dependency:tree -Dincludes=组:构件` | 只看某个坐标的来源 |
| `mvn dependency:analyze` | 找「声明了没用」与「用了没声明」 |
| `mvn dependency:list` | 扁平列表，适合导出比对 |
| `mvn dependency:copy-dependencies` | 把依赖全部拷到 `target/dependency` |

`-Dincludes` 的写法是 `groupId:artifactId`，冒号分隔，可以用 `*`。多值用逗号，`-Dexcludes` 是对应的排除。

## 仓库与网络

| 命令 / 选项 | 说明 |
| --- | --- |
| `-U` | 强制检查 SNAPSHOT 与缺失产物更新 |
| `-nsu` | 本次不检查 SNAPSHOT 更新 |
| `-o` | 离线模式，只用本地仓库 |
| `-C` | 校验和不符即失败 |
| `-c` | 校验和不符只警告 |
| `-ntp` | 不打印下载进度，CI 日志更干净 |

`-o` 在依赖没下全时会直接失败，报 `Cannot access ... in offline mode`。想确认本地够不够，先 `mvn dependency:go-offline`。

## 多模块与并行

| 命令 / 选项 | 说明 |
| --- | --- |
| `-pl a,b` | 只构建指定模块 |
| `-pl a -am` | 连同它依赖的模块一起构建 |
| `-pl a -amd` | 连同依赖它的模块一起构建 |
| `-rf :模块名` | 从指定模块续跑 |
| `-T 1C` | 每个 CPU 核一个线程并行 |
| `-T 4` | 固定 4 线程 |
| `-N` | 不递归子模块，只构建当前 POM |

并行构建与 `-rf` 一起用要小心，续跑依赖本地仓库里前面模块的产物，并行时可能还没写完。

## 诊断与通用选项

### 帮助与自检

| 命令 | 说明 |
| --- | --- |
| `mvn -v` | 版本与 JDK 信息 |
| `mvn help:system` | 系统属性、环境变量、本地仓库路径 |
| `mvn help:effective-pom` | 合并后的 POM |
| `mvn help:effective-settings` | 合并后的 settings |
| `mvn help:active-profiles` | 当前激活的 profile |
| `mvn help:describe -Dplugin=compiler` | 插件有哪些目标与参数 |
| `mvn help:describe -Dcmd=package` | 某阶段默认绑定哪些目标 |
| `-X` | 调试日志，依赖解析细节都在里面 |
| `-e` | 打印完整堆栈 |

`-X` 的输出量很大，配合 `> debug.log 2>&1` 落盘再搜关键字更实际。

## 发布与部署

| 命令 | 说明 |
| --- | --- |
| `mvn deploy` | 按 `distributionManagement` 上传 |
| `mvn deploy -DskipTests` | 跳过测试发布 |
| `mvn install:install-file -Dfile=x.jar -DgroupId=... -DartifactId=... -Dversion=... -Dpackaging=jar` | 手工装本地 jar 进仓库 |
| `mvn versions:set -DnewVersion=1.2.0` | 批量改版本号 |
| `mvn versions:display-dependency-updates` | 列出依赖可更新版本 |
| `mvn versions:display-plugin-updates` | 列出插件可更新版本 |
| `mvn source:jar javadoc:jar` | 产出源码包与文档包 |

`versions:set` 之后还要 `versions:commit` 才会删掉备份文件，直接 `versions:revert` 是回滚。

### 通用选项

| 选项 | 说明 |
| --- | --- |
| `-f <pom>` | 指定 POM 文件，不依赖当前目录 |
| `-s <file>` | 指定用户 settings |
| `-gs <file>` | 指定全局 settings |
| `-t <file>` | 指定 toolchains |
| `-P a,b` | 激活 profile，`!a` 表示排除 |
| `-D key=value` | 设置系统属性 |
| `-q` | 只输出错误 |
| `-B` | 批处理模式，CI 里建议加，输出不带颜色与交互 |
| `-V` | 打印版本后继续执行 |

## 几条组合

```bash
# 干净打包并跳过测试，最常用的 CI 命令
mvn -B -ntp clean package -DskipTests

# 排查某个依赖为什么是这个版本
mvn dependency:tree -Dverbose -Dincludes=com.google.guava:guava

# 看看这次构建到底执行了哪些目标
mvn help:describe -Dcmd=package

# 离线环境第一次准备依赖
mvn dependency:go-offline
```

最后一条在离线前跑一次，能把插件与依赖都拉全。它不能保证 100% 完整，某些插件在运行时才解析的依赖仍会缺，离线报错时按缺失坐标手工补。
