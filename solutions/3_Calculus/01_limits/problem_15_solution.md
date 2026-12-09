# Exercise 15. Observation Versus Proof

## Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $`n`$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

**Chosen objects.**

- Sequence: $`a_n=\left(1+\dfrac1n\right)^n`$ (Exercise 5), analytical result $`e\approx2.71828`$.
- Function: $`f(x)=\dfrac{\sin5x}{x}`$ near $`x=0`$ (Exercise 13), analytical result $`5`$.

**Observation for the sequence.**

| $`n`$ | $`1`$ | $`10`$ | $`100`$ | $`1000`$ | $`10^4`$ | $`10^6`$ |
|---|---|---|---|---|---|---|
| $`a_n`$ | $`2`$ | $`2.5937`$ | $`2.7048`$ | $`2.7169`$ | $`2.71815`$ | $`2.718280`$ |

The values increase and settle near $`2.718`$.

**Observation for the function.** $`f`$ is even, so values for $`-x`$ equal those for $`x`$:

| $`x`$ (from the right) | $`1`$ | $`0.5`$ | $`0.1`$ | $`0.01`$ | $`0.001`$ |
|---|---|---|---|---|---|
| $`f(x)`$ | $`-0.9589`$ | $`1.1969`$ | $`4.7943`$ | $`4.99792`$ | $`4.99998`$ |

| $`x`$ (from the left) | $`-1`$ | $`-0.5`$ | $`-0.1`$ | $`-0.01`$ | $`-0.001`$ |
|---|---|---|---|---|---|
| $`f(x)`$ | $`-0.9589`$ | $`1.1969`$ | $`4.7943`$ | $`4.99792`$ | $`4.99998`$ |

Both one-sided sequences of values approach $`5`$, although $`f(0)`$ is not defined.

![Sequence and function](images/ex15.png)

**Comparison with the analytical results.** The numerical and graphical picture agrees with $`e`$ and $`5`$ obtained earlier by exact arguments (monotonicity and boundedness for the sequence, reduction to $`\frac{\sin u}{u}\to1`$ for the function).

**Why observation is not a proof.**

1. **Finitely many values.** A limit concerns *all* terms beyond some index (or *all* $`x`$ in a punctured neighborhood). Finitely many computed values say nothing about the rest. For example, the sequence equal to $`1`$ for $`n\le10^9`$ and $`2`$ afterwards looks convergent to $`1`$ in any table up to $`10^9`$ but has limit $`2`$.
2. **Sampling can hide behavior.** For $`g(x)=\sin\dfrac1x`$ the values at $`x=\dfrac1{k\pi}`$ are all exactly $`0`$, so such a table suggests $`\lim_{x\to0}g(x)=0`$. In reality $`g`$ oscillates between $`-1`$ and $`1`$ infinitely often near $`0`$ and has no limit.
3. **Numerical error.** In floating-point arithmetic $`\left(1+\frac1n\right)^n`$ gives $`3.035`$ for $`n=10^{15}`$ and exactly $`1`$ for $`n=10^{16}`$, because $`1+10^{-16}`$ rounds to $`1`$.
4. **A sketch is a finite-resolution picture.** It shows a trend at the scale of the drawing but cannot show infinitely fine behavior, nor guarantee that it does not change further out.
5. **Observation does not give the value or existence.** A table suggests a candidate ($`5`$, $`e`$); only an argument (squeeze theorem, monotone bounded sequence, definition with $`\varepsilon`$ and $`\delta`$) establishes that the limit exists and equals it.

**Conclusion.** Tables and sketches are valuable for forming a hypothesis and for catching mistakes, but the existence of a limit must be proved analytically.
