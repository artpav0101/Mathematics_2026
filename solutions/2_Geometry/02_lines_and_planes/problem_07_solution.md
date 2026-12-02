# Exercise 7. A Line Relative to a Plane

## Question

For

```math
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
```

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

**Step 1: direction vs. normal.** $`v=(1,-1,0)`$ and $`n=(1,1,1)`$:

```math
v\cdot n=1-1+0=0.
```

So the line is perpendicular to the normal, i.e. parallel to the plane or contained in it. It cannot meet the plane in exactly one point.

**Step 2: is one point of the line in the plane?** Take $`(1,1,0)`$:

```math
1+1+0=2\ \checkmark
```

**Check for every point.** The point for parameter $`t`$ is $`(1+t,\,1-t,\,0)`$ and

```math
(1+t)+(1-t)+0=2\quad\text{for all }t.
```

**Conclusion.** The line **lies in** the plane.

**Role of $`v\cdot n`$.** The dot product measures how much the line moves along the normal direction, i.e. how fast it leaves the plane.

- If $`v\cdot n\ne0`$, the line crosses the plane at exactly one point.
- If $`v\cdot n=0`$, it never changes its "height" relative to the plane: either it stays in it (when one point is in the plane) or it never touches it.

**Answer:** $`L\subset\Pi`$.
