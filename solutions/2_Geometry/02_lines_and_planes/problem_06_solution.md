# Exercise 6. Angle Between Planes

## Question

Given

```math
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
```

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

**Normal vectors** (read off from the coefficients):

```math
n_1=(1,1,1),\qquad n_2=(1,-1,0).
```

**Parallel?** Planes are parallel exactly when their normals are proportional. Here $`n_1`$ and $`n_2`$ are not proportional, so the planes are **not parallel** and they intersect in a line.

**Angle.**

```math
n_1\cdot n_2=1-1+0=0
```

so $`\cos\theta=0`$ and $`\theta=90^\circ`$. The planes are perpendicular.

**Why normals suffice.** The angle between two planes equals the angle between their normals (or its supplement, and one takes the acute or right one). Rotating a plane rotates its normal by the same amount, so the normals carry all the information about orientation. The positions of the planes (the constants $`1`$ and $`2`$) do not affect the angle.

**Answer:** the planes are not parallel; the angle between them is $`90^\circ`$.
