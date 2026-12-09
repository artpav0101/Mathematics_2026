# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

```math
x^2+y^2+z^2=25
```

and the plane $`z=3`$, find the equation of the intersection curve and its radius. Then describe what happens for $`z=c`$ depending on $`c`$.

## Solution

**The sphere** has center $`(0,0,0)`$ and radius $`5`$.

**Intersection with $`z=3`$.** Substitute $`z=3`$:

```math
x^2+y^2+9=25\ \Longrightarrow\ x^2+y^2=16,\qquad z=3.
```

This is a **circle** of radius $`4`$ with center $`(0,0,3)`$, lying in the plane $`z=3`$.

**Check:** $`(4,0,3)`$: $`16+0+9=25`$ $`\checkmark`$. Also by the Pythagorean theorem: the plane is at distance $`3`$ from the center, so $`r=\sqrt{5^2-3^2}=4`$ (a $`3\text{-}4\text{-}5`$ triangle).

**General plane $`z=c`$:**

```math
x^2+y^2=25-c^2.
```

| $`c`$ | cross-section |
|---|---|
| $`\lvert c\rvert<5`$ | circle of radius $`\sqrt{25-c^2}`$, center $`(0,0,c)`$ |
| $`c=0`$ | the largest circle ($`r=5`$), a "great circle" |
| $`\lvert c\rvert=5`$ | single point $`(0,0,\pm5)`$: the plane is tangent to the sphere |
| $`\lvert c\rvert>5`$ | empty: the plane misses the sphere |

The radius shrinks from $`5`$ at the equator to $`0`$ at the poles, as the plane moves away from the center.

![Sphere cut by the plane z = 3](13.png)

**Answer:** $`x^2+y^2=16,\ z=3`$, a circle of radius $`4`$; for general $`c`$ the radius is $`\sqrt{25-c^2}`$ when $`|c|<5`$.
