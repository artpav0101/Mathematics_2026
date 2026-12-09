# Exercise 8. Sphere

## Question

Reduce

```math
x^2+y^2+z^2-4x+2y-6z-2=0
```

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

**Completing the square in each variable:**

```math
x^2-4x=(x-2)^2-4,\qquad y^2+2y=(y+1)^2-1,\qquad z^2-6z=(z-3)^2-9.
```

Substituting:

```math
(x-2)^2+(y+1)^2+(z-3)^2-4-1-9-2=0
```

```math
(x-2)^2+(y+1)^2+(z-3)^2=16.
```

**Center and radius:** $`S=(2,-1,3)`$, $`r=\sqrt{16}=4`$.

**Two points on the sphere.** Move $`4`$ units from the center along coordinate axes:

- $`P_1=(6,-1,3)`$ (move $`+4`$ in $`x`$),
- $`P_2=(2,3,3)`$ (move $`+4`$ in $`y`$).

**Check in the canonical form:**

```math
P_1:\ (6-2)^2+0+0=16\ \checkmark,\qquad P_2:\ 0+(3+1)^2+0=16\ \checkmark
```

**Check in the original equation:**

```math
P_1:\ 36+1+9-24-2-18-2=0\ \checkmark
```

```math
P_2:\ 4+9+9-8+6-18-2=0\ \checkmark
```

**Answer:** $`(x-2)^2+(y+1)^2+(z-3)^2=16`$, center $`(2,-1,3)`$, radius $`4`$.
