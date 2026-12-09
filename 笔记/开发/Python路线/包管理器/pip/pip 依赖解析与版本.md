# pip 依赖解析与版本

pip 需要搜索候选版本，找到同时满足依赖条件的组合。这个过程有时比下载更耗时。理解版本约束和回溯过程，有助于阅读解析失败的报错。

![回溯搜索：先选最高版本，无解就退回换一个](Z:/Public/images/pip-resolve-backtrack.svg)

## 需求的写法

### 名字与版本条件

一条需求由名字加可选的条件组成，语法由 PEP 508 规定。

```text
requests
requests>=2.28
requests>=2.28,<3
requests~=2.28
```

逗号是「且」，没有「或」。同一行里写多个条件是取交集，所以 `>=2.28,<2.30` 表示区间。

### 环境标记

分号后面可以挂 marker，按当前环境求值。

```text
colorama; platform_system == "Windows"
tomli; python_version < "3.11"
pytest; extra == "test"
```

可用的变量有 `python_version`、`python_full_version`、`platform_system`、`sys_platform`、`platform_machine`、`implementation_name` 等。marker 在解析时求值，为假的需求整条消失，不会进入候选集。

### 直接引用

可以绕过索引，直接给 URL 或本地路径。

```powershell
pip install https://example.com/pkg-1.2.3-py3-none-any.whl
pip install ./vendor/localpkg
pip install "pkg @ https://example.com/pkg-1.2.3.tar.gz"
```

直接引用把版本固定死，解析器只需确认它的依赖是否满足。代价是这类需求无法参与版本协商，也就没法被升级。

### extras

`requests[socks]` 会额外引入 `PySocks`。extras 在 `Requires-Dist` 里表现为 `extra == "xxx"` 的 marker，所以它并不改变解析器的算法，只是让更多需求参与进来。

## 版本条件

### 操作符

| 写法 | 含义 |
| --- | --- |
| `==1.2.3` | 精确等于，也支持 `==1.2.*` 前缀匹配 |
| `!=1.2.3` | 排除 |
| `>=1.2`, `<=1.2` | 区间端点 |
| `>1.2`, `<1.2` | 开区间，按 PEP 440 的排序比较 |
| `~=1.2.3` | 兼容释放，等价于 `>=1.2.3, ==1.*` |
| `===1.2.3` | 字符串完全相等，不做规范化 |

`~=1.2.3` 是最容易误用的一个。它要求最后一段可以变：`>=1.2.3,<1.3`。写 `~=1.2` 则放宽到 `<2.0`。段数不同，含义不同。

### 预发布的规则

默认情况下，pip 只在两种情形考虑预发布版：需求里显式写了预发布版本（`>=1.0b1`），或者没有其他可用版本。`--pre` 强制放开。

这条规则会带来意外。写 `>=1.0` 时，`1.1rc1` 不会入选，即使它是索引上最新的。有些包长期只发 rc，就成了「找不到可用版本」的来源。

### 几个陷阱

`==1.2` 匹配的是 `1.2`，不是 `1.2.0`。PEP 440 规定了补零等价，所以 `1.2` 与 `1.2.0` 视为同一版本；但 `1.2.*` 放行 `1.2.9` 却不放行 `1.3`。

本地版本号 `1.2.3+cu121` 只用于同版本的区分，不参与跨版本比较。带本地标记的需求不会匹配索引上的普通版本。

## 解析的过程

### 候选从哪来

解析器先连索引，拿到每个包所有版本的列表，再按需求里的条件筛掉一部分，剩下的按版本从高到低排序。排序优先用 wheel，同版本优先用新文件，`--prefer-binary` 会把 sdist 排到后面。

### 回溯

拿到候选后，pip 逐个尝试：选最高版本，读它的依赖，把依赖加入待解列表。若某个依赖无解，退回到上一个选择点换一个版本。这就是回溯搜索。

