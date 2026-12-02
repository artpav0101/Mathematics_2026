# Exercise 8. Linear Combination and Checking the Result

## Question

Check whether $`w=(5,1)`$ can be written as

```math
w=au+bv,
```

where $`u=(1,1)`$ and $`v=(2,-1)`$. If so, find $`a,b`$, reconstruct $`w`$ from them, and explain the geometric meaning of the existence of such coefficients.

## Solution

**Mechanism:** compare coordinates of $`w=au+bv`$:

```math
\begin{cases}
a+2b=5\\
a-b=1
\end{cases}
```

Subtract the second equation from the first: $`3b=4`$, so $`b=\tfrac43`$. Then $`a=1+b=\tfrac73`$.

**Check (reconstruction):**

```math
\tfrac73(1,1)+\tfrac43(2,-1)=\left(\tfrac73+\tfrac83,\ \tfrac73-\tfrac43\right)=(5,1)=w \checkmark
```

**Geometric meaning:** $`u`$ and $`v`$ are not parallel (indeed $`\det\begin{pmatrix}1&2\\1&-1\end{pmatrix}=-3\neq0`$), so they point in two different directions and form a basis of $`\mathbb R^2`$. Moving $`a`$ units along $`u`$ and then $`b`$ units along $`v`$ reaches any point of the plane, in particular the tip of $`w`$. The coefficients $`a,b`$ are the coordinates of $`w`$ in the (oblique) coordinate system given by $`u`$ and $`v`$.

**Answer:** yes, $`w=\tfrac73\,u+\tfrac43\,v`$.
