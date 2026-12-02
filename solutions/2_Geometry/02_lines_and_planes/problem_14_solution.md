# Exercise 14. Contrast: Intersection and Parallelism

## Question

From the point $`P=(0,0,1)`$, two lines are drawn with direction vectors

```math
v_1=(2,1,-1),\qquad v_2=(2,1,0).
```

For each line, analyze its position relative to the plane $`z=0`$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

**Normal of the plane $`z=0`$:** $`n=(0,0,1)`$.

**Test via the dot product.**

```math
v_1\cdot n=-1\neq0,\qquad v_2\cdot n=0.
```

- $`v_1\cdot n\ne0`$: line 1 crosses the plane in exactly one point.
- $`v_2\cdot n=0`$: line 2 is parallel to the plane or lies in it.

**Line 1:** $`(x,y,z)=(2t,\ t,\ 1-t)`$. The condition $`z=0`$ gives $`t=1`$, so the intersection point is

```math
(2,\ 1,\ 0).
```

**Line 2:** it keeps the height $`z=1`$ throughout (the third coordinate of $`v_2`$ is $`0`$), so it never reaches $`z=0`$. Recognizing it without solving anything: $`v_2\cdot n=0`$ means the line never moves toward or away from the plane, and the starting point $`P`$ is not in the plane ($`z=1\ne0`$), so the line is parallel to the plane and has no common point with it. Its distance from the plane is $`1`$.

**Answer:** line 1 meets the plane at $`(2,1,0)`$; line 2 is parallel to the plane (at distance $`1`$) and does not meet it.