```text
选 A 3.0 → 需要 B>=2 → 索引上 B 只有 1.8 → 失败
回退选 A 2.5 → 需要 B>=1.5 → B 1.8 满足 → 成功
```

### 代价

最坏情况下搜索空间是各包版本数的乘积，指数级。实际中靠三个因素压住：条件筛选会大幅剪枝、依赖图通常很浅、失败会记住冲突原因避免重复尝试同类组合。

$$T \approx \prod_{i=1}^{n} |V_i| \quad \text{（未剪枝的上界）}$$

包多、约束松、索引上版本又全的项目，解析会明显变慢。这时限制候选范围比换机器有用：钉住几个大版本，或者用约束文件收紧区间。

### 冲突信息

解析失败时 pip 给的是冲突链，形如：

```text
The conflict is caused by:
    The user requested urllib3<1.27
    botocore 1.34.0 depends on urllib3<1.27,>=1.21.1
    requests 2.32.3 depends on urllib3<3,>=1.21.1
```

读法是从最后一条往上找：所有需求里区间交集为空的那一处，就是根因。上面这个例子其实不冲突，真冲突时长这样：

```text
The conflict is caused by:
    The user requested urllib3==2.0.0
    botocore 1.34.0 depends on urllib3<1.27
```

这时要么放宽 botocore 的版本要求，要么放弃钉死 urllib3。

## 控制解析行为

### 升级策略

```powershell
pip install --upgrade requests
pip install --upgrade --upgrade-strategy eager requests
```

默认是 `only-if-needed`：只升级你点名的包，依赖保持原样，除非现有版本不满足。`eager` 会把所有依赖都升到最新，容易一次改动一大片，也容易撞上不兼容。

### 约束文件

`-c` 提供的约束只限制版本，不主动安装。

```powershell
pip install -c constraints.txt -r requirements.txt
```

这个区别很实用：把项目里所有包的上限写进 `constraints.txt`，安装时套上，不需要为了约束而多装东西。

### 平台与产物筛选

```powershell
pip install --only-binary=:all: numpy
pip install --no-binary=:all: somepkg
```

`--only-binary` 在 CI 里很有价值：一旦某个包没有可用 wheel，立刻失败，而不是悄悄走编译分支、在几分钟后超时。

### 强制忽略

`--ignore-requires-python` 跳过 `Requires-Python` 检查。它绕过的是真实约束，只建议在明确知道后果时用。

## 结果的可重现

### report

`--report` 把解析结果写成 JSON，包含每个包的版本、来源 URL、哈希、依赖。

```powershell
pip install --dry-run --report report.json -r requirements.txt
```

`--dry-run` 加 `--report` 可以得到一份「如果装会装什么」的清单，不改环境。做审计或比对两个环境的差异时很顺手。

### pip lock

`pip lock` 生成 `pylock.toml`，是标准化的锁文件格式。

```powershell
pip lock -o pylock.toml
```

它仍标着 EXPERIMENTAL，而且给出的锁只对当前 Python 版本与平台有效，跨平台复现要另外处理。相比 `--report`，它的价值在于格式被规范化、带完整哈希，可以直接用于 `--require-hashes` 的校验安装。

### 与 freeze 的差别

`pip freeze` 只是把当前环境里所有包名与版本列出来，不带哈希、不带来源、不区分直接依赖与传递依赖。用它当锁文件，重装时会被当成一堆直接需求，解析空间比原来大得多，结果可能不同。

`pip inspect` 的输出更完整，包含依赖关系与元数据，适合程序化处理。

## 解析不解决的事

解析器只保证「本次安装的这组包互相兼容」。它不知道你三天前装过什么，也不会为了新装的包去调整旧包的版本。所以环境会随着一次次安装慢慢漂移，直到某次 `pip check` 报出矛盾。

要避免这种漂移，只能从声明层控制：requirements 写清直接依赖，约束文件收紧上限，锁文件固定整棵依赖树，每次都在干净环境里重建。
