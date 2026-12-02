# Exercise 13. Closest Point on a Plane

## Question

Find the point on the plane $`x+2y+2z=4`$ closest to $`P=(3,0,0)`$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

**Normal:** $`n=(1,2,2)`$, $`\|n\|^2=9`$, $`\|n\|=3`$. For $`P`$:

```math
n\cdot P=3,\qquad 3-4=-1
```

so $`P`$ is on the side of the plane opposite to $`n`$.

**Closest point.** It is the foot of the perpendicular from $`P`$, so we move along $`n`$:

```math
Q=P+\frac{4-n\cdot P}{\|n\|^2}\,n=(3,0,0)+\frac19(1,2,2)=\left(\tfrac{28}{9},\ \tfrac29,\ \tfrac29\right).
```

**Check that $`Q`$ is on the plane:**

```math
\tfrac{28}{9}+2\cdot\tfrac29+2\cdot\tfrac29=\tfrac{28+4+4}{9}=4\ \checkmark
```

**Distance:**

```math
\overrightarrow{PQ}=\left(\tfrac19,\tfrac29,\tfrac29\right),\qquad \|\overrightarrow{PQ}\|=\frac{\sqrt{1+4+4}}{9}=\frac13.
```

This agrees with the distance formula $`\dfrac{|3-4|}{3}=\dfrac13`$.

**Perpendicularity.** $`\overrightarrow{PQ}=\tfrac19\,n`$ is a multiple of the normal, hence perpendicular to every direction in the plane.

**Answer:** closest point $`\left(\tfrac{28}{9},\tfrac29,\tfrac29\right)`$, distance $`\tfrac13`$.
