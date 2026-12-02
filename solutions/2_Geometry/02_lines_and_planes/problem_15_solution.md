# Exercise 15. Comparing Directions Using the Cosine of the Angle

## Question

Given

```math
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3).
```

For each pair, compute

```math
\frac{u\cdot v}{\|u\|\,\|v\|}.
```

Order the pairs by increasing angle between the vectors. Explain why for $`a`$ and $`b`$ the value is $`1`$ even though the vectors have different lengths.

## Solution

**Lengths:**

```math
\|a\|=\sqrt{1+4+1}=\sqrt6,\qquad \|b\|=\sqrt{4+16+4}=2\sqrt6,\qquad \|c\|=\sqrt{4+0+9}=\sqrt{13}
```

**Pair $`(a,b)`$:**

```math
a\cdot b=2+8+2=12,\qquad \cos\theta=\frac{12}{\sqrt6\cdot2\sqrt6}=\frac{12}{12}=1\ \Rightarrow\ \theta=0^\circ
```

**Pair $`(a,c)`$:**

```math
a\cdot c=2+0+3=5,\qquad \cos\theta=\frac{5}{\sqrt6\sqrt{13}}=\frac{5}{\sqrt{78}}\approx0.566\ \Rightarrow\ \theta\approx55.5^\circ
```

**Pair $`(b,c)`$:**

```math
b\cdot c=4+0+6=10,\qquad \cos\theta=\frac{10}{2\sqrt6\sqrt{13}}=\frac{5}{\sqrt{78}}\approx0.566\ \Rightarrow\ \theta\approx55.5^\circ
```

**Ordering by increasing angle** (larger cosine means smaller angle on $`[0^\circ,180^\circ]`$):

```math
(a,b)\ (0^\circ)\ <\ (a,c)=(b,c)\ (\approx55.5^\circ)
```

The pairs $`(a,c)`$ and $`(b,c)`$ tie.

**Why the value is $`1`$ for $`a,b`$:** $`b=2a`$, so they have the same direction and orientation. Dividing by $`\|u\|\,\|v\|`$ removes the lengths, so the quotient depends only on direction. The same reason explains why $`(a,c)`$ and $`(b,c)`$ give identical cosines: $`b`$ is just a longer copy of $`a`$.

**Answer:** $`\cos(a,b)=1`$, $`\cos(a,c)=\cos(b,c)=\dfrac{5}{\sqrt{78}}`$; order: $`(a,b)<(a,c)=(b,c)`$.
