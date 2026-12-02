# Exercise 8. Intersection Point of a Line and a Plane

## Question

Find the intersection point of

```math
(x,y,z)=(1,0,2)+t(1,2,-1)
```

with the plane $`x+y+z=4`$. Check the result by substituting it into both descriptions.

## Solution

**Mechanism.** Substitute the parametric coordinates $`(1+t,\ 2t,\ 2-t)`$ into the plane equation:

```math
(1+t)+2t+(2-t)=4\ \Longrightarrow\ 3+2t=4\ \Longrightarrow\ t=\tfrac12.
```

(Here $`v\cdot n=1+2-1=2\ne0`$, so there is exactly one intersection point.)

**The point:**

```math
\left(1+\tfrac12,\ 2\cdot\tfrac12,\ 2-\tfrac12\right)=\left(\tfrac32,\ 1,\ \tfrac32\right).
```

**Check in the plane:**

```math
\tfrac32+1+\tfrac32=4\ \checkmark
```

**Check on the line** (with $`t=\tfrac12`$):

```math
(1,0,2)+\tfrac12(1,2,-1)=\left(\tfrac32,1,\tfrac32\right)\ \checkmark
```

**Answer:** $`\left(\tfrac32,\,1,\,\tfrac32\right)`$.
