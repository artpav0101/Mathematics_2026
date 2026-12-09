# Exercise 10. Continuity of a Piecewise Function

## Question

Find $`a`$ so that

```math
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
```

is continuous at $`x=2`$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

**Definition of continuity at $`x=2`$.** Three quantities must agree:

```math
\lim_{x\to2^-}f(x)=\lim_{x\to2^+}f(x)=f(2).
```

**Left-hand limit.** For $`x<2`$, $`f(x)=ax+1`$, which is continuous, so

```math
\lim_{x\to2^-}f(x)=2a+1.
```

**Right-hand limit.** For $`x>2`$, $`f(x)=x^2-1`$:

```math
\lim_{x\to2^+}f(x)=4-1=3.
```

**Function value.** $`f(2)=2^2-1=3`$ (the second branch, since $`x\ge2`$).

**Condition.** The right-hand limit already equals $`f(2)`$ (the second branch is continuous from the right). It remains to match the left side:

```math
2a+1=3\ \Longrightarrow\ a=1.
```

**Comparison for $`a=1`$:**

| left-hand limit | right-hand limit | $`f(2)`$ |
|---|---|---|
| $`2\cdot1+1=3`$ | $`3`$ | $`3`$ |

All three coincide, so $`f`$ is continuous at $`2`$. For any other $`a`$ the left limit $`2a+1\ne3`$ and the graph has a jump of size $`3-(2a+1)`$.

![Graph of the piecewise function for a = 1](images/ex10.png)

**Answer:** $`a=1`$.
