# pip 原理与数据结构

一次 `pip install` 涉及依赖解析、元数据读取、缓存和文件安装。下面按执行过程说明这些环节，以及失败后可能留下的状态。

![wheel 的内部结构与各文件的作用](Z:/Public/images/pip-wheel-layout.svg)

## 一次安装的流水线

### 四个阶段

```text
取候选 → 定版本 → 拿产物 → 落盘
resolve    resolve   prepare   install
```

第一阶段拉索引页面，得到每个包的可用版本与文件名。第二阶段在候选上做回溯搜索，产出一组确定版本。第三阶段为每个确定版本找到合适的产物：有 wheel 就下 wheel，没有就下 sdist 并现场构建。第四阶段解包、写文件、登记 `RECORD`。

四个阶段的失败表现完全不同，日志里能据此定位：

| 阶段 | 典型报错 |
| --- | --- |
| 取候选 | `Could not find a version that satisfies...`、连接超时 |
| 定版本 | `ResolutionImpossible`、冲突链 |
| 拿产物 | `Failed building wheel for...`、`No matching distribution` |
| 落盘 | `Permission denied`、`[Errno 13]`、文件被占用 |

### 并发模型

下载是并行的，默认按需开若干连接；解析是串行的；构建默认隔离在临时环境里，一次一个。所以「下载很快但总时间很长」通常意味着卡在构建上。

### 隔离构建

sdist 需要构建时，pip 会新建一个临时虚拟环境，把 `[build-system]` 里声明的依赖装进去，再调用后端。这就是 PEP 517 的构建隔离。

```powershell
pip install --no-build-isolation somepkg
```

跳过隔离能省一次依赖安装，代价是当前环境必须已经具备构建依赖。

## 元数据的三种取法

### 下载 wheel 读 METADATA

最直接：把整个 wheel 下下来，解压出 `*.dist-info/METADATA`。缺点是流量大，一个几十 MB 的包只为了读几百字节。

### PEP 658 旁路元数据

索引在文件旁边额外提供一份 `.metadata`，pip 直接取它，不必下完整产物。

```text
https://files.example.com/numpy-2.1.3-...whl.metadata
```

支持这个扩展的镜像，解析阶段的下行流量能降一到两个数量级。国内镜像多数已经支持，判断方法是看日志里有没有大量 `.metadata` 请求。

### sdist 构建元数据

sdist 没有现成元数据，只能问构建后端。PEP 517 定义了 `prepare_metadata_for_build_wheel`，后端可以在不产完整 wheel 的情况下只回元数据。

不实现这个钩子的后端，pip 只能真的把 wheel 构建出来再读，代价最大。

### 代价对照

| 情形 | 需要下载 | 需要构建 |
| --- | --- | --- |
| wheel + PEP 658 | 几 KB | 否 |
| wheel | 整个 wheel | 否 |
| sdist + 元数据钩子 | 整个 sdist | 轻量 |
| sdist 无钩子 | 整个 sdist | 完整构建 |

这张表解释了一个常见现象：同样的 requirements，换个镜像速度差好几倍，差别往往就在第一行与第二行之间。

## wheel 的格式

### 目录结构

wheel 是一个 zip，解压后大致是：

```text
requests/
requests-2.32.3.dist-info/
├── METADATA
├── WHEEL
├── RECORD
├── entry_points.txt
└── top_level.txt
```

### RECORD

每行一条 `路径,哈希,大小`，哈希是 `sha256=` 加 base64。

```text
requests/__init__.py,sha256=...,4821
requests-2.32.3.dist-info/METADATA,,
```

`RECORD` 自己那一行的哈希与大小留空，这是规范允许的特例。卸载、`pip check`、`--require-hashes` 的安装后校验都依赖它。

### WHEEL 与 tag

`WHEEL` 记录格式版本、生成器、以及 `Root-Is-Purelib`。纯 Python 的包该值为 `true`，安装时进 `purelib`；带 C 扩展的进 `platlib`。两者的物理位置通常相同，但在 `--prefix`、`--root` 这类场景下会分开。

### .data 目录

wheel 里可以有一个 `*.data/` 目录，按用途分子目录：

```text
pkg-1.0.data/
├── scripts/     # 命令行脚本
├── data/        # 数据文件，装到 sys.prefix
├── headers/     # C 头文件
├── purelib/     # 强制进纯 Python 目录
└── platlib/     # 强制进平台目录
```

命令行工具的入口就是从这里铺到 `Scripts` 或 `bin` 的。

## 缓存的数据结构

![pip 缓存目录的布局与清理边界](Z:/Public/images/pip-cache-layout.svg)

### http-v2

HTTP 层的响应缓存，按 URL 计算键，响应体单独存文件。它缓存的是「请求结果」，包含索引页面与下载的文件。

### wheels

从 sdist 构建出来的 wheel 会存一份，下次装同一个 sdist 就不必再构建。这是 pip 缓存里最值钱的部分，尤其对需要编译的包。

### 键怎么算

HTTP 缓存的键是 URL 的哈希；wheel 缓存的键还包含构建环境与 sdist 的内容哈希。所以升级 Python 版本后，旧 wheel 基本失效，需要重新构建。

### 清理边界

```powershell
pip cache purge
```

清空之后，下一次安装会重新下载。它不影响已装环境，也不影响构建好的项目产物。磁盘紧张时这是安全的清理点，但要接受几天内变慢。

## 安装事务与磁盘状态

### 先解包到临时目录

pip 不会边下载边往 `site-packages` 写。它先把 wheel 解到一个临时目录，再整体移入目标位置。

### 写入与登记

文件写完之后才生成或更新 `RECORD`。这个顺序意味着一件事：如果在写文件与写 `RECORD` 之间中断，环境里会留下「文件在、记录不在」的状态。

### 中断会留下什么

常见的残留有三种：

半截的临时目录（`pip-*` 前缀），下次安装不会复用。

已解包但没登记的包目录，`pip list` 看不到它，但 `import` 可能成功。

`Scripts` 下的脚本已生成、包却缺失，表现为命令存在但一跑就报 ImportError。

Windows 上文件被占用时，删除与替换会失败，残留更难清理。这也是容器与 CI 里 pip 表现更稳定的原因之一：没有别的进程持有文件句柄。

### 没有全局锁

pip 不在环境上持有锁。两个 pip 进程同时往同一个 `site-packages` 装东西，结果不可预测：可能互相覆盖，可能一个成功一个报 `RECORD` 不一致，也可能都「成功」但环境已损坏。

并行安装只在目标环境互不相同时安全，比如每个 CI 作业一个 venv。

## 为什么 pip 慢

慢的原因可以逐层拆开：

索引请求多。要拿全量版本列表，包多时请求量大，且默认串行。

元数据要靠下载。镜像不支持 PEP 658 时，每个候选都要下整个产物。

sdist 构建。没有 wheel 的包要现场编译，几秒到几分钟不等。

没有跨项目缓存复用。每次解析都从头算，锁文件只记录结果，不加速过程。

磁盘写入。数百个小文件的创建与元数据更新，在 Windows 上尤其慢。

这几项里，只有第一项与第二项能靠换镜像解决，第三项靠预构建 wheel 解决，后两项是结构性的。
