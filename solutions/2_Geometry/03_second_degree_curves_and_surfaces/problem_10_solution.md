# Exercise 10. Paraboloids

## Given & Problem Statement

Compare

$$z=x^2+y^2$$

and

$$z=x^2-y^2$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Step 1: Mechanism

To understand a surface in three-dimensional space, examine its cross-sections by fixing one coordinate at a time.

There are three important types of cross-sections in this exercise:

1. **Cross-section $x=0$:** Set $x$ equal to zero. This gives a curve in the $yz$-plane.
2. **Cross-section $y=0$:** Set $y$ equal to zero. This gives a curve in the $xz$-plane.
3. **Cross-section $z=c$:** Set $z$ equal to a constant. This gives a curve in a horizontal plane.

By examining these cross-sections, we can understand the shape of each surface.

The important difference is the sign between the squared terms:

- When both squared terms have positive signs, the surface curves upward in every horizontal direction.
- When one squared term is subtracted from the other, the surface curves upward in one direction and downward in the other.

## Step-by-Step Solution

### 1. Surface: $z=x^2+y^2$

### Step 1.1: Cross-section $x=0$

Set:

$$x=0$$

Substitute into the original equation:

$$z=0^2+y^2$$

Simplify:

$$\boxed{z=y^2}$$

This is a parabola in the $yz$-plane.

Its features are:

- Vertex: $(0,0,0)$.
- Axis of symmetry: the $z$-axis.
- Opening direction: positive $z$-direction.

The parabola opens upward.

### Step 1.2: Cross-section $y=0$

Set:

$$y=0$$

Substitute into the original equation:

$$z=x^2+0^2$$

Simplify:

$$\boxed{z=x^2}$$

This is a parabola in the $xz$-plane.

Its features are:

- Vertex: $(0,0,0)$.
- Axis of symmetry: the $z$-axis.
- Opening direction: positive $z$-direction.

This parabola also opens upward.

**Observation:** Both vertical cross-sections are upward-opening parabolas.

### Step 1.3: Cross-section $z=c$

Set:

$$z=c$$

Substitute into the original equation:

$$c=x^2+y^2$$

Therefore:

$$\boxed{x^2+y^2=c}$$

Now examine different values of $c$.

**Case 1: $c>0$**

The equation

$$x^2+y^2=c$$

describes a circle centered at $(0,0)$ in the horizontal plane $z=c$.

Its radius is:

$$\boxed{r=\sqrt{c}}$$

As $c$ increases, the radius of the circle increases.

**Case 2: $c=0$**

The equation becomes:

$$x^2+y^2=0$$

The only solution is:

$$x=0,\qquad y=0$$

The cross-section is a single point:

$$\boxed{(0,0,0)}$$

**Case 3: $c<0$**

The equation requires:

$$x^2+y^2=c$$

However, the left-hand side is always nonnegative, so it cannot equal a negative number.

Therefore, no real cross-section exists for $c<0$.

### Step 1.4: Make a qualitative sketch

The surface has:

- An upward-opening shape.
- A single vertex at the origin.
- Circular horizontal cross-sections whose radius $r = \sqrt{c}$ grows with height $z = c$.
- Upward-opening parabolas in both vertical coordinate planes.

Its shape resembles a smooth, round bowl resting at $(0,0,0)$:

```text
                    z
                    ^
                    |
              . - ~ ~ ~ - .          <-- upper circular rim (z = c > 0)
           .'       |       '.
          (---------+---------)
           '.       |       .'
            \   . - ~ - .   /        <-- smaller circular cross-section
             \ (----+----) /
              \  ' - - '  /
               '.   |   .'           <-- parabolic walls (z = x^2 and z = y^2)
                 ' .|. '
         -----------+-----------> y
                   / \
                  / (0,0,0)          <-- vertex at origin
                 v
                x

       Circular paraboloid (upward-opening round bowl)
```

**Identification:** This surface is an elliptic paraboloid, specifically a circular paraboloid because its horizontal cross-sections are circles.

---

### 2. Surface: $z=x^2-y^2$

### Step 2.1: Cross-section $x=0$

Set:

$$x=0$$

Substitute into the original equation:

$$z=0^2-y^2$$

Simplify:

$$\boxed{z=-y^2}$$

This is a parabola in the $yz$-plane.

Its features are:

- Vertex: $(0,0,0)$.
- Axis of symmetry: the $z$-axis.
- Opening direction: negative $z$-direction.

Unlike the previous surface, this parabola opens downward.

### Step 2.2: Cross-section $y=0$

Set:

$$y=0$$

Substitute into the original equation:

$$z=x^2-0^2$$

Simplify:

$$\boxed{z=x^2}$$

This is a parabola in the $xz$-plane.

Its features are:

- Vertex: $(0,0,0)$.
- Axis of symmetry: the $z$-axis.
- Opening direction: positive $z$-direction.

This parabola opens upward.

**Observation:** The two vertical cross-sections open in opposite directions.

This is the most important difference between the two surfaces.

### Step 2.3: Cross-section $z=c$

Set:

$$z=c$$

Substitute into the original equation:

$$c=x^2-y^2$$

Therefore:

$$\boxed{x^2-y^2=c}$$

Now examine three cases.

**Case 1: $c>0$**

The equation is:

$$x^2-y^2=c$$

Divide both sides by $c$:

$$\boxed{\frac{x^2}{c}-\frac{y^2}{c}=1}$$

This describes a hyperbola opening in the positive and negative $x$-directions.

Its vertices in the horizontal plane are:

$$(\sqrt{c},0,c)$$

$$(-\sqrt{c},0,c)$$

**Case 2: $c<0$**

The equation is:

$$x^2-y^2=c$$

Multiply by $-1$:

