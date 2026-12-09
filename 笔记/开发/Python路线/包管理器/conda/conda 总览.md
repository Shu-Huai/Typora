# conda 总览

conda 同时管理包和环境，支持 Python 以外的依赖。解释器、编译器、C 库、命令行工具，以及 R、Node 等生态的包，都可以通过它的包格式和 channel 分发。

![Miniconda、Anaconda、Miniforge 共用同一个 conda](Z:/Public/images/conda-variants.svg)

## 它解决的是什么

### 语言以外的依赖

Python 的包管理器只管 Python 包。装 numpy 时它拿到的是 wheel，里面已经编好；如果某个包装不上 wheel，就得靠系统里预装的编译器与数学库。这一步不在包管理器的职责范围内，于是同一份 `requirements.txt` 在不同机器上成功率差别很大。

conda 的做法是把这些非 Python 依赖也做成包：`libblas`、`openblas`、`mkl`、`libgcc-ng`、`cuda-runtime`，全都有版本、有构建、有依赖声明。装 numpy 时，数学库作为依赖被一并装进同一个前缀，不碰系统。

### 二进制兼容

conda 包是按平台与 ABI 预编译的。同一个包名在 `win-64`、`linux-64`、`osx-arm64` 下是三个不同的产物，各自的构建串不同。用户侧不需要选 tag、不需要编译。

```text
numpy-2.1.3-py312h5f3ddbf_0    # Windows x64
numpy-2.1.3-py312h5f3ddbf_0    # 同一个名字，不同平台由子目录区分
```

### 跨平台分发

一套 `environment.yml` 可以在三个平台上重建出各自可用的环境。只要 channel 里有对应产物，命令与声明都不用改。

### 求解放到整个前缀

pip 的解析只覆盖这次要装的东西。conda 的解析覆盖整个环境：已装的包、被固定的包、channel 优先级，全都进约束。这换来了更强的可复现性，代价是求解更慢，也更容易出现「一次安装改动一大片」。

## 一个环境是一棵前缀

conda 不用「虚拟环境」这个词，它说环境就是一个前缀目录，里面有一整套完整的树：解释器、标准库、`site-packages`、脚本、元数据。

![environment 就是磁盘上的一个前缀](Z:/Public/images/conda-concepts.svg)

这件事的后果值得记住：

激活环境改的是 PATH 与几个 `CONDA_` 变量，不是切换某个 Python 的开关。

包里的路径在安装时被重写成这个前缀，所以环境不能随便改名或搬到别的绝对路径。

同一个包装进两个环境，磁盘上只存一份数据，靠硬链接共享。

## 包与 channel

channel 是包的来源。每个 channel 提供按平台分目录的索引，conda 从这里挑候选。

```text
defaults        repo.anaconda.com，Anaconda 公司与 Miniconda 的默认来源
conda-forge     anaconda.org/conda-forge，社区维护，包最全
```

优先级由 `channel_priority` 决定。`strict` 表示只在第一个有该包的 channel 里找，`flexible` 表示所有 channel 一起比版本。混用多个 channel 时，`strict` 能避免一个依赖链被拆到两个来源，装出一套无法互相理解的库。

## 边界

### 不做的事

不做源码构建。conda 装的是预编译产物，没有「从源码编译安装」这条路径，需要的话得自己打 recipe 用 `conda-build`。

不做 pip 那样的通用索引协议。channel 是 conda 自己的格式，PyPI 上的包不能直接 `conda install`。

不保证与 PyPI 的依赖关系一致。一个包在 conda 与 PyPI 上的依赖声明可能不同，metadata 由 recipe 的作者维护。

### 什么时候值得用

需要非 Python 的运行时依赖：CUDA、编译器、系统库、数据库客户端。

需要固定到二进制的可复现环境，且跨平台。

需要同时管 Python 与 R、或 Python 与非 Python 工具链。

### 什么时候不必用

纯 Python 项目、依赖都有 wheel、只面向一个平台。这时候额外的求解开销与体积换不来什么。

## 文档地图

九篇分开写。想知道两个名字的关系，先看 [[conda 发行版谱系]]，它把 conda、Miniconda、Anaconda、Miniforge、mamba 摆在一张图上。

第一次装，从 [[conda 安装与初始化]] 开始，重点在 `conda init` 与 PATH。概念不清楚时看 [[conda 核心概念]] 的四个对象：包、channel、环境、前缀。

日常操作集中在 [[conda 环境管理]]，那里有 `environment.yml` 的完整用法与导出时的取舍。装不上、版本被降，读 [[conda 包与求解]]，它解释了 SAT 求解、pin 与 channel 优先级如何一起决定结果。

镜像、代理、离线这些配置在 [[conda 配置与镜像]]。想弄清 repodata 的结构、包缓存与硬链接、前缀重写这些底层细节，看 [[conda 原理与数据结构]]。

命令记不住时翻 [[conda 命令速查]]，按场景分了安装、环境、查看、清理几组。Windows 上的路径与文件占用、容器里怎么装、以及各类报错的处理，放在 [[conda 实战与排错]]。
