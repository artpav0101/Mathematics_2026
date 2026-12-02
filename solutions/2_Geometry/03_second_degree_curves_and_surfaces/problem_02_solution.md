# Exercise 2. Circle by Completing the Square

## Question

Reduce

```math
x^2+y^2-6x+4y-3=0
```

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

## Solution

**Completing the square.** Group the $`x`$-terms and the $`y`$-terms:

```math
(x^2-6x)+(y^2+4y)=3.
```

Add $`9`$ and $`4`$ to both sides:

```math
(x^2-6x+9)+(y^2+4y+4)=3+9+4
```

```math
(x-3)^2+(y+2)^2=16.
```

**Center and radius:** center $`S=(3,-2)`$, radius $`r=\sqrt{16}=4`$.

**Check with two simple points.** Points at distance $`4`$ from the center along the axes: $`(7,-2)`$ and $`(3,2)`$.

| Point | General form $`x^2+y^2-6x+4y-3`$ | Canonical form $`(x-3)^2+(y+2)^2`$ |
|---|---|---|
| $`(7,-2)`$ | $`49+4-42-8-3=0`$ $`\checkmark`$ | $`16+0=16`$ $`\checkmark`$ |
| $`(3,2)`$ | $`9+4-18+8-3=0`$ $`\checkmark`$ | $`0+16=16`$ $`\checkmark`$ |

Both forms agree, as they must, since completing the square is an equivalent transformation.

![Circle with center (3,-2) and radius 4](2.png)

**Answer:** $`(x-3)^2+(y+2)^2=16`$, center $`(3,-2)`$, radius $`4`$.
