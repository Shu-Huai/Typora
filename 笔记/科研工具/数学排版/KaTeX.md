# KaTeX

KaTeX 是用于网页数学排版的 JavaScript 库，提供同步公式渲染和服务端预渲染接口。它接收受支持的 TeX 风格表达式，生成 HTML、MathML 等标记。[KaTeX 官网](https://katex.org/)介绍了其设计目标和基本使用方式。

## 基本定位

### 渲染范围

KaTeX 处理分数、根号、矩阵、上下标等数学表达式。例如：

$$
\lVert\mathbf{x}\rVert_2=\sqrt{\sum_{i=1}^{n}x_i^2}
$$

它是一套公式解析与布局实现，兼容部分 TeX 和 [[LaTeX]] 数学命令，不运行完整的 LaTeX 文档编译过程。[支持函数列表](https://katex.org/docs/supported)可以用于逐项核对命令和环境。

### 系统中的位置

| 对象 | 与 KaTeX 的关系 |
| --- | --- |
| [[LaTeX]] | 提供其部分数学语法的来源；完整文档能力超出 KaTeX 范围 |
| [[TeX Live]] | 提供文档编译环境；KaTeX 通常不依赖它运行 |
| [[Overleaf]] | 编译完整项目的在线平台，输出 PDF |
| [[MathJax]] | 另一套数学渲染实现，可以按实际需求比较 |

网页需要显示公式时，可以集成 KaTeX；需要模板、分页和参考文献的整篇论文，应使用完整的文档工具链。

## 渲染机制

### 处理流程

```text
公式字符串
    ↓
解析命令与数学结构
    ↓
生成布局对应的标记
    ↓
浏览器结合 CSS 和字体显示
```

公式输入中通常不包含 `$` 分隔符，行内或行间模式通过 API 选项指定。只有扫描普通文本时，才需要另一个步骤识别哪些部分是数学内容。

### 输出形式

[渲染选项文档](https://katex.org/docs/options)介绍了输出方式：

| 选项 | 含义 |
| --- | --- |
| `html` | 生成视觉显示所用的 HTML |
| `mathml` | 生成 MathML |
| `htmlAndMathml` | 同时提供 HTML 与用于可访问性的 MathML，默认方式 |

生成 HTML 后仍需匹配的样式和字体，才能正确显示。服务端输出一段标记，不代表页面可以省去相关资源。

### 同步与预渲染

KaTeX 的核心渲染接口可以同步返回结果，也可以在 Node.js 等环境中提前生成标记。静态页面可以在构建时完成公式处理，再把结果发送给浏览器。

实际页面性能仍受公式规模、字体加载、页面结构和运行环境影响。不能将同步 API 理解为整个页面没有加载成本。

## 使用方法

### 直接渲染

#### 浏览器接口

假设已加载 KaTeX 的 JavaScript、CSS 和字体，并且页面存在 `#formula` 元素：

```javascript
const target = document.querySelector('#formula');

katex.render(String.raw`\frac{x^2+1}{x+1}`, target, {
  displayMode: true,
  throwOnError: true
});
```

`displayMode: true` 选择行间样式。公式字符串不需要再包 `$` 或 `$$`；这些分隔符不是核心 API 选择模式的方式。

#### 输出字符串

[API 文档](https://katex.org/docs/api)提供了 `render` 与 `renderToString` 两种入口。以下示例假设 Node.js 项目已经安装 KaTeX，并使用 ES 模块：

```javascript
import katex from 'katex';

const markup = katex.renderToString(
  String.raw`\sum_{i=1}^{n}i=\frac{n(n+1)}{2}`,
  { displayMode: true, throwOnError: true }
);

console.log(markup);
```

前者把结果放入指定 DOM 元素，后者返回标记字符串，适合构建或服务端处理。JavaScript 字符串中的反斜杠需要正确转义，示例使用 `String.raw` 保留公式命令。

### 自动扫描公式

自动扫描普通文本需要额外的 auto-render 扩展。它遍历指定容器的文本，识别分隔符后调用核心渲染能力。

```javascript
// 假设核心库、样式、字体和 auto-render 扩展均已加载。
renderMathInElement(document.querySelector('#article'), {
  delimiters: [
    { left: '$$', right: '$$', display: true },
    { left: '$', right: '$', display: false }
  ],
  throwOnError: false
});
```

[自动渲染文档](https://katex.org/docs/autorender)说明了扩展加载和分隔符配置。示例显式支持本笔记采用的 `$`、`$$`，并将较长分隔符放在前面，避免识别冲突。

自动扫描与直接 API 是两种入口：扫描时保留文本中的分隔符，直接传公式字符串时通常去掉它们。

### 选项与错误

#### 错误处理

`throwOnError: true` 会在不支持的命令或无效输入下抛出解析错误。设为 `false` 可以显示错误内容而不中断同样的调用，但**没有报错中断不等于公式正确渲染**。

应根据场景选择：文档构建可以尽早暴露错误，交互输入则可以显示诊断信息，让用户继续修改。

#### 自定义宏

`macros` 可以定义公式缩写。例如，将 `\RR` 映射到 `\mathbb{R}`。这不等于加载任意 LaTeX 宏包。

若使用共享宏对象保留定义，应明确作用范围。不同文档或不同用户不宜意外共享可修改的宏状态，以免一个输入改变另一个输入的解释。

## 兼容性

### 支持范围

遇到无法渲染的论文公式，应先检查命令表，再确认是否依赖自定义宏或宏包。可选择补充宏定义、改写成受支持的表达式，或采用其他渲染方案。

`\documentclass`、章节排版、完整文献流程等不是 KaTeX 的工作内容。[[LaTeX]] 文档能够编译，不保证其中所有命令都可直接放到网页中。

### 与 MathJax 的比较

[[MathJax]] 支持不同输入与输出组件，并具有自身的扩展和动态排版机制。KaTeX 提供同步核心接口和自动扫描扩展，两者的调用方式不能直接互换。

比较时应准备真实公式集，检查命令覆盖、宏定义、长公式、多行结构、可访问性、首次加载和动态更新。若同时启用两套自动扫描，应避免对同一容器重复处理。

### 常见排查

| 现象 | 检查方向 |
| --- | --- |
| 只有文本，没有排版 | 是否调用核心 API，或是否加载自动扫描扩展 |
| 分式和符号位置异常 | CSS、字体与脚本版本是否匹配 |
| 单美元公式未识别 | 是否显式加入对应分隔符 |
| 某个宏无法识别 | 命令支持范围与宏配置 |
| 调用成功但显示错误文本 | 是否关闭了抛错，实际输入仍然无效 |

KaTeX 不执行数值或符号计算。显示 $\int_0^1 x^2\,dx$，不代表它会求出积分结果；公式的数学含义仍由作者负责。
