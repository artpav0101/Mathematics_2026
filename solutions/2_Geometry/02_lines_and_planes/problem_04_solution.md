# Exercise 4. Dot Product and Perpendicularity

## Question

For $`u=(1,2,-1)`$ and $`v=(2,-1,3)`$ compute $`u\cdot v`$ and determine whether the vectors are perpendicular. Then find $`a`$ so that $`w=(2,-1,a)`$ is perpendicular to $`u`$, and check the result.

## Solution

**Mechanism:** two nonzero vectors are perpendicular if and only if their dot product is $`0`$.

```math
u\cdot v=1\cdot2+2\cdot(-1)+(-1)\cdot3=2-2-3=-3\neq0
```

So $`u`$ and $`v`$ are **not** perpendicular (the negative sign also says the angle is obtuse).

**Finding $`a`$.** Require $`u\cdot w=0`$:

```math
u\cdot w=1\cdot2+2\cdot(-1)+(-1)\cdot a=2-2-a=-a=0\ \Rightarrow\ a=0
```

**Check:** for $`w=(2,-1,0)`$,

```math
u\cdot w=2-2+0=0 \checkmark
```

**Answer:** $`u\cdot v=-3`$ (not perpendicular); $`a=0`$.
