# Exercise 3. Vector Normalization

## Question

For $`v=(3,4)`$ find a unit vector $`e`$ with the same direction and orientation. Check that $`\|e\|=1`$, reconstruct $`v`$ in the form $`v=\|v\|e`$, and explain what changes during normalization and what remains unchanged.

## Solution

**Mechanism:** divide a nonzero vector by its length, $`e=\dfrac{v}{\|v\|}`$.

```math
\|v\|=\sqrt{3^2+4^2}=5,\qquad e=\frac{1}{5}(3,4)=\left(\tfrac35,\tfrac45\right)
```

**Check of length:**

```math
\|e\|=\sqrt{\tfrac{9}{25}+\tfrac{16}{25}}=\sqrt{1}=1 \checkmark
```

**Reconstruction:**

```math
\|v\|\,e=5\left(\tfrac35,\tfrac45\right)=(3,4)=v \checkmark
```

**What changes / what stays:** normalization divides by the *positive* number $`5`$, so the length changes (from $`5`$ to $`1`$), while the direction and orientation are unchanged. The vector is only rescaled along the same ray. Thus $`v`$ splits into a length ($`\|v\|`$) and a direction ($`e`$).

**Answer:** $`e=\left(\tfrac35,\tfrac45\right)`$.
