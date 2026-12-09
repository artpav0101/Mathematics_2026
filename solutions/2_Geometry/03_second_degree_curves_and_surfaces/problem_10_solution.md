# Exercise 10. Paraboloids

## Question

Compare

```math
z=x^2+y^2
```

and

```math
z=x^2-y^2.
```

For each surface, describe the cross-sections $`x=0`$, $`y=0`$, and $`z=c`$, then make a qualitative sketch.

## Solution

### Surface 1: $`z=x^2+y^2`$

- **$`x=0`$:** $`z=y^2`$, a parabola opening upward.
- **$`y=0`$:** $`z=x^2`$, a parabola opening upward.
- **$`z=c`$:** $`x^2+y^2=c`$.
  - $`c>0`$: a circle of radius $`\sqrt c`$ (growing with $`c`$),
  - $`c=0`$: the single point $`(0,0,0)`$,
  - $`c<0`$: no real points.

All cross-sections by horizontal planes are circles, so the surface is a rotationally symmetric "bowl": a **(circular) elliptic paraboloid**, opening upward with vertex at the origin. Since $`z=x^2+y^2\ge0`$, the surface lies entirely above the plane $`z=0`$.

### Surface 2: $`z=x^2-y^2`$

- **$`x=0`$:** $`z=-y^2`$, a parabola opening **downward**.
- **$`y=0`$:** $`z=x^2`$, a parabola opening **upward**.
- **$`z=c`$:** $`x^2-y^2=c`$.
  - $`c>0`$: a hyperbola with branches opening along the $`x`$-direction (vertices $`(\pm\sqrt c,0)`$),
  - $`c<0`$: a hyperbola with branches opening along the $`y`$-direction (vertices $`(0,\pm\sqrt{-c})`$),
  - $`c=0`$: $`(x-y)(x+y)=0`$, the pair of lines $`y=\pm x`$ (the hyperbolas degenerate and cross).

The surface rises along the $`x`$-direction and falls along the $`y`$-direction: a **saddle** (hyperbolic paraboloid) with the saddle point at the origin.

![Two paraboloids](10.png)

### Comparison

| | $`z=x^2+y^2`$ | $`z=x^2-y^2`$ |
|---|---|---|
| vertical sections | both parabolas open up | one opens up, the other down |
| horizontal sections | circles (only $`c\ge0`$) | hyperbolas for every $`c`$ (lines for $`c=0`$) |
| shape | bowl with a minimum | saddle, no extremum |

The sign in front of $`y^2`$ decides the type: the same signs give closed (elliptic) horizontal sections, opposite signs give hyperbolic ones.
