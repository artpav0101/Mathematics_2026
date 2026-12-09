# Exercise 6. Shifted Ellipse

## Question

Reduce

```math
4x^2+9y^2-16x+18y-11=0
```

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

**Completing the square.** Group the terms and move the constant to the right:

```math
4(x^2-4x)+9(y^2+2y)=11.
```

Complete the squares inside the brackets. Note that adding $`4`$ inside the first bracket adds $`4\cdot4=16`$, and adding $`1`$ inside the second adds $`9\cdot1=9`$ to the left-hand side, so the same amounts go to the right:

```math
4(x^2-4x+4)+9(y^2+2y+1)=11+16+9
```

```math
4(x-2)^2+9(y+1)^2=36.
```

Divide by $`36`$:

```math
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
```

**Center and semiaxes.** Center $`S=(2,-1)`$ (the coordinate system is shifted by $`(2,-1)`$). Semiaxes: $`a=3`$ along $`x`$ and $`b=2`$ along $`y`$.

**Check with the center.** Substitute $`(2,-1)`$ into the original left-hand side:

```math
4\cdot4+9\cdot1-16\cdot2+18\cdot(-1)-11=16+9-32-18-11=-36.
```

In the completed-square form, the left-hand side equals $`4(x-2)^2+9(y+1)^2-36`$. At the center both squares vanish, so its value is exactly $`-36`$ $`\checkmark`$. The value $`-36`$ is negative, which agrees with the center lying inside the ellipse (inside, the expression $`4(x-2)^2+9(y+1)^2`$ is smaller than $`36`$).

![Shifted ellipse](images/ex06.png)

**Answer:** $`\dfrac{(x-2)^2}{9}+\dfrac{(y+1)^2}{4}=1`$, center $`(2,-1)`$, semiaxes $`3`$ and $`2`$.
