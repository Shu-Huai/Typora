# conda 发行版谱系

conda 是包与环境管理工具，Miniconda 和 Anaconda 则是包含它的发行版。安装 Anaconda 后，仍然用 `conda install` 管理包。

## 三个名字各自指什么

### conda

一个用 Python 写的命令行工具，做两件事：管环境，管包。它有自己的索引格式、自己的依赖求解器、自己的产物格式。

```powershell
conda --version
conda create -n myproj python=3.12
```

这两条命令与装的是哪个发行版无关。任何发行版里的 `conda` 都是同一个工具，差别只在版本新旧。

### Miniconda

一个安装包。装完之后你得到 conda 加一个 Python，以及少量维持它自身运转的基础包，此外什么都没有。

Windows 上的安装包大约 80 MB，装完占几百 MB。它不预装 numpy、pandas、jupyter，需要什么自己装。

### Anaconda Distribution

也是一个安装包，装完同样有 conda 和 Python，但额外预装了四百多个数据科学相关的包：numpy、pandas、matplotlib、scipy、scikit-learn、jupyter 工具集、spyder 等。

安装包约 5 GB，装完占十几 GB。它的定位是「装完就能做数据分析」，代价是大量用不上的包，以及更长的安装与升级时间。

## 它们的关系

### 包含关系

![conda 是工具，Miniconda 与 Anaconda 是两种打包方式](Z:/Public/images/conda-variants.svg)

可以这样理解：conda 是发动机，Miniconda 与 Anaconda 是两台装了同一台发动机、但配置不同的车。

```text
Anaconda Distribution
├── conda（工具）
├── Python
└── 400+ 预装包

Miniconda
├── conda（工具）
├── Python
└── 少量基础包
```

两者都不是「conda 的另一个版本」，也不存在「Anaconda 比 conda 高级」这回事。装了 Anaconda 之后敲的仍然是 `conda install`，装的包也仍然来自同一个 channel 体系。

### 体积与预装包的差异

| | Miniconda | Anaconda Distribution |
| --- | --- | --- |
| 安装包 | 约 80 MB | 约 5 GB |
| 装完占用 | 几百 MB | 十几 GB |
| 预装包 | 基础运行所需 | 四百多个 |
| 首次可用时间 | 装完还要自己装依赖 | 装完即可开工 |
| 升级成本 | 低 | 高，动辄解几百个包 |

预装包不是优势也不是劣势，它是一个取舍。预装的东西你未必用，用不到的部分仍然占空间、仍然参与求解。

### 用的不是同一套 channel

这一点最容易被忽略：Miniconda 与 Anaconda 默认都指向 `defaults`，也就是 Anaconda 公司运营的 channel。包来自哪里由 `.condarc` 决定，与装的是哪个安装器无关。

所以你完全可以在 Miniconda 上只用 conda-forge，也可以在 Anaconda 上把 channel 换成 conda-forge。发行版决定的是初始状态，不锁定后续行为。

## 同一件事的不同路线

### Miniforge

社区维护的安装器，体积与 Miniconda 接近，默认 channel 是 conda-forge，通常还带一个 `mamba`。它的存在理由很直接：给不想依赖 `defaults` 的人一个开箱即用的起点。

### mamba 与 micromamba

`mamba` 是 conda 的替代实现，用 C++ 重写，求解走 libsolv，命令几乎一一对应：`mamba install`、`mamba create`。较新的 conda 已经内置 libmamba 求解器，纯速度差距没有早年那么夸张，但 `mamba` 在输出可读性与大环境求解上仍更好用。

`micromamba` 是单文件静态二进制，不需要 Python 就能跑。它适合容器、CI、以及不想装一整套 conda 的场合。

这些工具使用相近的包与环境体系：读同一份 `.condarc`、同一批环境目录、同一批 channel。混用不会打架，前提是别同时改同一个环境。

### 商业条款

`defaults` channel 由 Anaconda 公司运营，其使用受服务条款约束。官方口径里，组织规模超过一定门槛（现行说法是 200 人以上）使用 `defaults` 需要商业授权。

conda-forge 由社区维护，没有这层限制。这也是不少团队把默认 channel 整个换成 conda-forge 的原因。

## 怎么选

### 按场景

想快点开始、机器空间充足、做的是教学或数据分析入门：Anaconda Distribution。

要长期维护项目、环境要进版本控制、服务器上装：Miniconda 或 Miniforge。

明确只用 conda-forge、或者对 `defaults` 的条款有顾虑：Miniforge。

容器镜像、CI、只需要一个能装包的二进制：micromamba。

### 常见的错误理解

「装 Anaconda 就等于装了 conda，所以不用再管 conda 版本。」不对，conda 会独立升级，`conda update conda` 与发行版无关。

「Miniconda 是精简版 conda，功能少。」不对，功能完全一样，少的只是预装包。

「Anaconda 装的包更稳定。」不对，包来自 channel，与安装器无关。稳定与否取决于 channel、版本固定与测试。

「装了两个发行版会冲突。」会，因为两者都往 PATH 写自己的目录、都注册 `conda` 命令。同一台机器上只保留一个。

## 迁移与共存

从 Anaconda 换到 Miniconda，不需要重装环境。环境目录是独立的，只要新的 conda 能看到它。

```powershell
conda config --show envs_dirs
conda env list
```

`envs_dirs` 里的目录会被扫描。把旧的环境目录加进去，`conda activate` 仍然能用。确认新环境可用之后再卸旧的，别在同一天做这两件事。

卸载 Anaconda 时注意三处残留：安装目录、用户目录下的 `.conda` 与 `.condarc`、以及 PATH 与 PowerShell profile 里被 `conda init` 写入的初始化片段。只删目录会留下一个指向不存在路径的 PATH 项。

反过来，从 Miniconda 升到 Anaconda 没有平滑路径，本质是装一个新发行版再把环境接过去。多数情况下没必要，需要哪些包直接 `conda install` 就行。
