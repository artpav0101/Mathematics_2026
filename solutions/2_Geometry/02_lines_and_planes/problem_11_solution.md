# Exercise 11. Decomposition into Parallel and Perpendicular Components

## Question

Decompose $`u=(3,4)`$ into components parallel and perpendicular to $`v=(1,2)`$. Check

```math
u=u_{\parallel}+u_{\perp},\qquad u_{\perp}\cdot v=0.
```

Explain why these are two independent checks of correctness.

## Solution

**Parallel component (projection):**

```math
u\cdot v=3+8=11,\qquad v\cdot v=1+4=5
```

```math
u_\parallel=\frac{11}{5}(1,2)=\left(\tfrac{11}{5},\tfrac{22}{5}\right)
```

**Perpendicular component:**

```math
u_\perp=u-u_\parallel=\left(3-\tfrac{11}{5},\ 4-\tfrac{22}{5}\right)=\left(\tfrac45,-\tfrac25\right)
```

**Check 1 (sum):**

```math
u_\parallel+u_\perp=\left(\tfrac{11}{5}+\tfrac45,\ \tfrac{22}{5}-\tfrac25\right)=(3,4)=u \checkmark
```

**Check 2 (perpendicularity):**

```math
u_\perp\cdot v=\tfrac45\cdot1+\left(-\tfrac25\right)\cdot2=\tfrac45-\tfrac45=0 \checkmark
```

**Why the checks are independent:** $`u_\perp`$ was *defined* as $`u-u_\parallel`$, so check 1 is guaranteed by construction and only detects an arithmetic slip in the final addition. Check 2 tests a different property, namely that $`u_\parallel`$ really is the correct projection. If the projection coefficient were wrong, the sum would still equal $`u`$, but $`u_\perp\cdot v`$ would not be $`0`$. Only the pair of conditions determines the decomposition uniquely.

**Answer:** $`u_\parallel=\left(\tfrac{11}{5},\tfrac{22}{5}\right)`$, $`u_\perp=\left(\tfrac45,-\tfrac25\right)`$.
