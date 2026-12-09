# Exercise 12. Exponential Function Limit

## Question

Compute

```math
\lim_{x\to0}(1+3x)^{1/x}.
```

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

**The form.** As $`x\to0`$ the base $`1+3x\to1`$ and the exponent $`\frac1x\to\pm\infty`$: an indeterminate form $`1^\infty`$, the same type as in Exercise 5.

**Transformation.** We want the exponent to be the reciprocal of what is added to $`1`$. Since the added term is $`3x`$, write $`\frac1x=\frac3{3x}`$:

```math
(1+3x)^{1/x}=\left[(1+3x)^{\frac1{3x}}\right]^3.
```

**Substitution.** Let $`h=3x`$. Then $`h\to0`$ as $`x\to0`$, and the inner expression is $`(1+h)^{1/h}`$. Using the continuous-variable form of the limit from Exercise 5,

```math
\lim_{h\to0}(1+h)^{1/h}=e
```

(equivalently, with $`m=\frac1h\to\pm\infty`$: $`\left(1+\frac1m\right)^m\to e`$), we obtain

```math
\lim_{x\to0}(1+3x)^{1/x}=e^3.
```

**Connection to Exercise 5.** Exercise 5 treats $`\left(1+\frac1n\right)^n`$ for integer $`n\to\infty`$. The pattern is the same: $`(1+\text{small})^{1/\text{small}}\to e`$. Two additional ingredients appear here: (a) the exponent has to be adjusted by a constant, which becomes the power $`3`$ outside, and (b) the variable is real and may approach $`0`$ from both sides, so one needs that the limit $`e`$ also holds for real $`m\to+\infty`$ and $`m\to-\infty`$ (a standard extension of the sequence result).

**Numerical check:** $`x=0.001`$: $`(1.003)^{1000}\approx19.996`$, while $`e^3\approx20.0855`$.

**Answer:** $`e^3`$.
