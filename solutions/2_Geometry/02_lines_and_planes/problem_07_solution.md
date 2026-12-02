# Exercise 7. Linear Dependence Without Heavy Computation

## Question

Given

```math
u=(1,2,3),\qquad v=(2,4,6),\qquad w=(0,1,1).
```

Identify a specific relation between $`u`$ and $`v`$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

## Solution

**Observation:** $`v=(2,4,6)=2\,(1,2,3)=2u`$, so $`v`$ is a scalar multiple of $`u`$ (they are parallel, lying on the same line through the origin).

**Consequence:** this gives a nontrivial linear relation

```math
2u-v+0\cdot w=0,
```

with coefficients $`(2,-1,0)`$, not all zero. By definition, $`u,v,w`$ are therefore **linearly dependent**; they cannot be linearly independent.

**Why no long computation is needed:** any set of vectors that contains two parallel vectors (or a zero vector, or one vector that is a combination of the others) is dependent, whatever the remaining vectors are. Geometrically, $`u`$ and $`v`$ span only a line, so together with $`w`$ the set spans at most a plane in $`\mathbb R^3`$, not all of $`\mathbb R^3`$. (Equivalently, the determinant of the matrix with rows $`u,v,w`$ is $`0`$, because two rows are proportional.)

**Answer:** $`v=2u`$, hence $`u,v,w`$ are linearly dependent.
