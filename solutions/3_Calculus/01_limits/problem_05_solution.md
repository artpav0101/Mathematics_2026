# Exercise 5. The Classical Limit Leading to the Number $`e`$

## Question

Compute

```math
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
```

Calculate several values for increasing $`n`$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

**The limit.** This is the classical limit that defines (or, depending on the course, is proved to equal) Euler's number:

```math
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx2.718281828.
```

Note that this is an indeterminate form of type $`1^\infty`$: the base tends to $`1`$ but the exponent tends to $`\infty`$, so one cannot simply say "$`1^\infty=1`$". The standard proof shows that the sequence is increasing and bounded above (for example by $`3`$), hence convergent; its limit is denoted $`e`$.

**Values.**

| $`n`$ | $`\left(1+\frac1n\right)^n`$ | $`e-a_n`$ |
|---|---|---|
| $`1`$ | $`2.000000`$ | $`0.7183`$ |
| $`2`$ | $`2.250000`$ | $`0.4683`$ |
| $`5`$ | $`2.488320`$ | $`0.2300`$ |
| $`10`$ | $`2.593742`$ | $`0.1245`$ |
| $`100`$ | $`2.704814`$ | $`0.0135`$ |
| $`1000`$ | $`2.716924`$ | $`0.00136`$ |
| $`10^4`$ | $`2.718146`$ | $`0.000136`$ |
| $`10^6`$ | $`2.718280`$ | $`0.000001`$ |

The terms increase and the gap to $`e`$ shrinks roughly like $`\frac{e}{2n}`$ (a tenfold larger $`n`$ gives a tenfold smaller gap). This agrees with the claimed limit.

**Why a few values are not a proof.**

1. **Finitely many terms say nothing about all the later ones.** A limit is a statement about *every* term beyond some index. A sequence could look as if it converges to $`2.718`$ for the first million terms and still do something completely different afterwards.
2. **Numerics can even mislead.** If you evaluate the same formula in ordinary floating-point arithmetic, you get $`2.7185`$ for $`n=10^{12}`$, but $`3.035`$ for $`n=10^{15}`$ and exactly $`1.0`$ for $`n=10^{16}`$, because $`1+10^{-16}`$ is rounded to $`1`$. The computer's "values" are an artifact of rounding, not of the sequence.
3. **Numbers do not give the exact value.** Tables suggest "about $`2.718`$", not that the limit is exactly $`e`$, nor that it exists at all.

A proof needs an argument covering all $`n`$, for example monotonicity plus a bound (via the binomial theorem), or the definition of the limit with $`\varepsilon`$ and $`N`$.

**Answer:** $`e`$.
