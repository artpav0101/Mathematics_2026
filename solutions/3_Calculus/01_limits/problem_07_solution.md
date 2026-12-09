# Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

```math
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
```

Explain why the value of the function at $`x=3`$ is not needed to compute the limit.

## Solution

**The difficulty.** Substituting $`x=3`$ gives $`\dfrac{9-12+3}{0}=\dfrac00`$, so direct substitution fails.

**Factoring.** $`x^2-4x+3=(x-1)(x-3)`$, hence for $`x\ne3`$

```math
\frac{x^2-4x+3}{x-3}=\frac{(x-1)(x-3)}{x-3}=x-1.
```

Therefore

```math
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=\lim_{x\to3}(x-1)=2.
```

**Why $`f(3)`$ is not needed.** The limit is defined through values of $`f(x)`$ for $`x`$ close to $`3`$ but **different from $`3`$** ($`0<|x-3|<\delta`$). The function $`f(x)=\frac{x^2-4x+3}{x-3}`$ is not even defined at $`x=3`$, yet it coincides with $`x-1`$ at every other point, so near $`3`$ it behaves exactly like $`x-1`$ and approaches $`2`$. Its graph is the line $`y=x-1`$ with a single hole at $`(3,2)`$. The limit describes where the graph is heading, not whether (or with what value) it is defined at the point.

**Answer:** $`2`$.
