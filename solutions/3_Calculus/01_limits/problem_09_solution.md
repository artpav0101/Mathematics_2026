# Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of

```math
f(x)=\frac1{x-2}
```

as $`x\to2`$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

**Right-hand limit ($`x\to2^+`$).** For $`x>2`$ the denominator $`x-2`$ is a small **positive** number, so $`\frac1{x-2}`$ is a large positive number:

```math
\lim_{x\to2^+}\frac1{x-2}=+\infty.
```

(For example $`x=2.01`$: $`f=100`$; $`x=2.001`$: $`f=1000`$.)

**Left-hand limit ($`x\to2^-`$).** For $`x<2`$ the denominator is a small **negative** number:

```math
\lim_{x\to2^-}\frac1{x-2}=-\infty.
```

(For example $`x=1.99`$: $`f=-100`$.)

**Two-sided limit.** It would exist only if both one-sided limits existed and were equal. Here one is $`+\infty`$ and the other $`-\infty`$, so $`\lim_{x\to2}f(x)`$ **does not exist** (neither as a finite number nor as $`\pm\infty`$).

**Geometry.** Because at least one one-sided limit is infinite, the line $`x=2`$ is a **vertical asymptote**: the graph shoots up on the right of it and down on the left. The graph is a hyperbola; it also has the horizontal asymptote $`y=0`$, since $`f(x)\to0`$ as $`x\to\pm\infty`$.

![Graph of 1/(x-2)](9.png)

**Answer:** $`\lim_{x\to2^+}f=+\infty`$, $`\lim_{x\to2^-}f=-\infty`$, the two-sided limit does not exist; vertical asymptote $`x=2`$.
