# Exercise 1. Vector Operations and Their Meaning

## Question

For $`u=(2,-1,3)`$ and $`v=(-1,4,2)`$ compute

```math
u+v,\qquad u-v,\qquad 3u-2v.
```

Then verify that $`(u+v)-v=u`$, and explain geometrically what adding two vectors means.

## Solution

**Mechanism:** vectors in $`\mathbb R^3`$ are added, subtracted and scaled coordinate by coordinate.

```math
u+v=(2-1,\,-1+4,\,3+2)=(1,3,5)
```

```math
u-v=(2+1,\,-1-4,\,3-2)=(3,-5,1)
```

```math
3u-2v=(6,-3,9)-(-2,8,4)=(8,-11,5)
```

**Check:**

```math
(u+v)-v=(1+1,\,3-4,\,5-2)=(2,-1,3)=u \checkmark
```

**Geometric meaning:** place the tail of $`v`$ at the head of $`u`$. The vector from the tail of $`u`$ to the head of $`v`$ is $`u+v`$ (triangle rule). Equivalently, $`u+v`$ is the diagonal of the parallelogram spanned by $`u`$ and $`v`$ drawn from a common origin. Subtracting $`v`$ afterwards undoes the step along $`v`$, which returns $`u`$.

**Answer:** $`u+v=(1,3,5)`$, $`u-v=(3,-5,1)`$, $`3u-2v=(8,-11,5)`$.
