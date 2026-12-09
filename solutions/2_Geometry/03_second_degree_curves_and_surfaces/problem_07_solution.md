# Exercise 7. Classifying a Second-Degree Equation

## Question

Determine the type of object described by:

1. $`4x^2+9y^2=36`$,
2. $`x^2-y^2=1`$,
3. $`x^2-4y=0`$,
4. $`x^2+y^2+1=0`$.

In the last case, explain why there are no real points.

## Solution

**1. $`4x^2+9y^2=36`$.** Divide by $`36`$:

```math
\frac{x^2}{9}+\frac{y^2}{4}=1.
```

Both squares have a plus sign and different denominators, so this is an **ellipse** with center $`(0,0)`$ and semiaxes $`3`$ (along $`x`$) and $`2`$ (along $`y`$).

**2. $`x^2-y^2=1`$.** The squares have opposite signs, so this is a **hyperbola**, here with $`a=b=1`$ (a rectangular hyperbola). Vertices $`(\pm1,0)`$, asymptotes $`y=\pm x`$ (which are perpendicular to each other).

**3. $`x^2-4y=0`$.** Only $`x`$ is squared and $`y`$ appears linearly, so this is a **parabola**:

```math
x^2=4y\quad(4p=4,\ p=1).
```

Vertex $`(0,0)`$, axis: the $`y`$-axis, opens upward, focus $`(0,1)`$, directrix $`y=-1`$.

**4. $`x^2+y^2+1=0`$.** Rewrite it as $`x^2+y^2=-1`$. For real $`x,y`$ the left-hand side is a sum of squares, hence $`x^2+y^2\ge0`$, while the right-hand side is $`-1<0`$. Equivalently, $`x^2+y^2+1\ge1>0`$ for all real $`x,y`$, so it can never equal $`0`$. The solution set is **empty**: there are no real points (it is an "imaginary circle" of radius $`i`$).

**Answer:** ellipse; hyperbola; parabola; empty set (no real points).
