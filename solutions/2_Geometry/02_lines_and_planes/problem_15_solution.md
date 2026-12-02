# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Let

```math
L:p+tv,\qquad \Pi:n\cdot x=d.
```

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

**Mechanism.** Substitute $`x=p+tv`$ into the plane equation:

```math
n\cdot(p+tv)=d\ \Longleftrightarrow\ (n\cdot v)\,t=d-n\cdot p.
```

This is a linear equation in $`t`$, and the three cases correspond to its three possible behaviors.

| Case | Condition | Solutions for $`t`$ | Result |
|------|-----------|---------------------|--------|
| 1 | $`n\cdot v\ne0`$ | exactly one, $`t=\dfrac{d-n\cdot p}{n\cdot v}`$ | one intersection point |
| 2 | $`n\cdot v=0`$ and $`n\cdot p\ne d`$ | none ($`0=\text{nonzero}`$) | parallel, no common points |
| 3 | $`n\cdot v=0`$ and $`n\cdot p=d`$ | all $`t`$ ($`0=0`$) | line contained in the plane |

**Examples.** Take the plane $`\Pi: z=0`$, i.e. $`n=(0,0,1)`$, $`d=0`$.

1. **One point:** $`p=(0,0,1)`$, $`v=(1,0,-1)`$. Then $`n\cdot v=-1\ne0`$ and $`t=\dfrac{0-1}{-1}=1`$, so the point is $`(1,0,0)`$.
2. **Parallel:** $`p=(0,0,1)`$, $`v=(1,0,0)`$. Then $`n\cdot v=0`$ and $`n\cdot p=1\ne0`$, so the line stays at height $`1`$ and never meets the plane.
3. **Contained:** $`p=(0,0,0)`$, $`v=(1,1,0)`$. Then $`n\cdot v=0`$ and $`n\cdot p=0=d`$, so every point $`(t,t,0)`$ lies in the plane.

**Geometric meaning.** $`n\cdot v`$ tells whether the line moves through the plane (the direction has a component along the normal). If it does not, the position of any one point decides between "beside the plane" and "in the plane".
