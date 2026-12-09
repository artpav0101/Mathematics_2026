# Exercise 11. An n-th Root

## Question

Compute

```math
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
```

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

**Mechanism 1: factor out the dominant term.** Since $`5^n`$ is much larger than $`2^n`$:

```math
\sqrt[n]{5^n+2^n}=\sqrt[n]{5^n\left(1+\left(\tfrac25\right)^n\right)}=5\cdot\sqrt[n]{1+\left(\tfrac25\right)^n}.
```

Because $`\left(\frac25\right)^n\to0`$, the expression under the root lies between $`1`$ and $`2`$ for every $`n`$, so

```math
1\le\sqrt[n]{1+\left(\tfrac25\right)^n}\le\sqrt[n]2\to1.
```

By the squeeze theorem the root tends to $`1`$ and the whole limit is $`5\cdot1=5`$.

**Mechanism 2: squeeze directly.**

```math
5=\sqrt[n]{5^n}\le\sqrt[n]{5^n+2^n}\le\sqrt[n]{2\cdot5^n}=5\sqrt[n]2\to5.
```

**Which term dominates.** The term $`5^n`$ (the larger base) decides the result; $`2^n`$ is negligible, since $`\frac{2^n}{5^n}\to0`$. The answer is the largest base.

**Why this looks different from the quotient of polynomials.** There we divided numerator and denominator by the highest power of $`n`$ to expose $`\frac1n\to0`$. Here we cannot divide, because we have a sum under a root; instead we **factor out** the dominant exponential term, and compare *ratios of exponentials* $`\left(\frac25\right)^n\to0`$ rather than powers $`\frac1{n^k}`$. The $`n`$-th root then needs the extra fact $`\sqrt[n]{c}\to1`$ for a constant $`c>0`$.

**Numerical check:** $`n=10`$: $`(5^{10}+2^{10})^{1/10}\approx5.00005`$.

**Answer:** $`5`$.
