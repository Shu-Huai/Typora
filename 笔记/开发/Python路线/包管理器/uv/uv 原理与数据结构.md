# uv 原理与数据结构

uv 使用 Rust 实现，解析策略、并发下载和缓存复用也影响它的性能。下面分别说明求解、锁文件、缓存和安装过程。

## 求解

### 约束满足

依赖求解本质是约束满足：给定一组带版本区间的依赖，找一个满足全部约束的版本赋值。

$$
\text{Solve}(C) = \arg\max_{\pi}\ \text{pref}(\pi)\quad \text{s.t.}\quad \pi \models \bigwedge_{c \in C} c
$$

$C$ 是约束集合，$\pi$ 是一个「包 → 版本」的赋值，$\text{pref}$ 是偏好函数，通常倾向最新版本。这类问题一般情形下是 NP 难的，实际工具靠回溯搜索加冲突学习，在真实规模上做到毫秒级。

### PubGrub 的冲突学习

uv 用的是 PubGrub，即 Dart 和 Cargo 使用的那个算法。它和朴素回溯的差别在于遇到冲突时的处理：不止回退一步，还会推导出「哪一组约束互相矛盾」，把这个结论记成新约束，于是不会再进同一个死胡同。

$$
\text{conflict} \Rightarrow \text{learned}:\ \neg(a \wedge b) \equiv (\neg a \vee \neg b)
$$

朴素回溯撞墙后可能换个顺序又走一遍同样的死路。PubGrub 把矛盾记住，搜索空间单调收缩。工程上还有两个加速点：元数据并发拉取，只取 `METADATA` 不下载 wheel；版本快照在进程内缓存，同一个包在多个依赖分支上只解析一次。

### 规模控制的三个旋钮

候选排序默认最新优先，写成显式偏好能改这个顺序；`--exclude-newer` 把时间当约束，只考虑某个日期之前的版本，复现「上周还能装」的场景常用它；`--fork-strategy` 控制按 Python 版本分叉的粒度，取值越保守，锁里同一包的版本数越多，跨版本兼容性也越好。三者一起把通用锁的搜索空间压回可接受范围。

### 失败时的输出

报错按「谁要求了什么、因此哪个版本不可用」的链条列出，顺着读通常能直接定位到那个过窄的约束。

## 通用解析

### marker 是什么

传统工具的锁文件记的是「当前机器的解」。uv 的锁记的是「所有可能机器的解的并集」，靠 marker 表达式区分。

![universal 解析：一次求解，处处还原](Z:/Public/images/uv-universal-resolution.svg)

marker 是 PEP 508 定义的布尔表达式，可以引用 `sys_platform`、`platform_machine`、`python_version`、`os_name` 等变量。

```toml
[[package]]
name = "colorama"
version = "0.4.6"
marker = "sys_platform == 'win32'"
```

### 代价与收益

`uv.lock` 顶部的 `resolution-markers` 记下解析时枚举过的环境切片。求解器在这些切片上分别求值，再合并成一个文件。代价是文件更大、求解更慢；收益是同一份锁能在 Windows 开发机、Linux CI、macOS 打包机上得到一致结果，不必到目标平台上重新 lock。

### marker 也影响版本

不只是平台标签，它也参与版本选择。典型例子是同一个包在 Python 3.9 和 3.12 上上限不同。

```toml
[[package]]
name = "numpy"
version = "1.26.4"
marker = "python_version < '3.13'"
```

这个设计带来一个常被误解的现象：`uv.lock` 里出现的包不一定装在你当前环境里。判断实际装了什么看 `.venv` 或 `uv pip list`，别看锁文件。

### 一条隐性约束

marker 只能表达环境差异，表达不了「因为依赖 A 所以要 B 的旧版本」这种条件。后者由求解器的依赖边处理，落进锁里就是普通的 `dependencies` 关系。

## 锁文件

`uv.lock` 是 TOML，结构稳定且可读，语义由 uv 独占。

```toml
version = 1              # 格式主版本
revision = 3             # 同一版本内的修订号
requires-python = ">=3.12"
resolution-markers = ["sys_platform == 'win32'", "sys_platform != 'win32'"]

[[package]]
name = "numpy"
version = "2.1.3"
source = { registry = "https://pypi.org/simple" }
dependencies = [{ name = "numpy" }]
sdist = { url = "...", hash = "sha256:..." }
wheels = [
    { url = "...cp312-cp312-win_amd64.whl", hash = "sha256:..." },
    { url = "...cp312-cp312-manylinux_x86_64.whl", hash = "sha256:..." },
]
```

### 字段

可复现性全靠四个。`source` 区分来源类型（registry、git、path、url）；`wheels` 记每个平台的产物与哈希；`dependencies` 记包之间的边；`marker` 决定条目在什么条件下生效。有哈希在，索引被投毒这类攻击在还原阶段就会失败，不需要额外校验步骤。

### revision 与兼容

