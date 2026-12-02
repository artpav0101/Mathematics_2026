# Exercise 9. Distances

## Question

Compute:

1. the distance from $`P=(2,3)`$ to the line $`3x+4y-10=0`$,
2. the distance from $`Q=(2,-1,3)`$ to the plane $`2x-2y+z-4=0`$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

**1. Point to line in the plane.** The normal is $`n=(3,4)`$, $`\|n\|=5`$.

```math
d=\frac{|3\cdot2+4\cdot3-10|}{\sqrt{3^2+4^2}}=\frac{|8|}{5}=\frac85.
```

**2. Point to plane in space.** The normal is $`n=(2,-2,1)`$, $`\|n\|=\sqrt{4+4+1}=3`$.

```math
d=\frac{|2\cdot2-2\cdot(-1)+3-4|}{\sqrt{2^2+(-2)^2+1^2}}=\frac{|4+2+3-4|}{3}=\frac53.
```

**Common idea.** Both formulas have the form

```math
d=\frac{|n\cdot P-c|}{\|n\|}
```

for the line/plane $`n\cdot X=c`$. The numerator is the "signed excess" of $`P`$ relative to the line or plane, and dividing by $`\|n\|`$ converts it to a length. Geometrically, the shortest path from $`P`$ to the line or plane runs along the normal direction, so the distance equals the length of the projection of $`\overrightarrow{P_0P}`$ (with $`P_0`$ any point of the line or plane) onto $`n`$. The formula does not change when passing from $`\mathbb R^2`$ to $`\mathbb R^3`$; only the number of coordinates does.

**Answer:** $`\dfrac85`$ and $`\dfrac53`$.
