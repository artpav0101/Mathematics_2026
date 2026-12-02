# Exercise 12. A Normal Vector to a Plane

## Question

Given $`A=(1,0,2)`$, $`B=(2,1,0)`$, and $`C=(0,3,1)`$. Construct two vectors lying in the plane, find a vector perpendicular to both, and check the perpendicularity using dot products.

## Solution

**Vectors in the plane:**

```math
\overrightarrow{AB}=(2-1,\,1-0,\,0-2)=(1,1,-2),\qquad
\overrightarrow{AC}=(0-1,\,3-0,\,1-2)=(-1,3,-1)
```

**Normal vector** (cross product):

```math
n=\overrightarrow{AB}\times\overrightarrow{AC}
=\big(1\cdot(-1)-(-2)\cdot3,\ (-2)(-1)-1\cdot(-1),\ 1\cdot3-1\cdot(-1)\big)=(5,3,4)
```

**Check:**

```math
n\cdot\overrightarrow{AB}=5+3-8=0 \checkmark,\qquad
n\cdot\overrightarrow{AC}=-5+9-4=0 \checkmark
```

**Interpretation:** $`\overrightarrow{AB}`$ and $`\overrightarrow{AC}`$ are not parallel, so they span the plane, and $`n`$ perpendicular to both is perpendicular to every vector in the plane. The plane through $`A`$ is therefore $`5(x-1)+3y+4(z-2)=0`$, i.e. $`5x+3y+4z=13`$ (check: $`B`$ gives $`10+3+0=13`$, $`C`$ gives $`0+9+4=13`$).

**Answer:** $`n=(5,3,4)`$ (any nonzero multiple also works).
