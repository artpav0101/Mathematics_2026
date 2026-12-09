# Exercise 1. Dominant Terms in a Sequence

## Question

Compute

```math
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
```

Explain why the highest-degree terms determine the result.

## Solution

**Mechanism:** divide the numerator and the denominator by the highest power of $`n`$ occurring in the denominator, here $`n^2`$ (the sequence is defined for $`n\ge2`$, since the denominator equals $`0`$ at $`n=1`$).

```math
\frac{4n^2-3n+1}{2n^2+5n-7}
=\frac{4-\dfrac3n+\dfrac1{n^2}}{2+\dfrac5n-\dfrac7{n^2}}.
```

Since $`\dfrac1n\to0`$ and $`\dfrac1{n^2}\to0`$, the limit of the numerator is $`4`$ and that of the denominator is $`2\ne0`$, so by the quotient rule

```math
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=\frac42=2.
```

**Numerical check:** $`n=10`$: $`1.527`$; $`n=100`$: $`1.937`$; $`n=1000`$: $`1.9935`$, approaching $`2`$.

**Why the highest-degree terms decide.** For large $`n`$, the terms $`-3n`$ and $`1`$ are negligible next to $`4n^2`$, and $`5n-7`$ is negligible next to $`2n^2`$: after dividing by $`n^2`$ every lower-degree term gets a factor $`\frac1n`$ or $`\frac1{n^2}`$ and disappears. What remains is the ratio of the leading coefficients, $`\frac{4n^2}{2n^2}=2`$.

**Answer:** $`2`$.
