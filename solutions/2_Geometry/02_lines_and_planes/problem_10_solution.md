# Exercise 10. Projection of a Point onto a Plane

## Question

Find the orthogonal projection of $`P=(2,1,3)`$ onto the plane $`x+y+z=3`$, and then find the reflection of $`P`$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

**Normal and offset.** $`n=(1,1,1)`$, $`\|n\|^2=3`$. For $`P`$:

```math
n\cdot P=2+1+3=6,\qquad 6-3=3.
```

**Projection.** Move $`P`$ along $`-n`$ until the plane is reached. The step is $`\dfrac{n\cdot P-3}{\|n\|^2}=\dfrac33=1`$:

```math
P'=P-1\cdot n=(2,1,3)-(1,1,1)=(1,0,2).
```

**Check that $`P'`$ is on the plane:** $`1+0+2=3`$ $`\checkmark`$. Also $`\overrightarrow{P'P}=(1,1,1)`$ is parallel to $`n`$, so the segment is perpendicular to the plane.

**Distance:** $`\|\overrightarrow{P'P}\|=\sqrt3`$ (matches $`\dfrac{|6-3|}{\sqrt3}=\sqrt3`$).

**Reflection.** Go twice as far:

```math
P''=P-2n=(2,1,3)-(2,2,2)=(0,-1,1).
```

**Check of the midpoint:**

```math
\frac{P+P''}{2}=\frac{(2,1,3)+(0,-1,1)}{2}=(1,0,2)=P',
```

and $`1+0+2=3`$ $`\checkmark`$, so the midpoint lies in the plane. Also $`\overrightarrow{PP''}=(-2,-2,-2)\parallel n`$, so the segment is perpendicular to the plane, as a reflection requires.

**Answer:** projection $`(1,0,2)`$; reflection $`(0,-1,1)`$.
