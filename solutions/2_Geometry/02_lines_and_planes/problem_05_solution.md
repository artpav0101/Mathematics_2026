# Exercise 5. Angle Between Vectors

## Question

Given $`u=(1,1,0)`$ and $`v=(1,0,1)`$:

1. Use the sign of $`u\cdot v`$ to predict the type of angle.
2. Compute the angle.
3. Compare the result with the prediction.

## Solution

**1. Prediction.** $`u\cdot v=1\cdot1+1\cdot0+0\cdot1=1>0`$. A positive dot product means $`\cos\theta>0`$, so the angle is **acute** ($`0^\circ<\theta<90^\circ`$).

**2. Computation.** Use $`\cos\theta=\dfrac{u\cdot v}{\|u\|\,\|v\|}`$.

```math
\|u\|=\sqrt{1+1+0}=\sqrt2,\qquad \|v\|=\sqrt{1+0+1}=\sqrt2
```

```math
\cos\theta=\frac{1}{\sqrt2\cdot\sqrt2}=\frac12\ \Rightarrow\ \theta=\arccos\tfrac12=60^\circ=\frac{\pi}{3}
```

**3. Comparison.** $`60^\circ`$ is acute, consistent with the prediction from the positive sign.

**Answer:** $`\theta=60^\circ`$.
