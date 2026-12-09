# Exercise 8. A Square Root in a Function Limit

## Question

Compute

```math
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
```

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

**The difficulty.** At $`x=4`$ we get $`\frac{2-2}{0}=\frac00`$.

**Rationalizing the numerator.** Multiply the numerator and denominator by the conjugate $`\sqrt x+2`$:

```math
\frac{\sqrt x-2}{x-4}\cdot\frac{\sqrt x+2}{\sqrt x+2}=\frac{x-4}{(x-4)(\sqrt x+2)}=\frac1{\sqrt x+2}\qquad(x\ne4).
```

The troublesome factor $`x-4`$ cancels, and the remaining function is continuous at $`4`$:

```math
\lim_{x\to4}\frac1{\sqrt x+2}=\frac1{2+2}=\frac14.
```

**Check.** $`x=4.01`$: $`\frac{\sqrt{4.01}-2}{0.01}\approx0.24984`$; $`x=3.99`$: $`\approx0.25016`$.

**Comparison with Exercise 3.** In both cases the conjugate is used to apply $`(A-B)(A+B)=A^2-B^2`$, which removes the square root and exposes a factor that can be cancelled or divided out.

| | Exercise 3 | Exercise 8 |
|---|---|---|
| indeterminate form | $`\infty-\infty`$ | $`\frac00`$ |
| what the conjugate produces | $`5n`$ in the numerator | $`x-4`$ in the numerator, cancelling the denominator |
| next step | divide by $`n`$ | cancel $`x-4`$ |

**Answer:** $`\dfrac14`$.
