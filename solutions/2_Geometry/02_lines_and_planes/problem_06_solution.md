# Exercise 6. Projection and Perpendicular Component

## Question

Find the projection of $`u=(4,2)`$ onto the direction $`v=(1,1)`$. Then compute

```math
r=u-\mathrm{proj}_v\,u
```

and verify that $`r\cdot v=0`$. Explain this result geometrically.

## Solution

**Mechanism:**

```math
\mathrm{proj}_v\,u=\frac{u\cdot v}{v\cdot v}\,v
```

```math
u\cdot v=4+2=6,\qquad v\cdot v=1+1=2
```

```math
\mathrm{proj}_v\,u=\frac{6}{2}(1,1)=(3,3)
```

**Perpendicular component:**

```math
r=u-\mathrm{proj}_v\,u=(4,2)-(3,3)=(1,-1)
```

**Check:**

```math
r\cdot v=1\cdot1+(-1)\cdot1=0 \checkmark
```

**Geometric meaning:** $`(3,3)`$ is the "shadow" of $`u`$ on the line spanned by $`v`$ (the foot of the perpendicular dropped from the tip of $`u`$). The vector $`r`$ is the segment joining that foot to the tip of $`u`$, so it must be perpendicular to the line. Hence $`u=(3,3)+(1,-1)`$ is a decomposition into a part parallel to $`v`$ and a part perpendicular to $`v`$.

**Answer:** $`\mathrm{proj}_v\,u=(3,3)`$, $`r=(1,-1)`$.
