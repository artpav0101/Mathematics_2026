# Exercise 6. From a Sequence to a Function: Limit at Infinity

## Question

Compute

```math
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
```

Compare the method with Exercise 1. Explain what changes when moving from $`n`$ to a real variable $`x`$, and what stays the same.

## Solution

**Mechanism:** divide the numerator and denominator by $`x^2`$:

```math
\frac{3x^2-x+1}{5x^2+4x-2}=\frac{3-\dfrac1x+\dfrac1{x^2}}{5+\dfrac4x-\dfrac2{x^2}}.
```

As $`x\to\infty`$ we have $`\frac1x\to0`$ and $`\frac1{x^2}\to0`$, so

```math
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}=\frac35.
```

**Comparison with Exercise 1.**

| | Same | Different |
|---|---|---|
| technique | divide by the highest power; use $`\frac1{x^k}\to0`$ | |
| result | ratio of leading coefficients ($`\frac35`$ here, $`\frac42`$ in Exercise 1) | |
| variable | | $`n`$ takes only the values $`1,2,3,\dots`$; $`x`$ runs through all real numbers |
| meaning of "$`\to\infty`$" | | for $`n`$: along the natural numbers; for $`x`$: along the whole real line (every unbounded way of growing) |

**Remark on the relation between the two.** If $`\lim_{x\to\infty}f(x)=g`$, then the sequence $`a_n=f(n)`$ also tends to $`g`$ (a sequence is a function restricted to the natural numbers). The converse is false: $`\sin(\pi n)=0`$ for all $`n`$, so the sequence has limit $`0`$, but $`\lim_{x\to\infty}\sin(\pi x)`$ does not exist.

**Answer:** $`\dfrac35`$.
