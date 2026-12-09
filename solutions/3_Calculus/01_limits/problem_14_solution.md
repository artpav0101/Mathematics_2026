# Exercise 14. A $`0/0`$ Limit with Trigonometry

## Question

Compute

```math
\lim_{x\to0}\frac{1-\cos x}{x^2}.
```

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

**The form.** At $`x=0`$ the numerator is $`1-1=0`$ and the denominator is $`0`$: the form $`\frac00`$.

**Identity.** Use the half-angle identity $`1-\cos x=2\sin^2\dfrac x2`$:

```math
\frac{1-\cos x}{x^2}=\frac{2\sin^2\dfrac x2}{x^2}.
```

**Reduction to the fundamental limit.** Write $`x^2=4\left(\dfrac x2\right)^2`$:

```math
\frac{2\sin^2\dfrac x2}{4\left(\dfrac x2\right)^2}=\frac12\left(\frac{\sin\dfrac x2}{\dfrac x2}\right)^2.
```

With $`u=\frac x2\to0`$, $`\frac{\sin u}{u}\to1`$, so

```math
\lim_{x\to0}\frac{1-\cos x}{x^2}=\frac12\cdot1^2=\frac12.
```

**Alternative route (conjugate).**

```math
\frac{1-\cos x}{x^2}=\frac{(1-\cos x)(1+\cos x)}{x^2(1+\cos x)}=\frac{\sin^2x}{x^2}\cdot\frac1{1+\cos x}\to1\cdot\frac12=\frac12.
```

**Numerical check:** $`x=0.1`$: $`\frac{1-\cos0.1}{0.01}\approx0.49958`$.

**Answer:** $`\dfrac12`$.
