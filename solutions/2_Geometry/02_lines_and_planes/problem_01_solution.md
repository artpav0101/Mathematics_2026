# Exercise 1. Line Through Two Points

## Question

Find the equation of the line through $`A=(1,2)`$ and $`B=(4,-1)`$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

**Direction vector.** The line is spanned by

```math
\overrightarrow{AB}=B-A=(3,-3)\ \parallel\ (1,-1).
```

**Parametric form** ("point + direction"):

```math
(x,y)=(1,2)+t\,(3,-3),\qquad t\in\mathbb R.
```

**Normal vector.** A normal must be perpendicular to the direction $`(1,-1)`$. Swapping coordinates and changing one sign gives $`n=(1,1)`$, and indeed $`(1,1)\cdot(1,-1)=0`$.

**General form.** The line consists of the points $`X`$ with $`n\cdot(X-A)=0`$:

```math
1\cdot(x-1)+1\cdot(y-2)=0\ \Longrightarrow\ x+y=3.
```

**Check.**

```math
A:\ 1+2=3\ \checkmark,\qquad B:\ 4+(-1)=3\ \checkmark
```

**Answer:** $`(x,y)=(1,2)+t(3,-3)`$, equivalently $`x+y-3=0`$; direction vector $`(3,-3)`$ (or $`(1,-1)`$), normal vector $`(1,1)`$.
