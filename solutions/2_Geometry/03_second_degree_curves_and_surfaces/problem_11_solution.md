# Exercise 11. Two Similar Surfaces

## Question

Compare

```math
x^2+y^2-z^2=1
```

and

```math
x^2+y^2-z^2=-1.
```

For several values $`z=c`$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

Substitute $`z=c`$ in each equation and look at the horizontal cross-section.

### Surface A: $`x^2+y^2-z^2=1`$

```math
x^2+y^2=1+c^2.
```

The right-hand side is always at least $`1`$, so the cross-section is a circle for **every** $`c`$, with radius $`\sqrt{1+c^2}`$.

| $`c`$ | $`0`$ | $`\pm1`$ | $`\pm2`$ | $`\pm3`$ |
|---|---|---|---|---|
| radius | $`1`$ | $`\sqrt2\approx1.41`$ | $`\sqrt5\approx2.24`$ | $`\sqrt{10}\approx3.16`$ |

The smallest circle (radius $`1`$) is at $`z=0`$, and the radius grows as $`|c|`$ grows. The surface is one connected piece, "a waist" around the $`z`$-axis that widens upward and downward: a **hyperboloid of one sheet**. Check on a vertical section $`x=0`$: $`y^2-z^2=1`$, a hyperbola whose two branches are rotated around the $`z`$-axis to produce one connected surface.

### Surface B: $`x^2+y^2-z^2=-1`$

```math
x^2+y^2=c^2-1.
```

| $`c`$ | $`0`$ | $`\pm\tfrac12`$ | $`\pm1`$ | $`\pm2`$ | $`\pm3`$ |
|---|---|---|---|---|---|
| section | none ($`-1<0`$) | none | point $`(0,0,\pm1)`$ | circle, $`r=\sqrt3`$ | circle, $`r=\sqrt8`$ |

Circles exist only for $`|c|>1`$. For $`|c|<1`$ there are no points at all, so the surface has a gap between $`z=-1`$ and $`z=1`$, and the two pieces touch the $`z`$-axis in single points $`(0,0,\pm1)`$. This is a **hyperboloid of two sheets**. Check on a vertical section $`x=0`$: $`z^2-y^2=1`$, a hyperbola opening along the $`z`$-axis, whose two branches rotate into two separate bowls.

![Two hyperboloids](11.png)

### Difference

Changing the sign of the constant on the right changes the sign of $`c^2\pm1`$: with $`+1`$ the radius$`^2`$ $`=1+c^2`$ is always positive (connected surface, no gap), with $`-1`$ the radius$`^2`$ $`=c^2-1`$ can be negative (empty band $`|z|<1`$, two separate sheets). Both approach the same cone $`x^2+y^2=z^2`$ far from the origin.