`revision` 是升级兼容的关键。格式有小改动只提 `revision`，破坏性变更才提 `version`。团队里出现「旧版 uv 读不了新锁」时，差异一定在 `version` 上。

### 确定性

同样的输入、同样的 uv 版本，产出的字节一致。所以它在版本库里的 diff 稳定，不会因机器不同反复抖动。

## 缓存

缓存是 uv 磁盘占用的主体，也是它删掉环境还能秒级重建的原因。

![缓存与硬链接：磁盘上只留一份](Z:/Public/images/uv-cache-hardlink.svg)

### 桶布局

缓存按桶组织，每个桶独立版本化，格式变更时新旧 uv 能共存于同一目录。

```text
%LOCALAPPDATA%\uv\cache\
├── archive-v0\<hash>\      解压后的包内容（硬链接的源）
├── wheels-v0\             下载的 wheel 原件
├── sdists-v0\             下载的源码分发包
├── builds-v0\             从源码构建出的产物
├── simple-v0\             索引元数据的 HTTP 缓存
└── interpreter-v0\        下载的 Python 解释器
```

### 硬链接与跨卷

安装时 uv 从 `archive-v0` 的解压目录向 `.venv` 建硬链接，两个项目引用同一个包时磁盘上只有一个物理文件。链接方式由 `UV_LINK_MODE` 控制，可选 `hardlink`、`symlink`、`copy`、`clone`（macOS 的写时复制）。

硬链接不能跨文件系统，这条限制直接决定 Windows 上的体验。缓存默认在 `%LOCALAPPDATA%`，也就是 C 盘，项目放在 D 盘时 uv 只能退化成复制。安装照样正确，但变慢，占用也翻倍。

```powershell
$env:UV_CACHE_DIR = "D:\uv-cache"   # 与项目同卷
```

### 瘦身

缓存不会自己瘦身。`uv cache prune` 只清掉已经没有任何环境引用的条目，`uv cache clean` 整体清空。前者可以日常跑，后者只在怀疑缓存损坏时用。

占用大小大致等于「所有项目依赖去重后的体积」再加上几块巨型包，常年开发的机器上几十 GB 不稀奇。把缓存放在容量充足的卷上，应该在安装时就定好，而不是等磁盘空间耗尽再迁。

### 失效判定

按来源分档，理解它有助于查「明明改了代码却没生效」。

| 来源 | 缓存键 |
| --- | --- |
| registry 包 | HTTP 缓存头 + 包名版本 |
| git 依赖 | 解析后的 commit hash |
| 路径依赖 | `pyproject.toml`、`setup.py`、`setup.cfg` 的修改时间 |
| 直接 URL | URL 本身 + HTTP 缓存头 |

路径依赖的判定是启发式的。只改 `src/` 里的代码不触发重建（可编辑安装除外），只有元数据文件变化才会。要更细的键就用 `tool.uv.cache-keys` 显式声明。

## 并发

### 两层锁

多个 uv 进程并发操作同一份缓存和同一个环境是安全的，两层锁保证了这一点。

- 缓存层支持多读多写，写入走临时文件加原子替换，中断的条目会在下次被识别并丢弃。
- 环境层对目标 `.venv` 加文件锁，避免两个进程同时往一个环境装包。`uv cache clean` 这类破坏性操作会等其他进程结束，默认超时 5 分钟，可用 `UV_LOCK_TIMEOUT` 调整。

由此有一条硬规则：不要手工删改缓存目录里的文件。缓存内部维护着条目与索引的一致性，外部改动会让 uv 读到损坏状态，而这类错误往往表现为「包内容缺失」，不是明确报错。

### 等待

并发安全的代价是等待。两个 `uv sync` 同时跑，第二个会阻塞到第一个结束。CI 的并行 job 如果共享缓存目录就会排队，正确做法是每个 job 用自己的缓存，或者干脆不共享。

## 性能

把前面几节收拢，速度来自四个可以分开的设计，不是单一因素。

![官方基准总览](Z:/Public/images/uv-benchmark-light.svg)

### 四个来源

并发。元数据请求、下载、解压同时进行，pip 长期是串行的，依赖越多差距越大。

少下载。解析阶段只取 `METADATA`，不把整个 wheel 拉下来再判断依赖。这一条常被忽略，它把解析和下载彻底解耦了。

硬链接。缓存里已有内容时安装接近零拷贝，热环境重建能低到零点几秒。

![温安装：缓存命中时的差距](Z:/Public/images/uv-install-warm.png)

通用锁。一次求解覆盖所有平台，省掉了「换机器重新解析」这件事本身。

![温解析：锁存在时的差距](Z:/Public/images/uv-resolve-warm.png)

### 与语言的关系

四个来源里只有第一个和语言直接相关，其余三个都是设计选择。这也解释了为什么别的 Rust 包管理器未必有同样的速度，语言只是把设计上的优势兑现得更彻底。
