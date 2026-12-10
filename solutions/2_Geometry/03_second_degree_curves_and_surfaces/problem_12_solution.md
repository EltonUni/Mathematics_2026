# Exercise 12. Recognizing a Surface from Cross-Sections

## Given & Problem Statement

A certain surface has the following properties:

- The cross-section $z=0$ is a point.
- For $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius.
- Vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Step 1: Mechanism

To recognize a surface from its cross-sections, examine its behavior in horizontal and vertical planes.

We need to find an equation that satisfies all three given conditions.

**1. Horizontal cross-sections**

Set:

$$z=c$$

If the cross-sections are circles, their equation should have the form:

$$x^2+y^2=r^2$$

where $r$ is the radius.

Since the radius increases as $z$ increases, we need an equation in which $r$ increases with $c$.

**2. Cross-section at $z=0$**

At $z=0$, the circle must reduce to a single point.

This means:

$$x^2+y^2=0$$

The only solution is $x=y=0$.

**3. Vertical cross-sections**

Set either $x=0$ or $y=0$.

The resulting equations should describe parabolas.

A suitable choice is:

$$\boxed{z=x^2+y^2}$$

This equation is simple and satisfies all three conditions.

## Step-by-Step Solution

### Step 1.1: Propose the equation

We propose the following equation:

$$\boxed{z=x^2+y^2}$$

This equation describes a surface whose height depends on the sum of the squares of the two horizontal coordinates.

We will verify each of the three given conditions.

### Step 1.2: Verify the cross-section $z=0$

Set:

$$z=0$$

Substitute into the proposed equation:

$$0=x^2+y^2$$

Rearrange:

$$x^2+y^2=0$$

Since both squares are nonnegative, their sum can equal zero only when:

$$x=0,\qquad y=0$$

Therefore, the cross-section consists of exactly one point:

$$\boxed{(0,0,0)}$$

This satisfies the first condition.

### Step 1.3: Verify the horizontal cross-sections $z=c$

Now set:

$$z=c$$

Substitute into the proposed equation:

$$c=x^2+y^2$$

Rearrange:

$$\boxed{x^2+y^2=c}$$

Compare this with the canonical equation of a circle:

$$x^2+y^2=r^2$$

We obtain:

$$r^2=c$$

Therefore, the radius is:

$$\boxed{r=\sqrt{c}}$$

Now examine different values of $c$.

**Case 1: $c>0$**

The equation:

$$x^2+y^2=c$$

describes a circle with radius:

$$r=\sqrt{c}$$

As $c$ increases, the radius also increases.

For example:

- At $z=1$, the radius is $1$.
- At $z=4$, the radius is $2$.
- At $z=9$, the radius is $3$.

**Case 2: $c=0$**

The equation becomes:

$$x^2+y^2=0$$

The only solution is:

$$(0,0,0)$$

The cross-section is a single point.

**Case 3: $c<0$**

The equation requires:

$$x^2+y^2=c$$

This is impossible because the sum of two squares cannot be negative.

Therefore, no real cross-section exists for $c<0$.

All horizontal cross-sections match the second condition.

### Step 1.4: Verify the vertical cross-sections through the $Oz$ axis

Vertical planes containing the $Oz$ axis pass through the origin and are parallel to the $z$-direction.

We can check two important examples.

**Case 1: Cross-section $x=0$**

Set:

$$x=0$$

Substitute into the proposed equation:

$$z=0^2+y^2$$

Simplify:

$$\boxed{z=y^2}$$

This is a parabola in the $yz$-plane.

Its features are:

- Vertex: $(0,0,0)$.
- Axis of symmetry: the $z$-axis.
- Opening direction: positive $z$-direction.

**Case 2: Cross-section $y=0$**

Set:

$$y=0$$

Substitute into the proposed equation:

$$z=x^2+0^2$$

Simplify:

$$\boxed{z=x^2}$$

This is a parabola in the $xz$-plane.