$$y^2-x^2=-c$$

Divide by $-c$, which is positive:

$$\boxed{\frac{y^2}{-c}-\frac{x^2}{-c}=1}$$

This describes a hyperbola opening in the positive and negative $y$-directions.

Its vertices in the horizontal plane are:

$$(0,\sqrt{-c},c)$$

$$(0,-\sqrt{-c},c)$$

**Case 3: $c=0$**

The equation becomes:

$$x^2-y^2=0$$

Factor the difference of squares:

$$(x-y)(x+y)=0$$

Therefore:

$$x-y=0$$

or

$$x+y=0$$

The two equations give:

$$\boxed{y=x\quad\text{and}\quad y=-x}$$

Thus, the cross-section consists of two intersecting straight lines in the plane $z=0$.

### Step 2.4: Make a qualitative sketch

The surface curves upward along the $x$-axis and downward along the $y$-axis.

Its important features are:

- Saddle point: $(0,0,0)$.
- Along the $x$-axis: an upward-opening parabola ($z = x^2$).
- Along the $y$-axis: a downward-opening parabola ($z = -y^2$).
- Horizontal cross-sections: hyperbolas, except at $z=0$, where they become two intersecting lines.

The surface resembles a saddle curving up front-to-back along $x$ and arching down left-to-right along $y$:

```text
                       z
                       ^
        upward wing    |    upward wing (z = x^2 > 0 along +/-x)
         . '           |           ' .
        /   '.         |         .'   \
       |      '.   . - ~ - .   .'      |
       |        '~'    |    '~'        |
       |        /   (0,0,0)   \        |   <-- saddle point at origin
        \      /    .' | '.    \      /
         ' .  /   .'   |   '.   \  . '
             /  .'     |     '.  \
            v  /       |       \  v
           x  '        |        '  y
         downward arch (z = -y^2 < 0 along +/-y)

       Hyperbolic paraboloid (saddle surface with opposite curvatures)
```

The sketch is qualitative: it emphasizes the opposite curvature in the two coordinate directions—rising into two upward wings along the $x$-direction while arching downward on both sides along the $y$-direction.

**Identification:** This surface is a hyperbolic paraboloid.

---

### Step 3: Compare the two surfaces

Now compare the results obtained from their cross-sections.

**First surface:**

$$
z=x^2+y^2
$$

Both vertical cross-sections open upward:

$$
x=0:\quad z=y^2
$$

$$
y=0:\quad z=x^2
$$

Its horizontal cross-sections are circles for $c>0$.

Therefore, the surface rises in every horizontal direction from the origin.

**Second surface:**

$$
z=x^2-y^2
$$

The vertical cross-sections open in opposite directions:

$$
x=0:\quad z=-y^2
$$

$$
y=0:\quad z=x^2
$$

Its horizontal cross-sections are hyperbolas for $c\neq0$, and intersecting lines for $c=0$.

Therefore, the surface rises along the $x$-direction and falls along the $y$-direction.

### Step 3.1: Verify points on both surfaces

**First surface:**

Choose the point:

$$
P_1=(1,1,2)
$$

Substitute into the equation:

$$
z=x^2+y^2
$$

$$
2=1^2+1^2
$$

$$
\boxed{2=2}
$$

The point belongs to the first surface.

**Second surface:**

Choose the point:

$$
P_2=(1,1,0)
$$

Substitute into the equation:

$$
z=x^2-y^2
$$

$$
0=1^2-1^2
$$

$$
\boxed{0=0}
$$

The point belongs to the second surface.

## Summary Table

| Feature | First Surface | Second Surface |
|---|---|---|
| Equation | $z=x^2+y^2$ | $z=x^2-y^2$ |
| Cross-section $x=0$ | $z=y^2$ | $z=-y^2$ |
| Cross-section $y=0$ | $z=x^2$ | $z=x^2$ |
| Cross-section $z=c$ | $x^2+y^2=c$ | $x^2-y^2=c$ |
| Horizontal sections for $c>0$ | Circles | Hyperbolas opening along $x$ |
| Horizontal sections for $c<0$ | No real points | Hyperbolas opening along $y$ |
| Horizontal section for $c=0$ | Single point | Two intersecting lines |
| Shape | Bowl | Saddle |
| Vertex / central point | $(0,0,0)$ | $(0,0,0)$ |
| Surface type | Elliptic paraboloid | Hyperbolic paraboloid |

## Final Answer

**First surface:**

$$
\boxed{z=x^2+y^2}
$$

- Cross-section $x=0$: $z=y^2$, an upward-opening parabola.
- Cross-section $y=0$: $z=x^2$, an upward-opening parabola.
- Cross-section $z=c$: $x^2+y^2=c$, circles for $c>0$, a point for $c=0$, and no real points for $c<0$.
- Shape: Bowl.
- Classification: Elliptic paraboloid.

**Second surface:**

$$
\boxed{z=x^2-y^2}
$$

- Cross-section $x=0$: $z=-y^2$, a downward-opening parabola.
- Cross-section $y=0$: $z=x^2$, an upward-opening parabola.
- Cross-section $z=c$: $x^2-y^2=c$, hyperbolas for $c\neq0$ and two intersecting lines for $c=0$.
- Shape: Saddle.
- Classification: Hyperbolic paraboloid.

**Key points to remember:**

- Two positive squared terms produce a bowl-shaped surface.
- Opposite signs produce a saddle-shaped surface.
- Circular horizontal cross-sections indicate the first surface.
- Hyperbolic horizontal cross-sections indicate the second surface.
- The vertical cross-sections reveal whether the surface curves in the same or opposite directions.

The essential difference is that the first surface curves upward in every horizontal direction, while the second curves upward in one direction and downward in the other.