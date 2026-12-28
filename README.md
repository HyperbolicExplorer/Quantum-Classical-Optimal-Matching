# 双曲曲面上的量子–经典最优匹配猜想

**讨论稿 v1.0 · 2026-12-28** ｜ [中英双语题面 PDF / Chinese and English statement](matching.pdf)

在一张双曲曲面上，一颗自由运动的粒子留下一条长轨迹。另一方面，每一个高频驻波都给出一种空间质量分布。看完轨迹后，可以从一段连续编号的驻波中挑一个来匹配它，但从所有随机初始条件来看，每个编号都必须有相同的入选概率。这样的匹配能有多精确？

**征求反馈**　欢迎提供相近文献、反例或上下界。尤其想知道，等概率约束下的最优代价是否真的比 $n^{-1/2}$ 多出一个对数因子的改善。题面给出了一个待检验的精确常数，本稿没有给出其推导，也未核实这一问题的首创性。

## 问题的定义

设 $X$ 为亏格 $g\ge 3$、高斯曲率恒为 $-1$ 的闭、连通、定向曲面，面积元为 $dA$，总面积为 $A$。在 $L^2(X,dA)$ 中任选一组实正交归一的拉普拉斯特征基，特征值按重数排列。定义

```math
-\Delta_X\phi_j=\lambda_j\phi_j,\qquad
0=\lambda_0<\lambda_1\le\lambda_2\le\cdots,\qquad
\mu_j=|\phi_j|^2 dA.
```

按单位切丛 $SX$ 上的归一化刘维尔测度 $L$ 抽取初始向量 $v$，记 $\gamma_v$ 为对应的单位速测地线。对正整数 $n$，令

```math
T_n=\sqrt{\pi A n},\qquad
\nu_{n,v}=\frac{1}{T_n}\int_0^{T_n}\delta_{\gamma_v(t)} dt.
```

记 $d_X$ 为曲面上的测地距离， $\Pi(\mu,\nu)$ 为边缘分布分别是 $\mu$ 和 $\nu$ 的所有联合概率测度。定义

```math
W_2^2(\mu,\nu)=\inf_{\eta\in\Pi(\mu,\nu)}
\int_{X\times X}d_X(x,y)^2 d\eta(x,y).
```

对正整数 $m$，令 $I_{n,m}=\lbrace n,\ldots,n+m-1\rbrace$。考虑所有满足下列条件的可测映射

```math
J:SX\to I_{n,m},\qquad
L(J^{-1}(\lbrace j\rbrace))=\frac1m\quad (j\in I_{n,m}).
```

相应的最优匹配代价为

```math
\mathcal D_X(n,m)=\inf_J
\mathbb E_{v\sim L}\left[W_2^2\left(\mu_{J(v)},\nu_{n,v}\right)\right].
```

## 猜想

对每个整数 $g\ge 3$，在亏格为 $g$ 的双曲曲面模空间中，对 Weil–Petersson 体积测度几乎处处的曲面 $X$，对上述任意特征基及任意实数 $0<\alpha<1$，令 $m_n=\lfloor n^\alpha\rfloor$，则

```math
\lim_{n\to\infty}
\frac{\sqrt{n\log m_n}}{A} \mathcal D_X(n,m_n)
=\frac{2\sqrt{2} \pi}{\Gamma(1/3)^{9/2}}.
```

其中 $\log$ 为自然对数， $\Gamma$ 为欧拉伽马函数。这个极限能否被证明或否证？

## 可先检验的一个推论

以下推导解释了猜想对特征函数的要求。它没有证明猜想。

固定曲面和一组特征基。取满足 $\int_X f dA=0$ 的实光滑函数 $f$，记 $a_j=\int_X f d\mu_j$， $b_n(v)=\int_X f d\nu_{n,v}$。由耦合定义与柯西不等式，

```math
|a_{J(v)}-b_n(v)|\le \mathrm{Lip}(f) W_2(\mu_{J(v)},\nu_{n,v}).
```

由测地流的指数混合性（见文献 1），自相关函数 $C_f(t)=\mathbb E_v[f(\gamma_v(0))f(\gamma_v(t))]$ 绝对可积。利用刘维尔测度的不变性，

```math
\mathbb E_v |b_n(v)|^2=\frac{2}{T_n^2}\int_0^{T_n}(T_n-t)C_f(t) dt=O_{X,f}(T_n^{-1}).
```

每个编号恰以 $1/m$ 的概率被选中。因此，对前面的差值不等式取平方并估计 $\mathbb E_v|a_{J(v)}|^2$，再对 $J$ 取下确界，可得

```math
\frac1m\sum_{j=n}^{n+m-1}|a_j|^2
\le 2\mathrm{Lip}(f)^2\mathcal D_X(n,m)+O_{X,f}(T_n^{-1}).
```

若对每个固定 $0<\alpha<1$ 都有较弱的上界 $\mathcal D_X(n,\lfloor n^\alpha\rfloor)=O_{X,\alpha}(n^{-1/2})$，则仅保留和式中的第一项就得到 $|a_n|=O_{X,f,\alpha}(n^{-1/4+\alpha/2})$。这里及下文的隐常数还可依赖所选特征基。选取足够小的固定 $\alpha$，对每个 $\varepsilon>0$ 都有

```math
|a_n|=O_{X,f,\varepsilon}(n^{-1/4+\varepsilon}).
```

这个条件性结论只涉及曲面上的空间分布。它没有涉及依赖运动方向的相空间观测量，也没有解释猜想中的精确常数。

## English summary

**A quantum–classical matching conjecture on hyperbolic surfaces.** A geodesic starts from a random unit tangent vector distributed according to normalized Liouville measure. After observing its trajectory, we select an eigenfunction from a window of consecutive indices. Each index must have equal probability. How small can the mean squared Wasserstein distance between the occupation measure and the selected eigenfunction's mass measure be?

The proposed limit appears on page 2 of the [bilingual statement](matching.pdf). No proof or derivation of the constant is supplied. References, counterexamples and estimates for the proposed rate are welcome.

## 背景文献

1. Carlangelo Liverani, [On Contact Anosov Flows](https://arxiv.org/abs/math/0303237). 关于负曲率测地流的指数混合。
2. Stéphane Nonnenmacher, [Quantum ergodicity and semiclassical measures: mathematical results](https://arxiv.org/abs/2606.12098). 关于量子遍历性、半经典测度与相关猜想的综述。

上述文献用于说明背景和推论中所用的已知结果。本文使用 ChatGPT 辅助整理题面、撰写条件性推论和翻译。
