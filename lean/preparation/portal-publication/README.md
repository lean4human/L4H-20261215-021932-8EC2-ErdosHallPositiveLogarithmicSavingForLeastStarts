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
