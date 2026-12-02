# Exercise 13. Do Four Points Lie in One Plane?

## Question

Given

```math
A=(0,0,0),\qquad B=(1,2,0),\qquad C=(0,1,1),\qquad D=(2,5,1).
```

1. Construct $`\overrightarrow{AB}`$ and $`\overrightarrow{AC}`$.
2. Find $`n=\overrightarrow{AB}\times\overrightarrow{AC}`$.
3. Construct $`\overrightarrow{AD}`$ and check whether $`\overrightarrow{AD}\cdot n=0`$.
4. Based on this, decide whether $`D`$ lies in the plane determined by $`A,B,C`$, and justify the criterion.

## Solution

**1. Vectors.** $`\overrightarrow{AB}=(1,2,0)`$, $`\overrightarrow{AC}=(0,1,1)`$.

**2. Normal.**

```math
n=\overrightarrow{AB}\times\overrightarrow{AC}=(2\cdot1-0\cdot1,\ 0\cdot0-1\cdot1,\ 1\cdot1-2\cdot0)=(2,-1,1)
```

**3. Test.** $`\overrightarrow{AD}=(2,5,1)`$ and

```math
\overrightarrow{AD}\cdot n=2\cdot2+5\cdot(-1)+1\cdot1=4-5+1=0
```

**4. Conclusion.** $`D`$ lies in the plane through $`A,B,C`$.

**Justification of the criterion:** the plane through $`A`$ with normal $`n`$ consists exactly of the points $`X`$ with $`\overrightarrow{AX}\cdot n=0`$. Since $`A,B,C`$ are not collinear ($`n\ne0`$), $`n`$ is a genuine normal vector of their plane, so $`\overrightarrow{AD}\cdot n=0`$ is equivalent to $`D`$ lying in that plane.

**Independent check:** $`\overrightarrow{AD}=2\,\overrightarrow{AB}+\overrightarrow{AC}`$, because $`(2,4,0)+(0,1,1)=(2,5,1)`$. So $`\overrightarrow{AD}`$ is a combination of two vectors of the plane, hence lies in it.

**Answer:** yes, the four points are coplanar.
