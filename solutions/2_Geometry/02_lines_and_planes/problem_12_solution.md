# Exercise 12. Intersection Line of Two Planes

## Question

Find a parametric equation of the line that is the intersection of

```math
x+y+z=3,\qquad x-y+z=1.
```

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

**Method 1: solve the system.** Subtracting the second equation from the first gives $`2y=2`$, so $`y=1`$. Then $`x+z=2`$. Choose $`x=t`$ as the free parameter, so $`z=2-t`$:

```math
(x,y,z)=(t,\ 1,\ 2-t)=(0,1,2)+t\,(1,0,-1).
```

Direction vector from the system: $`(1,0,-1)`$.

**Method 2: cross product of the normals.** $`n_1=(1,1,1)`$, $`n_2=(1,-1,1)`$:

```math
n_1\times n_2=\big(1\cdot1-1\cdot(-1),\ 1\cdot1-1\cdot1,\ 1\cdot(-1)-1\cdot1\big)=(2,0,-2)=2\,(1,0,-1).
```

The intersection line lies in both planes, so its direction is perpendicular to both normals, and that is exactly what the cross product produces.

**Comparison.** Both methods give the same direction up to the scalar factor $`2`$ (a nonzero multiple describes the same direction).

**Check.** A point on the line: $`(t,1,2-t)`$.

```math
t+1+2-t=3\ \checkmark,\qquad t-1+2-t=1\ \checkmark
```

**Answer:** $`(x,y,z)=(0,1,2)+t(1,0,-1)`$.
