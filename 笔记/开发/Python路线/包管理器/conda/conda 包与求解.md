# conda 包与求解

conda 安装包之前，会先检查依赖能否共存。求解器需要同时考虑安装需求、已有包、channel 优先级和显式 pin。

![从 repodata 到一组精确到构建串的包](Z:/Public/images/conda-solve.svg)

## 版本与匹配规则

### MatchSpec 的基本形式

conda 的需求有一套自己的语法，比 pip 的更宽松也更容易写错。

```text
numpy
numpy=2.1
numpy=2.1.3
numpy>=2.0,<3
numpy 2.1.*
conda-forge::numpy
numpy=2.1.3=py312h5f3ddbf_0
```

单等号在 conda 里不是「精确等于」，而是「前缀匹配」。`numpy=2.1` 会匹配 `2.1.3`、`2.1.0` 等所有以 `2.1` 开头的版本。要精确到某个版本，得写全 `numpy=2.1.3`。

### 通配与区间

`1.2.*` 与 `1.2` 前缀等价。区间用逗号连接，取交集：

```text
python>=3.10,<3.13
```

conda 的版本比较遵循它自己的版本序，与 PEP 440 大体一致但不完全相同。`1.0.0` 与 `1.0` 在这里是两个不同的字符串，匹配时按组件逐段比较。

### 构建串

第三段用等号引出：

```text
numpy=2.1.3=py312_0
```

构建串不是版本，它标识「同一版本的不同编译方式」。想装带 MKL 的版本、或者避开某个有问题的构建时，才会用到它。

### channel 限定

```text
conda-forge::numpy>=2.0
```

它表示「只在这个 channel 里找」。默认行为是所有已配置的 channel 一起参与，由优先级决定取舍。

## channel 优先级

### 三种模式

```powershell
conda config --set channel_priority strict
conda config --set channel_priority flexible
conda config --set channel_priority disabled
```

`strict` 只在第一个含该包的 channel 里找版本。`flexible` 允许从后面的 channel 拿更高版本，但不会为了更高版本去换包名。`disabled` 完全不看来源。

### 为什么 strict 更稳

混用 `defaults` 与 `conda-forge` 时，`flexible` 可能把一条依赖链拆到两个 channel：主包来自 conda-forge，它的某个依赖来自 defaults。两个 channel 对同一个库的构建方式不同，装出来的环境可能出现 ABI 不匹配。

`strict` 的做法更严格：既然第一个 channel 有 numpy，那就全用它。

### channel 的顺序

```powershell
conda config --add channels conda-forge
conda config --append channels defaults
```

`--add` 加在最前面，`--append` 加在最后。顺序就是优先级，改顺序等于改解析结果。

```powershell
conda config --show channels
```

用这条命令查看当前顺序。

## 求解器

### 两个实现

conda 长期使用 Python 写的 classic 求解器，从 23.10 起默认换成 libmamba，底层是 C++ 的 libsolv。

```powershell
conda install numpy --solver=libmamba
conda install numpy --solver=classic
conda config --set solver libmamba
```

libmamba 快得多，尤其在包多、约束松的环境里。classic 的优势是错误信息偶尔更细，遇到疑难无解时可以换回来对照。

### 求解在看什么

候选来自每个 channel 的 `repodata.json`，按平台子目录筛选。约束包括：命令行需求、已装包的现状、`pinned` 文件里的固定项、channel 优先级、以及包元数据里的 `depends` 与 `constrains`。

`constrains` 与 `depends` 不同：前者表示「如果这个包也在环境里，就必须满足某个条件」，不强制安装；后者表示「必须装」。

### 目标函数

满足所有约束的解可能不止一个。conda 会按一组偏好挑：优先不改变已装包的版本，优先更高版本，优先更少变更。这就是为什么 `conda install pandas` 有时会顺带升级 numpy——那是让整体更优的一步。

## 固定与 pin

### pinned 文件

环境里可以有一个固定清单：

```text
<prefix>/conda-meta/pinned
```

```text
numpy 2.1.*
python 3.12.*
```

写在里面的包在求解时被当作硬约束。适合「这个环境必须停在某个大版本」的场合。

### 命令行固定

```powershell
conda install "python=3.12" "numpy<2.2"
```

需求本身就是约束，效果与 pin 类似，但只影响这一次。

### 少改动

```powershell
conda install pandas --freeze-installed
conda install pandas --update-deps
```

`--freeze-installed` 尽量不动已装的包，只在必要时才升级。`--update-deps` 相反，允许连带更新依赖。默认介于两者之间。

装包导致大范围升级时，先加 `--freeze-installed` 试一次，往往能避免意外。

### 只看不动

```powershell
conda install pandas --dry-run
```

它打印「将会做哪些变更」，包括升级、降级、新增、移除。装之前扫一眼这一步，可以提前发现不必要的变更。

## 冲突与无解

### 报错在说什么

```text
UnsatisfiableError: The following specifications were found to be incompatible:
  - python=3.8
  - numpy=2.1 -> python>=3.10
```

读法：把所有需求列出来，找交集为空的那一处。上面这个例子是 Python 版本被钉在 3.8，而 numpy 2.1 要求 3.10 以上。

### 处理顺序

先去掉最严的那条 pin，看是否可解。

再换 channel：某个包在 conda-forge 上可能有适配旧 Python 的构建。

再降主包版本：`numpy=1.26` 往往能与更老的 Python 共存。

最后才建新环境。在旧环境上反复试，很容易把它改成半坏状态。

### 保留现场

求解失败不会改动环境，这一点可以放心。真正危险的是「求解成功但结果不对」——比如为了满足约束把 numpy 降了两个大版本。所以装完要看 `--dry-run` 的输出，或者事后比对 `conda list --revisions`。

### 环境已经乱了

```powershell
conda list --revisions
conda install --revision 2
```

回到出问题之前的那一步，比逐包降级快。没有可用的 revision 时，导出声明重建环境。

## 与 pip 的分工

### conda 不知道 pip 装了什么

pip 装的包只登记在 `dist-info/RECORD`，不在 `conda-meta`。所以：

`conda list` 看不到它们。

`conda install` 求解时不知道它们存在，可能装一个版本冲突的包把环境破坏。

`conda remove` 删不掉它们。

### 一条实用规则

先用 conda 装能装到的，剩下的再用 pip。反过来做（先 pip 后 conda）会让 conda 在不知情的情况下覆盖 pip 装的文件。

在 conda 环境里用 pip 时，务必用该环境的解释器：

```powershell
python -m pip install somepkg
```

裸 `pip` 可能指向另一个环境，装完 import 不到。
