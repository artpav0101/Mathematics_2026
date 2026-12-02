# Exercise 14. Closest Point on a Line

## Question

Given a point $`P=(4,1)`$ and a line through the origin with direction $`v=(1,2)`$. Using projection, find the closest point on the line, the distance from $`P`$ to the line, and verify that the appropriate vector is perpendicular to the direction of the line.

## Solution

**Mechanism:** the closest point $`Q`$ on the line is the foot of the perpendicular from $`P`$, i.e. the projection of $`\overrightarrow{OP}`$ onto $`v`$.

```math
P\cdot v=4+2=6,\qquad v\cdot v=1+4=5
```

```math
Q=\frac{6}{5}(1,2)=\left(\tfrac65,\tfrac{12}{5}\right)
```

**Perpendicular vector:**

```math
\overrightarrow{QP}=P-Q=\left(4-\tfrac65,\ 1-\tfrac{12}{5}\right)=\left(\tfrac{14}{5},-\tfrac75\right)
```

**Check:**

```math
\overrightarrow{QP}\cdot v=\tfrac{14}{5}-\tfrac{14}{5}=0 \checkmark
```

**Distance:**

```math
d=\|\overrightarrow{QP}\|=\sqrt{\tfrac{196}{25}+\tfrac{49}{25}}=\sqrt{\tfrac{245}{25}}=\frac{7\sqrt5}{5}=\frac{7}{\sqrt5}\approx3.13
```

**Why $`Q`$ is the closest:** for any other point $`X`$ on the line, $`\overrightarrow{QX}\perp\overrightarrow{QP}`$, so by Pythagoras $`\|PX\|^2=\|PQ\|^2+\|QX\|^2>\|PQ\|^2`$.

**Answer:** closest point $`\left(\tfrac65,\tfrac{12}{5}\right)`$, distance $`\dfrac{7\sqrt5}{5}`$.
