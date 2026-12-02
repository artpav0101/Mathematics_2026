# Exercise 2. Distance as the Length of a Vector

## Question

The points are $`A=(1,2,3)`$ and $`B=(4,-2,6)`$.

1. Construct $`\overrightarrow{AB}`$.
2. Compute its length.
3. Compute the distance between the points using the coordinate formula.
4. Explain why both calculations give the same result.

## Solution

**1. The vector.** $`\overrightarrow{AB}=B-A=(4-1,\,-2-2,\,6-3)=(3,-4,3)`$.

**2. Its length.**

```math
\|\overrightarrow{AB}\|=\sqrt{3^2+(-4)^2+3^2}=\sqrt{9+16+9}=\sqrt{34}
```

**3. Coordinate formula.**

```math
d(A,B)=\sqrt{(4-1)^2+(-2-2)^2+(6-3)^2}=\sqrt{9+16+9}=\sqrt{34}
```

**4. Why they agree.** The coordinates of $`\overrightarrow{AB}`$ are exactly the coordinate differences $`x_B-x_A,\ y_B-y_A,\ z_B-z_A`$. The distance formula squares and sums these same differences, so it *is* the length formula applied to $`\overrightarrow{AB}`$. Geometrically, the segment $`AB`$ is a representative of the vector $`\overrightarrow{AB}`$, so its length is the distance.

**Answer:** $`\overrightarrow{AB}=(3,-4,3)`$ and $`d(A,B)=\sqrt{34}\approx 5.83`$.
