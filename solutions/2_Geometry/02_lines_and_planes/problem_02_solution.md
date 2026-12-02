# Exercise 2. A Line in Space

## Question

Given

```math
L:(x,y,z)=(2,-1,3)+t(1,2,-2).
```

State a point on the line and its direction vector, check whether $`P=(4,3,-1)`$ lies on $`L`$, and find the point corresponding to $`t=-1`$.

## Solution

**Reading the equation.** The form is "point + $`t\cdot`$ direction", so a point on $`L`$ is $`(2,-1,3)`$ (for $`t=0`$) and a direction vector is $`v=(1,2,-2)`$.

**Does $`P=(4,3,-1)`$ lie on $`L`$?** We need one value of $`t`$ that satisfies all three coordinates:

```math
\begin{cases}
2+t=4\\
-1+2t=3\\
3-2t=-1
\end{cases}
\ \Longrightarrow\ t=2,\quad t=2,\quad t=2.
```

All three equations give the same $`t=2`$, so $`P\in L`$.

**The point for $`t=-1`$:**

```math
(2,-1,3)-(1,2,-2)=(1,-3,5).
```

**Answer:** point $`(2,-1,3)`$, direction $`(1,2,-2)`$; $`P`$ lies on $`L`$ (at $`t=2`$); for $`t=-1`$ the point is $`(1,-3,5)`$.
