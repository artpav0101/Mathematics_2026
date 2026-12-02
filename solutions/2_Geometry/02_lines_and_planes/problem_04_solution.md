# Exercise 4. Plane Through Three Points

## Question

Find the equation of the plane through

```math
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
```

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

**Two vectors in the plane:**

```math
\overrightarrow{AB}=(-1,1,0),\qquad \overrightarrow{AC}=(-1,0,1).
```

They are not parallel, so they span the plane.

**Normal vector (cross product):**

```math
n=\overrightarrow{AB}\times\overrightarrow{AC}
=\big(1\cdot1-0\cdot0,\ 0\cdot(-1)-(-1)\cdot1,\ (-1)\cdot0-1\cdot(-1)\big)=(1,1,1).
```

**Equation.** Using the point $`A`$: $`1\cdot(x-1)+y+z=0`$, so

```math
x+y+z=1.
```

**Check.**

```math
A:\ 1+0+0=1\ \checkmark,\qquad B:\ 0+1+0=1\ \checkmark,\qquad C:\ 0+0+1=1\ \checkmark
```

**Answer:** $`x+y+z=1`$.
