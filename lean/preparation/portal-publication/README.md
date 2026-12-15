# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Hall’s positive logarithmic saving for the average least start of two consecutive factors (E394)

## Original statement

    For positive integers $k,n$, let $t_k(n)$ be the least positive integer $m$ for which
    $$
    n\mid\prod_{j=0}^{k-1}(m+j).
    $$
    
    For a real cutoff $x\ge 1$, write $S_k(x)=\sum_{1\le n\le x}t_k(n)$, with integer $n$.
    
    Does there exist a fixed real $\alpha>0$ such that
    $$
    \frac{S_2(x)}{x}=O\!\left(\frac{x}{(\log x)^\alpha}\right)
    \quad\text{as }x\to+\infty?
    $$

## Source or original work

    Paul Erdős and Richard R. Hall, On some unconventional problems on the divisors of integers, Journal of the Australian Mathematical Society, Series A 25 (1978), 479–485. Section 2, printed p. 481, the first conjecture after Theorem 3.

## Definitions and assumptions

    The logarithm is natural. The implied constant and threshold may depend on $\alpha$. The Lean target uses the equivalent bound on $S_2(x)$ obtained by multiplying by $x$.

## Source attribution

Authors: Paul Erdős, Richard R. Hall

Location: 第 2 节，印本第 481 页，定理 3 后第一项猜想。

Erdős 和 Hall 提出原问，并在定理 3 给出迭代对数上界。Colin Snyder 给出完整肯定解答，明确指数为二千零四十八分之一。Will Blair 托管和核查固定 Lean 文件。

Previous manuscript commit: `5e16757f84ebc3351eb9e362776b2296fe672ce3`

## 中文题名

埃尔德什–霍尔关于两个连续因子的最小起点均值的正对数幂节省猜想（E394）

## 中文题面

对正整数 $k,n$，令 $t_k(n)$ 为满足下列整除条件的最小正整数 $m$。
$$
n\mid\prod_{j=0}^{k-1}(m+j).
$$

对实数截点 $x\ge 1$，记 $S_k(x)=\sum_{1\le n\le x}t_k(n)$，其中 $n$ 取整数。

是否存在固定实数 $\alpha>0$，使得
$$
\frac{S_2(x)}{x}=O\!\left(\frac{x}{(\log x)^\alpha}\right)
\quad(x\to+\infty)?
$$

## 中文假设

$\log$ 表示自然对数。大 O 的常数和阈值可以依赖于 $\alpha$。Lean 目标写成乘以 $x$ 后的等价总和上界。

## 中文来源说明

保罗·埃尔德什、理查德·R. 霍尔，《关于整数约数的若干非常规问题》，《澳大利亚数学会会刊》A 辑第 25 卷（1978 年），第 479–485 页。 第 2 节，印本第 481 页，定理 3 后第一项猜想。
