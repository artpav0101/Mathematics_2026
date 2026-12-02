# Exercise 9. Cross Product as a Perpendicular Direction

## Question

For $`u=(1,2,0)`$ and $`v=(0,1,3)`$ compute $`u\times v`$. Use dot products to check perpendicularity to both vectors, compute $`v\times u`$, and compare the results.

## Solution

**Mechanism:**

```math
u\times v=(u_2v_3-u_3v_2,\ u_3v_1-u_1v_3,\ u_1v_2-u_2v_1)
```

```math
u\times v=(2\cdot3-0\cdot1,\ 0\cdot0-1\cdot3,\ 1\cdot1-2\cdot0)=(6,-3,1)
```

**Check of perpendicularity:**

```math
(u\times v)\cdot u=6\cdot1+(-3)\cdot2+1\cdot0=0 \checkmark
```

```math
(u\times v)\cdot v=6\cdot0+(-3)\cdot1+1\cdot3=0 \checkmark
```

**Reversed order:**

```math
v\times u=(1\cdot0-3\cdot2,\ 3\cdot1-0\cdot0,\ 0\cdot2-1\cdot1)=(-6,3,-1)=-(u\times v)
```

**Comparison:** the two results have the same length but opposite orientation, i.e. $`v\times u=-\,u\times v`$ (anticommutativity). Both are perpendicular to the plane spanned by $`u`$ and $`v`$; swapping the order flips the direction given by the right-hand rule.

**Answer:** $`u\times v=(6,-3,1)`$, $`v\times u=(-6,3,-1)`$.
