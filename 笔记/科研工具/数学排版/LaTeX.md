# LaTeX

LaTeX 是建立在 TeX 排版系统之上的文档准备系统，提供章节、公式、图表、交叉引用和参考文献等高级结构。作者编写文本和命令，再由排版程序处理为 PDF 等输出。[LaTeX 项目介绍](https://www.latex-project.org/about/)说明了它面向科技文档的定位。

## 基本定位

### TeX 和 LaTeX

TeX 是 Donald Knuth 设计的排版系统，负责文字和数学内容的底层排版。LaTeX 在其上提供宏和文档结构，使作者可以使用 `\section`、`\caption` 等命令表达章节和图题。

日常说“用 LaTeX 写论文”，通常包含编写 LaTeX 源码、选择模板和宏包、调用引擎编译等工作。LaTeX 本身不是某个固定的编辑器。

### 在排版流程中的位置

| 对象 | 所属层次 | 作用 |
| --- | --- | --- |
| LaTeX | 文档准备系统、宏格式 | 规定文档结构和命令 |
| TeX 引擎 | 执行排版的程序 | 解释命令，计算排版并生成输出 |
| [[TeX Live]] | 软件发行版 | 提供引擎、宏包、字体和辅助工具 |
| [[Overleaf]] | 在线编辑与协作平台 | 管理项目，调用服务器环境编译 |
| [[MathJax]]、[[KaTeX]] | 数学渲染库 | 在网页中显示受支持的公式语法 |

这几类对象共同使用一些 TeX 风格语法，但用途不同。完整论文涉及页面、段落、图表、文献等结构，不能只靠公式渲染库完成。

## 文档结构

### 最小文档

将下面内容保存为 `main.tex`，可以使用支持 LaTeX 的编译命令生成文档：

```latex
\documentclass{article}
\usepackage{amsmath}

\title{A Short Report}
\author{Researcher}
\date{}

\begin{document}
\maketitle
\section{Method}
The prediction error is $e_i=y_i-\hat{y}_i$.
\begin{equation}
  L=\frac{1}{n}\sum_{i=1}^{n}e_i^2
  \label{eq:loss}
\end{equation}
Equation~\ref{eq:loss} defines the loss.
\end{document}
```

#### 导言区

`\begin{document}` 之前是导言区。`\documentclass{article}` 选择文档类，`\usepackage{amsmath}` 加载数学宏包。文档类决定整体结构，宏包扩展具体功能。

期刊模板经常提供 `.cls` 文件，辅助宏包通常使用 `.sty`。模板中的命令可能依赖这些文件，不能只复制正文就期望得到相同结果。

#### 正文区

`\begin{document}` 和 `\end{document}` 之间是正文。`\section` 表达章节，`\label` 定义标识，`\ref` 根据标识引用编号。

[LaTeX 入门教程](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes)详细解释了导言区、文档类和正文的关系，也提供图表和引用示例。

### 数学模式

行内公式写在句子中，例如误差 $e_i=y_i-\hat{y}_i$。独立公式可以编号，并通过标签在正文引用。

本文这类 Markdown 笔记统一用 `$` 和 `$$` 包裹公式：

$$
L=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

> Markdown 中的公式分隔约定，不等于完整 `.tex` 文档的最佳写法。正式 LaTeX 文档中，编号公式通常使用 `equation`，不编号公式常用 `\[...\]`。上面的源码示例使用 `equation` 保留编号与引用功能。

公式里的上下标、括号、运算符和文字各有语法。例如，多个字符的下标使用花括号，如 `x_{total}`；公式里的说明文字可以使用 `\text{...}`。

### 大型项目

论文可以拆分为多个文件，由主文件通过 `\input{...}` 等命令组织：

```text
paper/
├── main.tex
├── sections/
│   ├── method.tex
│   └── results.tex
├── figures/
└── references.bib
```

`.bib` 保存文献数据，具体文献处理流程由所选模板和工具链决定。BibTeX 与 Biber 不能不加区分地互换，应按模板要求调用。

## 编译机制

### 引擎与格式

| 常见命令 | 主要含义 | 选择依据 |
| --- | --- | --- |
| `pdflatex` | pdfTeX 引擎处理 LaTeX 格式 | 模板兼容性、传统工作流 |
| `xelatex` | XeTeX 引擎处理 LaTeX 格式 | Unicode、字体及模板要求 |
| `lualatex` | LuaTeX 系引擎处理 LaTeX 格式 | Unicode、字体、Lua 扩展及模板要求 |

“编译器”在日常交流中常指这些命令，但引擎与 LaTeX 宏格式是两个层次。具体程序由 [[TeX Live]] 等发行版提供；[[Overleaf]] 则允许在项目设置中选择相应编译方式。

中文排版还需要中文支持方案、合适的字体和文档类。只切换引擎，不一定能修复一个配置不完整的中文模板。

### 多轮编译

章节编号、交叉引用、目录和参考文献可能依赖辅助文件。第一次运行写出信息，后续运行读取它，因此一次编译未必让所有引用都稳定。

```text
源文件、模板、图片和文献数据
              ↓
排版引擎与必要的辅助程序
              ↓
辅助文件及再次排版
              ↓
最终 PDF
```

`latexmk` 可以协调多轮编译和部分辅助程序。它属于构建工具，不是另一种数学语言。

### 编译日志

`.log` 记录排版过程和诊断信息。常见问题包括未定义命令、缺失宏包、缺失字体、图片路径错误和未解析引用。

排查时先找最早的有效错误。一个括号或环境没有闭合，可能引出许多后续错误，逐条修改后面的报错反而容易偏离根因。

## 使用边界

### 内容与样式

LaTeX 擅长按统一结构生成长文档。作者使用语义命令表达章节、定理、图表，由模板处理外观。样式仍然需要设计，只是可以集中定义并重复使用。

它适合论文、报告和书籍。高度自由的页面构图、每页完全不同的视觉设计，通常需要投入更多定制工作。

### 公式语法的可迁移范围

`\frac`、`\sum` 等常见数学命令经常也能在 [[MathJax]] 和 [[KaTeX]] 中使用，但 `\documentclass`、任意宏包、文件读写和完整参考文献流程不会因此得到支持。

从论文复制公式到网页时，应检查目标渲染库的支持范围。从网页复制回论文时，也要恢复必要的宏定义、宏包和编号机制。公式看起来相同，不代表两边运行着同一套排版程序。
