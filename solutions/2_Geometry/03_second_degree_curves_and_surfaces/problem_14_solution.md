# Exercise 14. Cone and Cylinder

## Question

Compare

```math
x^2+y^2=z^2
```

and

```math
x^2+y^2=4.
```

For each surface, describe the cross-sections $`z=c`$, $`x=0`$, and $`y=0`$, make a sketch, and explain why the radius of the cross-section depends on $`z`$ in the first case but is constant in the second.

## Solution

### Surface 1: $`x^2+y^2=z^2`$ (cone)

- **$`z=c`$:** $`x^2+y^2=c^2`$, a circle of radius $`|c|`$; for $`c=0`$ a single point (the vertex).
- **$`x=0`$:** $`y^2=z^2`$, i.e. $`z=\pm y`$, two lines crossing at the origin.
- **$`y=0`$:** $`x^2=z^2`$, i.e. $`z=\pm x`$, two lines crossing at the origin.

The surface is a double **circular cone** with vertex at the origin, axis $`Oz`$, and half-opening angle $`45^\circ`$ (since $`|z|=r`$).

### Surface 2: $`x^2+y^2=4`$ (cylinder)

- **$`z=c`$:** $`x^2+y^2=4`$, a circle of radius $`2`$ for **every** $`c`$.
- **$`x=0`$:** $`y^2=4`$, i.e. $`y=\pm2`$, two parallel lines (in the plane $`x=0`$, parallel to the $`z`$-axis).
- **$`y=0`$:** $`x^2=4`$, i.e. $`x=\pm2`$, two parallel lines.

The surface is a **circular cylinder** of radius $`2`$ with axis $`Oz`$.

![Cone and cylinder](14.png)

### Why the radius depends on $`z`$ in one case only

Write $`r^2=x^2+y^2`$ for the squared distance from the $`z`$-axis.

- Cone: $`r^2=z^2`$. The variable $`z`$ **appears** in the equation and ties the radius to the height: $`r=|z|`$.
- Cylinder: $`r^2=4`$. The variable $`z`$ **does not appear**, so it is free: the condition restricts only $`(x,y)`$ and says nothing about the height. Every horizontal plane therefore contains the same circle, and the surface is that circle moved along the $`z`$-axis.

Equivalently, the vertical sections show it: the cone's sections are lines that meet and diverge (radius changes linearly), the cylinder's are parallel lines (radius is constant).
