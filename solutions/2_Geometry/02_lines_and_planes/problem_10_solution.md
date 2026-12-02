# Exercise 10. Triangle Area from Vectors

## Question

The points $`A=(0,0,0)`$, $`B=(2,1,0)`$, and $`C=(1,3,2)`$ form a triangle. Construct $`\overrightarrow{AB}`$ and $`\overrightarrow{AC}`$, compute the area of the parallelogram using the cross product, and then find the area of the triangle. Explain the factor $`\frac12`$.

## Solution

**Vectors:** $`\overrightarrow{AB}=(2,1,0)`$, $`\overrightarrow{AC}=(1,3,2)`$.

**Cross product:**

```math
\overrightarrow{AB}\times\overrightarrow{AC}=(1\cdot2-0\cdot3,\ 0\cdot1-2\cdot2,\ 2\cdot3-1\cdot1)=(2,-4,5)
```

**Parallelogram area:**

```math
\left\|\overrightarrow{AB}\times\overrightarrow{AC}\right\|=\sqrt{4+16+25}=\sqrt{45}=3\sqrt5
```

**Triangle area:**

```math
\text{Area}=\tfrac12\cdot3\sqrt5=\frac{3\sqrt5}{2}\approx3.35
```

**Why the factor $`\tfrac12`$:** $`\|u\times v\|=\|u\|\,\|v\|\sin\theta`$ is the area of the parallelogram spanned by $`u,v`$. The diagonal from $`B`$ to $`C`$ cuts that parallelogram into two congruent triangles, one of which is $`ABC`$, so the triangle has half the area.

**Answer:** parallelogram area $`3\sqrt5`$, triangle area $`\dfrac{3\sqrt5}{2}`$.
