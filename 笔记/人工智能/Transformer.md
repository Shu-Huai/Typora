# Transformer

## 模型架构

Transformer 由两个主要部分组成：Encoder 和 Decoder。在 ViT 和 BERT 等模型中，常用的是 Encoder 或其变种。

![transformer](http://public.file.lvshuhuai.cn/images\transformer-1749452689127-14.svg)

![img](http://public.file.lvshuhuai.cn/images\v2-4544255f3f24b7af1e520684ae38403f_1440w.jpg)

## 编码器

一个标准的 Transformer Encoder Layer 包括：

1. **多头自注意力（Multi-head Self-Attention）**
2. **前馈网络（Feed Forward Neural Network, FFN）**
3. **残差连接（Residual Connection）+ Layer Normalization**

### 多头自注意力

在 Transformer Encoder 中，输入的每一个 token 都和其他所有 token 做 attention。

形状总结：

- 输入：$X \in \mathbb{R}^{N \times d_{\text{model}}}$（$N$ 是 token 数，$d_\text{model}$ 是嵌入维度）
- $Q$/$K$/$V$：每个通过线性映射变成 $d_k$ 维，每个 head 独立计算
- 输出：多个 head 拼接后再过线性层回到 $d_\text{model}$ 维

### 子层封装

每一层都采用：

```python
Output = LayerNorm(X + SubLayer(X))
```

这是原版 Transformer 的后置归一化（Post-LN）。子层输出先与输入相加，再做 LayerNorm。阅读其他实现时，可以查看归一化位于子层输入还是残差加法之后。[Transformer 原论文第 3.1 节](https://arxiv.org/html/1706.03762#S3.SS1)

### 前馈网络（FFN）

前馈网络在各位置分别计算，同一层的所有位置复用同一套权重。

$$
\operatorname{FFN}(x)=\operatorname{ReLU}(xW_1+b_1)W_2+b_2.
$$

原版 Transformer 的基准配置把位置向量由 $512$ 维投影到 $2048$ 维，逐项应用 ReLU，再映射回 $512$ 维。注意力在不同位置之间聚合信息，前馈子层则在单个位置内变换通道。[Transformer 原论文第 3.3 节](https://arxiv.org/html/1706.03762#S3.SS3)

### 位置编码

因为 Transformer 完全基于 attention，没有循环或卷积，所以需要加入位置信息。

经典方式是 **正弦位置编码**：

对于位置 $pos$ 和维度 $i$：

- $PE(pos, 2i) = \sin(\frac{pos}{10000^{\frac{2i}{d_{model}}}})$
- $PE(pos, 2i+1) = \cos(\frac{pos}{10000^{\frac{2i}{d_{model}}}})$

### 编码流程

1. Token Embedding + Positional Encoding
2. 多层 Encoder Layer，每层包括：
    - Multi-head self-attention
    - Add & Norm
    - Feed Forward
    - Add & Norm

原版翻译模型把整段编码器输出交给解码器的交叉注意力。BERT 等编码器模型可以另加分类头，并用 `[CLS]` 位置的表示做句级分类。

## 解码器

Decoder 主要用于生成式任务（如翻译、语言建模、图像生成等）。它的结构相较于 Encoder 多了一个关键部分：**Encoder-Decoder Attention（交叉注意力）**。

原版 Transformer 的每个解码层包含三个子层：

1. **Masked Multi-Head Self-Attention（掩码自注意力）**
2. **Encoder-Decoder Cross-Attention（交叉注意力）**
3. **前馈网络（Feed Forward）**

每个子层后都有：

- 残差连接 + LayerNorm

### 因果自注意力

在原版 Transformer 中，解码器的自注意力使用因果掩码，屏蔽目标序列中当前词元右侧的位置。

掩码是一个上三角矩阵，确保每个位置只能 attend 到它自己及其前面的位置。

用于 **自回归生成**，即生成第 $t$ 个 token 时不能访问第 $t+1$ 及之后的 token。

### 交叉注意力

这是 Decoder 特有的结构。

它的作用是：**让 Decoder 的每个位置都可以 attend 到 Encoder 的输出序列**，从而实现“看输入，生成输出”的功能。

形式：

- Query 由解码器中送入该交叉注意力子层的隐藏状态投影得到。按图中的层内顺序，这个输入来自下方的因果自注意力及其残差归一化。
- Key 和 Value 由编码器输出分别投影得到。若目标侧有 $t$ 个位置、源侧有 $s$ 个位置，每个头的打分矩阵为 $t\times s$。

即：

```python
Q = decoder_hidden_state @ W_Q
K = encoder_output @ W_K
V = encoder_output @ W_V
```

这个 cross-attention 保留了输入信息，指导 decoder 正确生成。

### 解码前馈子层

和 Encoder 中一致，逐 token 的两层 MLP。

### 解码流程

每个 decoder layer：

```
x -> masked self-attention
  -> add & norm
  -> encoder-decoder attention
  -> add & norm
  -> feed forward
  -> add & norm
```

### 自回归生成

设目标序列是 `I like apples <EOS>`。训练时，目标端输入为 `<BOS> I like apples`，各位置的监督标签依次为 `I like apples <EOS>`。第二个位置只能看见目标端前缀 `<BOS> I`，它要预测的是 `like`。训练时已知完整的正确前缀，因此可以并行计算各位置。

推理从 `<BOS>` 起步，每一步先把末层输出映射为词表上的 logits，再选出下一个词元，加入下一步的输入前缀。目标序列右移和因果掩码共同保证了词元的预测顺序。[Transformer 原论文第 3.1 节](https://arxiv.org/html/1706.03762#S3.SS1)

## 架构扩展

标准全局自注意力为每个头计算 $n\times n$ 个位置配对分数。长度从 $512$ 增至 $1024$ 时，配对数从 $262\,144$ 增至 $1\,048\,576$。这里的二次项指全局注意力的位置配对开销。给定网络宽度后，逐位置前馈层的计算量随序列长度线性增加。

- **计算复杂度：$O(n^2)$**，难以处理长序列
    - **改进方向：**
        - Sparse Attention（如 BigBird）
        - Linear Attention（如 Performer）
        - Memory-based（如 Transformer-XL）
        - Chunking（如 Longformer）
- **多头注意力冗余**：并非所有 head 都有独立功能 → 有些工作试图压缩 head 数量
