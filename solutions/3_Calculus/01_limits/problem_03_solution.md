# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute

```math
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
```

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

**The difficulty.** Both $`\sqrt{n^2+5n}`$ and $`n`$ tend to $`+\infty`$, so the difference has the form $`\infty-\infty`$, an indeterminate form: the rules for limits of sums do not apply.

**Conjugation.** Multiply and divide by $`\sqrt{n^2+5n}+n`$ and use $`(A-B)(A+B)=A^2-B^2`$:

```math
\sqrt{n^2+5n}-n
=\frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n}
=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n}
=\frac{5n}{\sqrt{n^2+5n}+n}.
```

Now divide the numerator and denominator by $`n`$ (for $`n>0`$, $`\sqrt{n^2+5n}/n=\sqrt{1+5/n}`$):

```math
\frac{5n}{\sqrt{n^2+5n}+n}=\frac{5}{\sqrt{1+\dfrac5n}+1}\ \longrightarrow\ \frac{5}{\sqrt1+1}=\frac52.
```

**Why it works.** The conjugate turns the difference of two huge numbers into a quotient. The subtraction $`n^2+5n-n^2`$ happens exactly, leaving the small remainder $`5n`$ in the numerator, and the denominator is a sum of positive terms (no cancellation), so the ordinary quotient technique of Exercise 1 applies.

**Numerical check:** $`n=100`$: $`\sqrt{10500}-100\approx2.4695`$; $`n=10^4`$: $`\approx2.4997`$.

**Answer:** $`\dfrac52`$.
