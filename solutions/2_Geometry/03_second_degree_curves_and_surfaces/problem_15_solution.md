# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

```math
4x^2+9y^2-8x+36y+4=0,
```

```math
4x^2+y^2=z^2.
```

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $`z=c`$ and the cross-sections by the planes $`x=0`$ and $`y=0`$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

### Part 1: $`4x^2+9y^2-8x+36y+4=0`$

**Completing the squares:**

```math
4(x^2-2x)+9(y^2+4y)=-4.
```

Adding $`4\cdot1=4`$ and $`9\cdot4=36`$ to both sides:

```math
4(x-1)^2+9(y+2)^2=-4+4+36=36.
```

Dividing by $`36`$:

```math
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.
```

**Recognition and features.** Two squares with a plus sign and different denominators: an **ellipse**.

- center $`(1,-2)`$,
- semiaxes $`a=3`$ (along $`x`$) and $`b=2`$ (along $`y`$),
- vertices $`(4,-2)`$, $`(-2,-2)`$, $`(1,0)`$, $`(1,-4)`$,
- foci $`(1\pm\sqrt5,-2)`$, since $`c^2=a^2-b^2=5`$.

**Check** (vertex $`(4,-2)`$ in the original equation):

```math
4\cdot16+9\cdot4-8\cdot4+36\cdot(-2)+4=64+36-32-72+4=0\ \checkmark
```

### Part 2: $`4x^2+y^2=z^2`$

**Cross-sections $`z=c`$:**

```math
4x^2+y^2=c^2.
```

- $`c=0`$: $`4x^2+y^2=0`$ forces $`x=y=0`$, a single point (the origin).
- $`c\ne0`$: dividing by $`c^2`$,

```math
\frac{x^2}{(c/2)^2}+\frac{y^2}{c^2}=1,
```

an **ellipse** with semiaxes $`\dfrac{|c|}{2}`$ along $`x`$ and $`|c|`$ along $`y`$. Note the different scales: along $`y`$ the section is twice as wide as along $`x`$ (because $`x`$ enters with the factor $`4=2^2`$, so $`x`$ is "twice as expensive"). The ratio of the semiaxes is always $`1:2`$, so all sections are similar ellipses, and their size grows linearly with $`|c|`$. Sections at $`z=c`$ and $`z=-c`$ coincide in shape.

**Cross-section $`x=0`$:** $`y^2=z^2`$, i.e. $`z=\pm y`$, two lines through the origin with slope $`1`$.

**Cross-section $`y=0`$:** $`4x^2=z^2`$, i.e. $`z=\pm2x`$, two lines through the origin, steeper in the sense that $`x`$ reaches only $`|z|/2`$ (consistent with the semiaxis $`|c|/2`$ along $`x`$).

**Identification.** Sections by horizontal planes are similar ellipses growing linearly with $`|z|`$ from a single point at $`z=0`$, and the vertical sections through the $`z`$-axis are pairs of straight lines through that point. This is a double **elliptic cone** with vertex at the origin and axis $`Oz`$. It differs from the circular cone $`x^2+y^2=z^2`$ only in that the circles have been replaced by ellipses with semiaxis ratio $`1:2`$. Check of a point: $`(1,0,2)`$: $`4+0=4`$ $`\checkmark`$; $`(0,3,3)`$: $`9=9`$ $`\checkmark`$.

![Ellipse and elliptic cone](15.png)

(In the right panel the red lines are the section $`y=0`$, the green lines are the section $`x=0`$.)

**Answer:** part 1: ellipse $`\dfrac{(x-1)^2}{9}+\dfrac{(y+2)^2}{4}=1`$, center $`(1,-2)`$, semiaxes $`3`$ and $`2`$; part 2: an elliptic cone with vertex at the origin and axis $`Oz`$.
