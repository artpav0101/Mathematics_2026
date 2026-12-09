# Exercise 9. Ellipsoid and Its Cross-Sections

## Question

Consider

```math
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
```

Give the semiaxis lengths, describe the cross-section $`z=0`$, and explain how the cross-sections $`z=c`$ change for $`|c|<4`$.

## Solution

**Semiaxes.** $`a^2=9`$, $`b^2=4`$, $`c^2=16`$, so the semiaxes are $`3`$ (along $`x`$), $`2`$ (along $`y`$) and $`4`$ (along $`z`$). The surface is an **ellipsoid** centered at the origin; it is the longest along the $`z`$-axis.

**Cross-section $`z=0`$.**

```math
\frac{x^2}{9}+\frac{y^2}{4}=1,
```

an ellipse with semiaxes $`3`$ and $`2`$ (the "equator", the largest cross-section).

**Cross-sections $`z=c`$.** Substitute $`z=c`$ and move the $`z`$-term to the right:

```math
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}.
```

For $`|c|<4`$ the right-hand side is positive; dividing by it gives

```math
\frac{x^2}{9k^2}+\frac{y^2}{4k^2}=1,\qquad k=\sqrt{1-\frac{c^2}{16}}\in(0,1],
```

an ellipse with semiaxes $`3k`$ and $`2k`$.

- All these ellipses have the **same shape** (ratio of semiaxes $`3:2`$), only scaled by $`k`$.
- They are **largest at $`c=0`$** ($`k=1`$) and **shrink** as $`|c|`$ grows.
- For $`|c|=4`$: $`k=0`$, the cross-section is a single point $`(0,0,\pm4)`$.
- For $`|c|>4`$ the right-hand side is negative and there are no real points.

Example: $`c=2`$ gives $`k=\sqrt{1-\tfrac4{16}}=\tfrac{\sqrt3}{2}`$, semiaxes $`\tfrac{3\sqrt3}{2}\approx2.6`$ and $`\sqrt3\approx1.73`$.

![Ellipsoid](9.png)

**Answer:** semiaxes $`3,2,4`$; $`z=0`$ gives the ellipse $`\frac{x^2}{9}+\frac{y^2}{4}=1`$; for $`|c|<4`$ the sections are similar ellipses scaled by $`\sqrt{1-c^2/16}`$, shrinking to points at $`z=\pm4`$.
