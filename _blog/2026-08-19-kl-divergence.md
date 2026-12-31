---
title: KL Divergence
description: KL 散度的定义、性质，以及从信息论角度对信息量、熵、交叉熵和相对熵的理解。
kicker: Life · 学习笔记
date: 2026-08-19
math: true
---

## 简介

KL散度（Kullback–Leibler Divergence），也叫**相对熵（Relative Entropy）**，是机器学习、信息论中衡量**两个概率分布差异程度**的重要指标。

## 定义

已知：

- $p(x)$ 是**真实**分布
- $q(x)$ 是**近似**分布

假设 $P(x)$ 和 $Q(x)$都是**离散**概率分布，那么KL散度定义为：
$$
D_\texttt{KL}(p||q) = \sum_{x} p(x) \log{\frac{p(x)}{q(x)}}
$$
假设 $P(x)$ 和 $Q(x)$都是**连续**概率分布，那么KL散度定义为：
$$
D_\texttt{KL}(p||q) = \int_{x} p(x) \log{\frac{p(x)}{q(x)}} dx
$$

## 性质

### 非负性

$$
D_\texttt{KL}(p||q) \geq 0
$$

当且仅当两个分布相同，即
$$
p(x) = q(x)
$$
时，才有
$$
D_\texttt{KL}(p||q) = 0
$$
成立。

> [!NOTE]
>
> 两个分布相差越大，KL散度越大；
>
> 两个分布越接近，KL散度越小；
>
> 当两个分布完全相同时，KL散度最小，最小为0

### 不对称性

$$
D_\texttt{KL}(p||q) \neq D_\texttt{KL}(q||p)
$$

由于KL散度具有不对称性，所以它并不是一个真正的度量或距离



## 从信息论角度理解KL散度

> KL散度（Kullback–Leibler Divergence）也叫**相对熵（Relative Entropy）**，是由信息论提出的。
>
> 下面就从信息论角度理解KL散度。

### 信息量

在信息论中，用“信息量”来度量一个事件的发生所带来的信息多少。

> 考虑实际情况中，一件必定会发生的事情（比如太阳从东边升起）发生了，我们不会为之惊讶，因为这是意料之内的事情，所以从这个角度看，我们接收到的信息较少。
>
> 而一件平时觉得不可能发生的事情（比如日食现象）发生了，这是意料之外的事情，我们接收到的信息更多。

归纳起来就是，一个事件的“信息量”（或“意外程度”）与它发生的概率成反比：

- 概率大的事件发生，并不意外，带来的信息少
- 概率小的事件发生，非常意外，带来的信息多

在数学上，使用了一个单调函数来表示信息量与事件发生概率的这种关系：

![信息量与事件概率的关系](/blog/2026-08-19-kl-divergence.assets/image-20260730150026967.png)
$$
I(x) = -\log_2 (p(x))
$$
其中：

- 一个事件$x$发生的概率为$p(x)$
- 所含的信息量为$I(x)$

> [!CAUTION]
>
> 补充：
>
> 上式是以2为底的对数。实际上，这个底可以换成其他任何数字，常用的是2和e。
>
> - 底是2时，单位是bit
> - 底是e时，单位是nat

> [!WARNING]
>
> 为了方便起见，后面就统一不写对数的底，只写$\log$

> [!NOTE]
>
> 信息量$I(x)$又被称为“自信息量”
>
> 此外还有：
>
> - **联合信息量**：$I(x,y) = -\log (p(x,y))$
> - **条件信息量**：$I(y|x) = -\log (p(y|x))$

### 熵(entropy)

信息量是指在$x$的概率分布下，某个概率值$p(x)$对应的信息量

熵（entropy）是指**整个概率分布**对应信息量的**期望**
$$
\begin{aligned}
H(x) =& E_{x \sim p}[I(x)] \\
=& E_{x \sim p}[- \log (p(x))] \\
\end{aligned}
$$
对于离散概率分布，
$$
H(x) = -\sum_x p(x)\log(p(x))
$$
对于连续概率分布，
$$
H(x) = -\int_x p(x)\log(p(x)) dx
$$
 特别地，考虑到概率$p(x)$可能为0的情况，规定$0 \log 0 = 0$

> [!NOTE]
>
> 熵可以理解为某个概率分布的自信息量的期望
>
> 熵越大，随机变量的不确定性就越大（因为熵越大，说明整个概率分布的自信息量越大，说明会发生越多低概率事件，所以就代表着不确定性越大）

### 交叉熵(Cross entropy)

> 使用真实分布$p(x)$进行编码的平均编码长度是熵；
>
> 如果使用了与$p(x)$不同的一个错误分布$q(x)$来表示$p(x)$，这种情况下的平均编码长度就是交叉熵(Cross entropy)

对于离散概率分布
$$
H(p,q) = -\sum_x p(x) \log(q(x))
$$
对于连续概率分布
$$
H(p,q) = -\int_x p(x) \log(q(x))dx
$$

### 相对熵

> 相对熵（又称KL散度），表示错误编码比真实编码的平均额外代价

真实编码长度为$-\log(p(x))$, 错误编码长度为$-\log(q(x))$

错误编码相比于真实编码的额外代价是：
$$
[-\log(q(x))] - [-\log(p(x))] = -\log(q(x))+\log(p(x)) = \log{\frac{p(x)}{q(x)}}
$$
那么平均额外代价为
$$
E_{x \sim p} \left[\log{\frac{p(x)}{q(x)}} \right] = \sum_x p(x)\log{\frac{p(x)}{q(x)}}
$$
或
$$
E_{x \sim p} \left[\log{\frac{p(x)}{q(x)}} \right] = \int_x p(x)\log{\frac{p(x)}{q(x)}} dx
$$
这就是相对熵，也就是KL散度。

显然，相对熵也可以用交叉熵减去熵得到
$$
D_\texttt{KL}(p||q) = H(p,q)-H(p)
$$

## 视频附件示例

<figure class="article-media">
  <video controls preload="metadata" playsinline>
    <source src="/blog/2026-08-19-kl-divergence.assets/begin_video.mp4" type="video/mp4">
    你的浏览器不支持 HTML5 视频播放。
  </video>
  <figcaption>begin_video.mp4</figcaption>
</figure>


## 参考资料

- KL散度(Kullback-Leibler Divergence)介绍及详细公式推导: https://hsinjhao.github.io/2019/05/22/KL-DivergenceIntroduction/

- 各种熵总结： https://blog.csdn.net/xierhacker/article/details/53463567

- 深入理解 KL 散度（Kullback-Leibler Divergence）: https://zhuanlan.zhihu.com/p/1950257135775642370

- KL散度(相对熵)、交叉熵的解析: https://blog.csdn.net/witnessai1/article/details/79574812

- Chatgpt
