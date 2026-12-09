# Exercise 13. Fundamental Trigonometric Limit

## Question

Using

```math
\lim_{x\to0}\frac{\sin x}{x}=1,
```

compute

```math
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
```

In each case, show how you reduce the expression to the fundamental limit.

## Solution

**Idea.** The fundamental limit requires the same argument inside the sine and in the denominator. If they differ by a constant factor, multiply and divide to match them, and use $`u\to0`$ whenever $`x\to0`$ for $`u=kx`$ ($`k\ne0`$).

**First limit.** The sine has argument $`5x`$, so we need $`5x`$ in the denominator:

```math
\frac{\sin5x}{x}=5\cdot\frac{\sin5x}{5x}.
```

With $`u=5x\to0`$, $`\dfrac{\sin u}{u}\to1`$, so

```math
\lim_{x\to0}\frac{\sin5x}{x}=5\cdot1=5.
```

**Second limit.** Match each sine with its own argument:

```math
\frac{\sin2x}{\sin3x}=\frac{\sin2x}{2x}\cdot\frac{3x}{\sin3x}\cdot\frac{2x}{3x}=\frac{\sin2x}{2x}\cdot\frac{3x}{\sin3x}\cdot\frac23.
```

The first factor tends to $`1`$, the second is the reciprocal of $`\frac{\sin3x}{3x}\to1`$ and also tends to $`1`$, and the constant is $`\frac23`$:

```math
\lim_{x\to0}\frac{\sin2x}{\sin3x}=1\cdot1\cdot\frac23=\frac23.
```

**Numerical check:** $`x=0.01`$: $`\frac{\sin0.05}{0.01}\approx4.9979`$ and $`\frac{\sin0.02}{\sin0.03}\approx0.66672`$.

**Answer:** $`5`$ and $`\dfrac23`$.
