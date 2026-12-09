# conda 原理与数据结构

conda 需要下载索引、求解依赖，再把包文件链接到环境中。索引规模影响求解速度，包内的前缀记录则会影响环境迁移。

## repodata 的结构

### 一份索引长什么样

每个 channel 的每个平台子目录下有一份 `repodata.json`：

```json
{
  "info": { "subdir": "win-64" },
  "packages": {
    "numpy-2.1.3-py312h5f3ddbf_0.tar.bz2": {
      "name": "numpy",
      "version": "2.1.3",
      "build": "py312h5f3ddbf_0",
      "depends": ["python >=3.12,<3.13", "libblas >=3.9"],
      "sha256": "...",
      "size": 12345678
    }
  },
  "packages.conda": { "...": {} },
  "removed": ["..."],
  "repodata_version": 1
}
```

`packages` 是旧格式的归档，`packages.conda` 是新格式。两者内容重叠，用哪个由客户端决定。

### 为什么它很大

conda-forge 的 `win-64` 索引有几十万个条目，未压缩时几百 MB。每次 `conda install` 都要先拿到它，这是首屏延迟的主要来源。

缓解手段有几层：服务器提供 `.zst` 压缩版本；客户端缓存并在过期前复用；libmamba 解析比 Python 解析快一个量级。

### 子目录与 noarch

`noarch` 里的包不区分平台，主要是纯 Python 包。它的索引比平台相关的索引小得多，也更容易被缓存。

## 包的内部结构

### 两棵子树

```text
numpy-2.1.3-py312h5f3ddbf_0.conda
├── info/
│   ├── index.json       # 名称、版本、依赖、构建串
│   ├── paths.json       # 文件路径、大小、sha256
│   ├── files            # 旧格式的清单
│   └── about.json       # 许可证、主页
└── lib/, Scripts/, ...  # 待安装内容
```

`paths.json` 是安装时的依据：conda 按它逐个建链接，并按它登记账本。卸载时反向操作。

### `.conda` 与 `.tar.bz2`

`.conda` 是 zip 容器，里面装两个 zstd 压缩的 tar：`pkg-*.tar.zst` 与 `info-*.tar.zst`。分开的好处是可以只取 `info` 部分，不必解压整个包——求解时只需要元数据。

`.tar.bz2` 是旧格式，整包一起压缩，读元数据要解全部。新包基本都用 `.conda`。

## 安装事务

### 顺序

```text
求解 → 下载 → 校验 → 解压到缓存 → 链接进前缀 → 写 conda-meta → 写 history
```

每一步都可中断，恢复策略不同：下载中断会重试；链接阶段中断会留下半个环境，需要用 `conda install --force-reinstall` 修；写账本中断会导致「文件在、记录不在」，`conda doctor` 能查出来。

### 没有事务回滚

conda 不会在失败时把已做的改动整体撤销。它做的是「尽量做完」，失败后停在中间状态，需要人工介入。

`conda list --revisions` 提供的是事后回退，不是原子性。

## 缓存与硬链接

![包缓存与多个环境共享数据块](Z:/Public/images/conda-cache.svg)

### 缓存里有什么

```text
pkgs/
├── numpy-2.1.3-py312h5f3ddbf_0.conda
├── numpy-2.1.3-py312h5f3ddbf_0/
├── cache/
└── urls.txt
```

归档文件与解压后的目录并存。解压目录是链接源，归档文件用于校验与重装。

### 硬链接怎么省空间

把包装进环境时，conda 对每个文件做硬链接：目录项不同，数据块共享。

```text
pkgs/numpy-.../lib/numpy/core/_multiarray.pyd   ←→   envs/A/Lib/site-packages/numpy/...
```

两个路径指向同一个 inode，删掉环境不会删数据，只要缓存还在。

退化条件有三个：跨文件系统、文件系统不支持硬链接、显式 `--copy`。退化后是复制，空间翻倍，功能不变。

### 前缀重写

包里的文件在打包时用的是占位前缀。安装时，conda 把文本文件里的占位符替换成实际前缀；二进制文件则用一个固定长度的占位串，替换后长度不变，以免破坏偏移。

这就是环境不能搬的根本原因：路径已经被写进文件内容，不只是目录结构。

## 环境账本

### conda-meta 的组成

```text
conda-meta/
├── history                              # 按时间顺序的操作记录
├── numpy-2.1.3-py312h5f3ddbf_0.json     # 每个包一份
└── python-3.12.7-h..._0.json
```

包的 JSON 里有 `files`、`paths_data`、`link`、`channel`、`url`、`depends` 等字段。`link` 记录它是硬链接还是复制，卸载时据此处理。

### history 的形状

```text
==> 2026-11-15 21:03:12 <==
# cmd: conda install numpy
+win-64::numpy-2.1.3-py312h5f3ddbf_0
+win-64::libblas-3.9.0-...
```

每行前面的 `+` 表示新增，`-` 表示移除。`--revision` 就是回放到某个时间点。

### 账本与磁盘不一致

常见原因：手工删文件、被其他工具覆盖、安装中断。表现是 `conda list` 与 `import` 的结果对不上。

```powershell
conda doctor
```

它按账本核对磁盘，列出缺失与多余的文件。修的办法通常是 `conda install --force-reinstall <pkg>`，而不是手工补文件。

## 求解的复杂度

### 为什么它是指数问题

把每个候选包的「装或不装」看作布尔变量，依赖关系写成子句，整个问题就变成布尔可满足性。最坏情况下，判定需要指数时间。

$$2^{n}\ \text{种赋值，} n \text{ 为候选包数量}$$

实际能跑，靠的是三件事：约束剪枝、启发式选择变量顺序、以及冲突学习（学会哪些组合必然失败，之后不再尝试）。

### 为什么 conda 比 pip 慢

候选数量级不同。PyPI 上一个包几十个版本，conda-forge 上一个包可能有几十个版本乘以几十个构建串。

约束更绕。构建串、channel 优先级、`constrains` 都在约束里，搜索空间更大。

索引更大。几十万条目的 `repodata.json` 要先解析进内存。

libmamba 把第三项的解析成本降下来，也把前两项的搜索做得更快，但它改不了「候选多」这个事实。

### 什么会让它变慢

channel 多。每个 channel 一份索引，解析成本线性叠加。

约束松。没有任何 pin 时，求解器要在更大的空间里找最优解。

环境大。已装包都是约束，几百个包的环境每次操作都要重新满足一遍。

对应的优化手段：缩减 channel 数量、用 `--freeze-installed` 减少变动、把大环境拆成小环境。
