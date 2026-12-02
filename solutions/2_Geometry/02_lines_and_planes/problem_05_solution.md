# Exercise 5. Relative Position of Two Lines

## Question

Analyze the position of

```math
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
```

```math
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
```

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

**Step 1: are they parallel?** The directions $`v_1=(1,2,1)`$ and $`v_2=(0,1,-1)`$ are not proportional (the first coordinate of $`v_2`$ is $`0`$, that of $`v_1`$ is not). So the lines are not parallel.

**Step 2: do they intersect?** Set the points equal:

```math
\begin{cases}
1+t=2\\
1+2t=s\\
t=1-s
\end{cases}
```

The first equation gives $`t=1`$. The second gives $`s=3`$. The third then requires $`t=1-3=-2`$, but $`t=1`$. This is a contradiction, so there is no intersection.

**Independent check (triple product).** Let $`w`$ be the vector between the base points:

```math
w=(2,0,1)-(1,1,0)=(1,-1,1),\qquad v_1\times v_2=(-3,1,1),
```

```math
w\cdot(v_1\times v_2)=-3-1+1=-3\neq0.
```

A nonzero value means $`w,v_1,v_2`$ do not lie in a common plane, so the lines are not coplanar.

**Conclusion.** The lines are not parallel and do not intersect, so they are **skew**. (Two lines in space either lie in one plane, and then they intersect or are parallel, or they are skew.)

**Answer:** skew lines.
