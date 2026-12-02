# Exercise 3. Plane Through a Point with a Given Normal Vector

## Question

Find the equation of the plane through $`P=(1,-2,3)`$ and perpendicular to $`n=(2,1,-1)`$. Check the result by substituting the point $`P`$ and explain the role of the normal vector.

## Solution

**Mechanism.** A point $`X=(x,y,z)`$ lies in the plane exactly when $`\overrightarrow{PX}\perp n`$, i.e. $`n\cdot(X-P)=0`$:

```math
2(x-1)+1\cdot(y+2)-1\cdot(z-3)=0
```

```math
2x-2+y+2-z+3=0\ \Longrightarrow\ 2x+y-z=-3.
```

**Check.** Substituting $`P`$:

```math
2\cdot1+(-2)-3=-3\ \checkmark
```

**Role of the normal vector.** $`n`$ is perpendicular to every vector lying in the plane, so it fixes the plane's orientation. Its coordinates are the coefficients of $`x,y,z`$ in the equation, and the point $`P`$ only fixes where the plane sits (it determines the constant on the right-hand side).

**Answer:** $`2x+y-z+3=0`$.
