# TeX Live

TeX Live 是 TeX 生态的软件发行版，将排版引擎、[[LaTeX]] 宏格式、宏包、字体和辅助工具整理成可安装的环境。它提供的是运行排版流程所需的软件集合，而不是一门新的文档语言。

## 基本定位

### 发行版的含义

只写出 `.tex` 文件，还需要程序解释命令、查找宏包和字体，并生成输出。TeX Live 将这些组件一起分发，减少用户逐个寻找依赖的工作。

[TeX Live 官方说明](https://tug.org/texlive/)提供发行版入口；[CTAN 的发行版条目](https://ctan.org/pkg/texlive/)说明了其跨平台定位。它可用于 Windows 和类 Unix 系统，macOS 用户也可通过基于 TeX Live 的 MacTeX 获得相应环境。

### 主要组成

| 组件 | 示例 | 职责 |
| --- | --- | --- |
| 排版引擎 | pdfTeX、XeTeX、LuaTeX | 执行底层排版 |
| 宏格式与宏包 | LaTeX、amsmath、graphicx | 提供文档结构和扩展命令 |
| 字体及字体支持文件 | 数学和文本字体资源 | 支持字形选择与排版 |
| 文献程序 | BibTeX、Biber | 处理相应工作流中的文献数据 |
| 构建与管理工具 | latexmk、tlmgr | 协调编译，管理安装与更新 |

安装了发行版，不代表已经选择了编辑器。编辑器可以调用 TeX Live 提供的程序，命令行也可以直接调用。

## 运行机制

### 从源码到输出

```text
用户编写 main.tex
        ↓
调用 pdflatex、xelatex 或 lualatex
        ↓
读取文档类、宏包、字体和图片
        ↓
运行必要的文献程序，重复排版
        ↓
生成 PDF 和辅助文件
```

这些命令将具体引擎与 [[LaTeX]] 格式结合。发行版负责提供程序和资源，具体页面结构仍由源码、文档类和宏包决定。

### 安装与更新

#### 安装方案

安装方案决定初始包含哪些集合和软件包。完整安装占用更多空间，但遇到缺包的机会较少；较小的安装需要按项目补充依赖。

[官方安装器文档](https://tug.org/texlive/doc/install-tl.html)介绍了方案、集合与软件包的组织。安装时还需要关注目标目录、镜像源以及命令搜索路径。

#### 包管理

`tlmgr` 是 TeX Live 的管理程序。以下是操作示例，不表示已在当前电脑执行：

```powershell
tlmgr --version
tlmgr info amsmath
tlmgr install latexmk
```

[TeX Live Manager 文档](https://tug.org/texlive/tlmgr.html)说明了查询、安装和更新等功能。若 TeX Live 由操作系统包管理器提供，维护方式可能不同，应遵循该安装渠道，避免混用管理方式。

### 环境检查

判断环境是否可用，应检查实际调用的程序，而不是只看磁盘上是否存在安装目录。

```powershell
Get-Command pdflatex
pdflatex --version
latexmk --version
kpsewhich article.cls
```

`Get-Command` 可查看 PowerShell 找到的程序；`kpsewhich` 用于查找 TeX 资源。若电脑同时安装多个年度版本或发行版，命令路径决定实际运行哪一套。

## 项目使用

### 编译示例

在包含 `main.tex` 的目录中，可以按模板要求选择命令：

```powershell
latexmk -pdf main.tex
```

该命令通常协调 pdfLaTeX 工作流。需要其他引擎时，可以使用相应构建选项，例如 `latexmk -xelatex main.tex`。引擎选择应以模板和依赖要求为依据。

没有文献和交叉引用的简单文档，也可以直接运行排版命令。复杂论文更适合使用能协调多轮编译的构建工具。

### 文件类型

| 文件 | 用途 |
| --- | --- |
| `.tex` | 文档源码 |
| `.cls`、`.sty` | 文档类和宏包 |
| `.bib` | 参考文献数据 |
| `.aux`、`.toc` 等 | 引用、目录等辅助信息 |
| `.log` | 编译日志 |
| `.pdf` | 排版结果 |

> PDF 是阅读结果，源码与依赖才是继续编译的基础。归档时只保留 PDF，不能恢复原来的编辑项目。

## 版本与兼容性

### 年度发行版

TeX Live 按年度发布，年度内还可能更新宏包。不同环境即使编译同一份源码，也可能因为宏包、字体和引擎版本产生差异。

年度升级与普通包更新不是完全相同的操作，旧版本也不能任意接入新年度仓库。准备迁移时，应阅读对应年度的官方说明，并保留项目原环境记录。

### 与在线编译的关系

[[Overleaf]] 使用 TeX Live 提供服务器编译环境。[Overleaf 的 TeX Live 说明](https://docs.overleaf.com/troubleshooting-and-support/tex-live)介绍了这一依赖，也解释了项目为何保留可选择的发行版版本。

本地与在线结果不同，可以依次核对发行版年度、引擎、宏包、字体、主文件和资源路径。只保证两边都“安装了 LaTeX”，不足以保证结果一致。

### 与公式渲染的边界

[[MathJax]] 和 [[KaTeX]] 可以在网页端解析部分 TeX 风格公式，通常不依赖本地 TeX Live。为网页增加公式显示功能，不等于需要给每位读者安装完整发行版。

反过来，安装公式渲染库，也不会获得编译整篇 [[LaTeX]] 论文的工具链。
