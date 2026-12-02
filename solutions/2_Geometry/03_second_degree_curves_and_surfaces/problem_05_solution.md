# Exercise 5. Hyperbola and Asymptotes

## Question

For

```math
\frac{x^2}{16}-\frac{y^2}{9}=1,
```

find the intercepts with the $`x`$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

**Parameters.** $`a^2=16`$, $`b^2=9`$, so $`a=4`$, $`b=3`$.

**Intercepts with the $`x`$-axis** ($`y=0`$):

```math
\frac{x^2}{16}=1\ \Longrightarrow\ x=\pm4,
```

the vertices $`(\pm4,0)`$. There are no intercepts with the $`y`$-axis: for $`x=0`$ we would need $`-\dfrac{y^2}{9}=1`$, which is impossible.

**Asymptotes.** Replace the right-hand side $`1`$ by $`0`$:

```math
\frac{x^2}{16}-\frac{y^2}{9}=0\ \Longleftrightarrow\ y=\pm\frac34\,x.
```

(Foci, as extra information: $`c^2=a^2+b^2=25`$, so $`(\pm5,0)`$.)

![Hyperbola x^2/16 - y^2/9 = 1 with asymptotes](5.png)

**Why the asymptotes describe the far behavior.** Solving for $`y`$ on the branch:

```math
y=\pm\frac34\,x\sqrt{1-\frac{16}{x^2}}.
```

For large $`|x|`$ the term $`\dfrac{16}{x^2}`$ tends to $`0`$, so the square root tends to $`1`$ and $`y\approx\pm\dfrac34x`$. In other words, the constant $`1`$ on the right-hand side of the equation becomes negligible compared with the huge values of $`\dfrac{x^2}{16}`$ and $`\dfrac{y^2}{9}`$, and the curve behaves like the equation with $`0`$ on the right, which is exactly the pair of lines $`y=\pm\tfrac34x`$. The branches approach these lines arbitrarily closely without ever touching them.

**Answer:** vertices $`(\pm4,0)`$, no $`y`$-intercepts, asymptotes $`y=\pm\dfrac34x`$.
