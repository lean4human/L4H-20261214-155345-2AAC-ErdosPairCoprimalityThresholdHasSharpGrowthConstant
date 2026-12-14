# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s conjecture on a common growth constant for the pair coprimality threshold

## Original statement

    Is there a real constant $c>0$ such that for every real $\varepsilon>0$, $H(n)>\exp\!\left(n^{(c-\varepsilon)/\log\log n}\right)$ for infinitely many positive integers $n$, and $H(n)<\exp\!\left(n^{(c+\varepsilon)/\log\log n}\right)$ for all sufficiently large positive integers $n$?

## Source or original work

    Paul Erdős, Remarks on some problems in number theory (1974), section II, p. 200, equations 4 and 5.

## Definitions and assumptions

    For a positive integer $n$, let $H(n)$ be the least integer $\ell$ for which there is an integer $k$ with $2\le k<\ell$ and $\gcd(k^n-1,\ell^n-1)=1$. The logarithms are natural. In the bounds, take $n\ge 3$.

## Source attribution

Authors: Paul Erdős

Location: Section II, printed p. 200, equations 4 and 5 and the paragraph introducing them.

Erdős proved the earlier lower bound in equation 3. Wouter van Doorn described how shifted-prime estimates yield the conjectured lower scale, and Fan and Pollack supply a positive lower constant. Liam Price posted a Lean attachment for an upper bound at the logarithm-of-two constant.

Previous manuscript commit: `e5aaecba27574db68dc8535704704a87875867fd`

## 中文题名

埃尔德什关于成对互素阈值增长上下界共用常数的猜想

## 中文题面

是否存在实常数 $c>0$，使得对每个实数 $\varepsilon>0$，有无穷多个正整数 $n$ 满足 $H(n)>\exp\!\left(n^{(c-\varepsilon)/\log\log n}\right)$，且所有充分大的正整数 $n$ 满足 $H(n)<\exp\!\left(n^{(c+\varepsilon)/\log\log n}\right)$？

## 中文假设

对正整数 $n$，令 $H(n)$ 为使某个整数 $k$ 满足 $2\le k<\ell$ 且 $\gcd(k^n-1,\ell^n-1)=1$ 的最小整数 $\ell$。对数取自然对数。两个界都只考虑 $n\ge 3$。

## 中文来源说明

Paul Erdős，《关于数论若干问题的札记》（1974），第 II 节，印本第 200 页，式（4）与式（5）。

## Mathematical value

The target asks for the existence of the one constant governing both bounds and keeps the two quantifiers on the exponents explicit.

## 中文价值说明

该目标要求存在一个同时控制两个界的常数，并明确保留指数的无穷多与最终成立两个量词。
