# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

A certain surface has the following properties:

- the cross-section $`z=0`$ is a point,
- for $`z>0`$, the cross-sections $`z=\mathrm{const}`$ are circles with increasing radius,
- vertical cross-sections through the $`Oz`$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

**Proposal:**

```math
z=x^2+y^2.
```

**Justification.**

1. **Section $`z=0`$:** $`x^2+y^2=0`$ holds only for $`x=y=0`$, so the section is the single point $`(0,0,0)`$ $`\checkmark`$.
2. **Sections $`z=c>0`$:** $`x^2+y^2=c`$ is a circle of radius $`\sqrt c`$, which increases with $`c`$ $`\checkmark`$. (For $`c<0`$ there are no points, which the conditions do not forbid.)
3. **Vertical sections through the $`z`$-axis.** Such a plane is $`y=mx`$ (or $`x=0`$). On it:

```math
z=x^2+(mx)^2=(1+m^2)\,x^2,
```

a parabola (for $`x=0`$ it is $`z=y^2`$) $`\checkmark`$.

**How the equation was found.** Circles about the $`z`$-axis mean that $`x`$ and $`y`$ enter only through $`x^2+y^2`$, so the equation has the form $`z=f(x^2+y^2)`$. A point at $`z=0`$ and radius growing with $`z`$ requires $`f(0)=0`$ and $`f`$ increasing; parabolic vertical sections require $`f(s)=\alpha s`$ with $`s=x^2+y^2`$ (then $`z=\alpha r^2`$ with $`r`$ the distance from the axis). The simplest choice is $`\alpha=1`$. (Any $`\alpha>0`$ works, for example $`z=2(x^2+y^2)`$.)

**Why not a cone.** The cone $`z^2=x^2+y^2`$ also has a point at $`z=0`$ and circles of increasing radius, but its vertical sections through the axis are pairs of straight lines, not parabolas. The third condition rules it out.

**Answer:** $`z=x^2+y^2`$, a circular paraboloid.

![Circular paraboloid](12.png)
