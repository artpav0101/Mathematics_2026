# Exercise 2. Different Growth Rates

## Question

Compute

```math
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
```

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

**First limit.** Divide by $`n^2`$ (the highest power in the denominator):

```math
\frac{3n+1}{n^2+4}=\frac{\dfrac3n+\dfrac1{n^2}}{1+\dfrac4{n^2}}\ \longrightarrow\ \frac{0+0}{1+0}=0.
```

**Second limit.** Again divide by $`n^2`$:

```math
\frac{2n^3-n}{5n^2+1}=\frac{2n-\dfrac1n}{5+\dfrac1{n^2}}.
```

The denominator tends to $`5`$, while the numerator $`2n-\frac1n\to+\infty`$. Hence the quotient tends to $`+\infty`$: the sequence **diverges to infinity** (it has no finite limit).

**Comparison and general observation.** For polynomials of degrees $`p`$ (numerator) and $`q`$ (denominator), with leading coefficients $`a`$ and $`b`$:

| Case | Limit of $`\dfrac{P(n)}{Q(n)}`$ |
|---|---|
| $`p<q`$ (denominator grows faster) | $`0`$ |
| $`p=q`$ (same growth) | $`\dfrac ab`$ (Exercise 1: $`\frac42=2`$) |
| $`p>q`$ (numerator grows faster) | $`+\infty`$ or $`-\infty`$, the sign of $`\dfrac ab`$ |

In the first limit $`p=1<q=2`$, in the second $`p=3>q=2`$.

**Answer:** $`0`$ and $`+\infty`$.