Its features are:

- Vertex: $(0,0,0)$.
- Axis of symmetry: the $z$-axis.
- Opening direction: positive $z$-direction.

**Case 3: Any vertical plane through the $Oz$ axis**

A general vertical plane through the $Oz$ axis can be described by:

$$y=mx$$

where $m$ is a real constant.

Substitute into the proposed equation:

$$z=x^2+(mx)^2$$

Simplify:

$$z=(1+m^2)x^2$$

Since $1+m^2>0$, this is also a parabola.

Therefore, every vertical plane through the $Oz$ axis produces a parabolic cross-section.

This verifies the third condition.

### Step 1.5: Verify a point on the proposed surface

Choose the point:

$$P=(1,1,2)$$

Substitute its coordinates into the proposed equation:

$$z=x^2+y^2$$

$$2=1^2+1^2$$

$$2=1+1$$

$$\boxed{2=2}$$

The point belongs to the proposed surface.

It also lies on the horizontal cross-section $z=2$, whose equation is:

$$x^2+y^2=2$$

Substituting $(1,1)$:

$$1^2+1^2=2$$

The point satisfies both equations.

### Step 1.6: Describe the resulting surface

The proposed surface has the following characteristics:

- Its lowest point is the origin.
- It opens upward along the positive $z$-direction.
- Its horizontal cross-sections are circles.
- The circles become larger as $z$ increases.
- Its vertical cross-sections through the $Oz$ axis are parabolas.

Its shape resembles an upward-opening round bowl with a single vertex at $(0,0,0)$ that widens as $z$ grows:

```text
                    z
                    ^
                    |
              . - ~ ~ ~ - .          <-- wider circular cross-section (z = c > 0)
           .'       |       '.
          (---------+---------)
           '.       |       .'
            \   . - ~ - .   /        <-- smaller circular cross-section
             \ (----+----) /
              \  ' - - '  /
               '.   |   .'           <-- parabolic walls (z = x^2 + y^2)
                 ' .|. '
         -----------+-----------> y
                   / \
                  / (0,0,0)          <-- single vertex point at z = 0
                 v
                x

       Circular paraboloid (single vertex at z = 0, expanding upward)
```

The sketch illustrates the single vertex at the origin $(0,0,0)$ and the circular horizontal cross-sections expanding upward as $z$ increases.

The surface is called an **elliptic paraboloid**, specifically a circular paraboloid.

## Summary Table

| Given Condition | Verification | Result |
|---|---|---|
| Cross-section $z=0$ is a point | $x^2+y^2=0$ | Single point $(0,0,0)$ |
| Horizontal cross-sections $z=c$ for $c>0$ are circles | $x^2+y^2=c$ | Circle with radius $\sqrt{c}$ |
| Radius increases as $z$ increases | $r=\sqrt{c}$ | Radius increases with $c$ |
| Vertical cross-section $x=0$ | $z=y^2$ | Parabola |
| Vertical cross-section $y=0$ | $z=x^2$ | Parabola |
| General vertical plane through $Oz$ | $z=(1+m^2)x^2$ | Parabola |
| Proposed surface | $z=x^2+y^2$ | Elliptic paraboloid |

## Final Answer

A suitable equation for the described surface is:

$$
\boxed{z=x^2+y^2}
$$

**Key results:**

- **Surface type:** Elliptic paraboloid (circular paraboloid).
- **Vertex:** $(0,0,0)$.
- **Opening direction:** Positive $z$-direction.
- **Cross-section at $z=0$:** Single point $(0,0,0)$.
- **Horizontal cross-sections:** Circles with radius $r=\sqrt{c}$ for $c>0$.
- **Vertical cross-sections through the $Oz$ axis:** Parabolas.

All three given conditions are satisfied.

The essential idea is that the equation $z=x^2+y^2$ produces expanding circular horizontal cross-sections and parabolic vertical cross-sections, which together determine the bowl-shaped surface.