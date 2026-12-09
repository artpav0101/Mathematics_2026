# Exercise 4. Powers and Oscillation

## Question

Analyze

```math
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
```

For each sequence, describe the type of behavior and justify your answer.

## Solution

**1. $`\left(\tfrac23\right)^n`$: converges to $`0`$.** For $`|q|<1`$ we have $`q^n\to0`$. Justification: write $`\frac32=1+\delta`$ with $`\delta=\frac12`$. By Bernoulli's inequality $`\left(\tfrac32\right)^n\ge1+\tfrac n2`$, hence

```math
0<\left(\tfrac23\right)^n\le\frac1{1+n/2}\to0,
```

and the squeeze theorem gives the limit $`0`$. The terms decrease monotonically.

**2. $`\left(\tfrac32\right)^n`$: diverges to $`+\infty`$.** By the same inequality $`\left(\tfrac32\right)^n\ge1+\tfrac n2\to\infty`$. For $`|q|>1`$ (here $`q>1`$) the powers grow without bound; the sequence is increasing and unbounded.

**3. $`(-1)^n`$: diverges (oscillates).** The terms alternate $`-1,1,-1,1,\dots`$. The subsequence of even terms is constantly $`1`$ (limit $`1`$) and that of odd terms is constantly $`-1`$ (limit $`-1`$). If the sequence had a limit $`g`$, every subsequence would converge to the same $`g`$; since $`1\ne-1`$, there is no limit. The sequence is bounded but does not converge.

**4. $`\dfrac{(-1)^n}{n}`$: converges to $`0`$, despite oscillating.** The signs alternate, but

```math
\left|\frac{(-1)^n}{n}\right|=\frac1n\to0,
```

so $`-\frac1n\le\frac{(-1)^n}n\le\frac1n`$ and the squeeze theorem gives the limit $`0`$. The terms are on both sides of $`0`$, but ever closer to it.

**Summary.**

| Sequence | Behavior |
|---|---|
| $`(2/3)^n`$ | converges to $`0`$ |
| $`(3/2)^n`$ | diverges to $`+\infty`$ |
| $`(-1)^n`$ | diverges, oscillating between $`\pm1`$ |
| $`(-1)^n/n`$ | converges to $`0`$ (oscillation with shrinking amplitude) |

So oscillation alone does not rule out convergence; what matters is whether the amplitude of the oscillation shrinks to zero.
