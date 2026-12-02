# Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing

```math
(x,y,z)=(1,0,2)+t(1,1,-1)
```

and the point $`P=(0,2,1)`$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

**Two independent directions in the plane.** Let $`A=(1,0,2)`$ be the base point of the line.

```math
v=(1,1,-1),\qquad \overrightarrow{AP}=(0-1,\,2-0,\,1-2)=(-1,2,-1).
```

They are not proportional, so they span a unique plane (and $`P`$ is not on the line).

**Normal vector:**

```math
n=v\times\overrightarrow{AP}
=\big(1\cdot(-1)-(-1)\cdot2,\ (-1)(-1)-1\cdot(-1),\ 1\cdot2-1\cdot(-1)\big)=(1,2,3).
```

**Equation** (through $`A`$):

```math
(x-1)+2y+3(z-2)=0\ \Longrightarrow\ x+2y+3z=7.
```

**Check of the point $`P`$:** $`0+4+3=7`$ $`\checkmark`$.

**Check of the whole line.** A general point is $`(1+t,\ t,\ 2-t)`$:

```math
(1+t)+2t+3(2-t)=1+t+2t+6-3t=7\quad\text{for all }t\ \checkmark
```

(Equivalently, $`v\cdot n=1+2-3=0`$ and $`A`$ is in the plane.)

**Answer:** $`x+2y+3z=7`$.
