# Exercise 15. Recognition and Sketch Without a Given Name

## Given & Problem Statement

Consider the two equations:

$$4x^2+9y^2-8x+36y+4=0$$

$$4x^2+y^2=z^2$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Step 1: Mechanism

This exercise combines two important techniques.

**Part 1: Reducing a second-degree equation to canonical form**

For an equation containing squared and linear terms, use completing the square.

For example:

$$x^2+bx=(x+\frac{b}{2})^2-\frac{b^2}{4}$$

After completing the square, compare the result with the canonical equation of an ellipse:

$$\frac{(x-a)^2}{A^2}+\frac{(y-b)^2}{B^2}=1$$

This allows us to identify:

- The center.
- The semiaxis lengths.
- The vertices and co-vertices.
- The foci.
- The orientation of the ellipse.

**Part 2: Recognizing a surface from cross-sections**

For a three-dimensional equation, substitute constant values into one coordinate at a time.

- Set $z=c$ to examine horizontal cross-sections.
- Set $x=0$ to examine the cross-section in the $yz$-plane.
- Set $y=0$ to examine the cross-section in the $xz$-plane.

Pay attention to the coefficients of the squared terms because they determine the relative dimensions along the coordinate axes.

## Part 1. First Equation: $4x^2+9y^2-8x+36y+4=0$

### Step 1.1: Group the variables

Start with the given equation:

$$4x^2+9y^2-8x+36y+4=0$$

Group the terms containing the same variable:

$$4(x^2-2x)+9(y^2+4y)+4=0$$

We will complete the square separately for $x$ and $y$.

### Step 1.2: Complete the square for $x$

Consider:

$$x^2-2x$$

Take half of the coefficient of $x$ and square it:

$$\left(\frac{-2}{2}\right)^2=1$$

Therefore:

$$x^2-2x=(x-1)^2-1$$

### Step 1.3: Complete the square for $y$

Consider:

$$y^2+4y$$

Take half of the coefficient of $y$ and square it:

$$\left(\frac{4}{2}\right)^2=4$$

Therefore:

$$y^2+4y=(y+2)^2-4$$

### Step 1.4: Substitute the completed squares

Substitute both expressions into the original equation:

$$4[(x-1)^2-1]+9[(y+2)^2-4]+4=0$$

Expand:

$$4(x-1)^2-4+9(y+2)^2-36+4=0$$

Combine the constants:

$$4(x-1)^2+9(y+2)^2-36=0$$

Move the constant to the right-hand side:

$$\boxed{4(x-1)^2+9(y+2)^2=36}$$

### Step 1.5: Reduce to canonical form

Divide the entire equation by $36$:

$$\frac{4(x-1)^2}{36}+ \frac{9(y+2)^2}{36}=1$$

Simplify:

$$\boxed{ \frac{(x-1)^2}{9}+ \frac{(y+2)^2}{4}=1 }$$

This is the canonical equation of an ellipse.

### Step 1.6: Find the center and semiaxis lengths

Compare the equation with the canonical ellipse equation:

$$\frac{(x-a)^2}{A^2}+ \frac{(y-b)^2}{B^2}=1$$

We obtain:

$$a=1,\qquad b=-2$$

Therefore, the center is:

$$\boxed{C=(1,-2)}$$

The squared semiaxis lengths are:

$$A^2=9,\qquad B^2=4$$

Taking the square roots:

$$A=3,\qquad B=2$$

Therefore:

- Semimajor axis: $3$.
- Semiminor axis: $2$.

Since $3>2$, the major axis is horizontal, parallel to the $x$-axis.

### Step 1.7: Find the vertices

The major axis extends horizontally from the center.

The vertices are located $3$ units to the left and right of the center.

Their coordinates are:

$$V_1=(1-3,-2)$$

$$\boxed{V_1=(-2,-2)}$$

The second vertex is:

$$V_2=(1+3,-2)$$

$$\boxed{V_2=(4,-2)}$$

### Step 1.8: Find the co-vertices

The minor axis extends vertically from the center.

The co-vertices are located $2$ units above and below the center.

The upper co-vertex is:

$$B_1=(1,-2+2)$$

$$\boxed{B_1=(1,0)}$$

The lower co-vertex is:

$$B_2=(1,-2-2)$$

$$\boxed{B_2=(1,-4)}$$

### Step 1.9: Find the foci

For an ellipse with a horizontal major axis:

$$c^2=A^2-B^2$$

Substitute the semiaxis lengths:

$$c^2=9-4$$

$$c^2=5$$

Therefore:

$$c=\sqrt{5}$$

The foci lie along the horizontal major axis.

Their coordinates are:

$$F_1=(1-\sqrt{5},-2)$$

$$F_2=(1+\sqrt{5},-2)$$

Thus:

$$\boxed{F_{1,2}=(1\pm\sqrt{5},-2)}$$

The eccentricity is:

$$e=\frac{c}{A}$$

$$\boxed{e=\frac{\sqrt{5}}{3}}$$

### Step 1.10: Find the coordinate-axis intercepts

Although the center is shifted, we can also determine where the ellipse intersects the coordinate axes.

**Intersection with the $x$-axis**

Set:

$$y=0$$

Substitute into the canonical equation:

$$\frac{(x-1)^2}{9}+\frac{(0+2)^2}{4}=1$$

Simplify:

$$\frac{(x-1)^2}{9}+1=1$$

$$(x-1)^2=0$$

Therefore:

$$\boxed{(1,0)}$$

The ellipse touches the $x$-axis at one point.

**Intersection with the $y$-axis**

Set:

$$x=0$$

Substitute:

$$\frac{(0-1)^2}{9}+ \frac{(y+2)^2}{4}=1$$

Simplify:

$$\frac{1}{9}+\frac{(y+2)^2}{4}=1$$

$$\frac{(y+2)^2}{4}=\frac{8}{9}$$

Multiply by $4$:

$$(y+2)^2=\frac{32}{9}$$

Take the square root:

$$y+2=\pm\frac{4\sqrt{2}}{3}$$

Therefore:

$$\boxed{y=-2\pm\frac{4\sqrt{2}}{3}}$$

The two intersections with the $y$-axis are:

$$\boxed{ \left(0,-2+\frac{4\sqrt{2}}{3}\right) }$$

and

$$\boxed{ \left(0,-2-\frac{4\sqrt{2}}{3}\right) }$$

### Step 1.11: Verify the canonical equation

Choose the vertex:

$$V_2=(4,-2)$$

Substitute into the canonical equation:

$$\frac{(4-1)^2}{9}+ \frac{(-2+2)^2}{4}=1$$

$$\frac{9}{9}+0=1$$

$$\boxed{1=1}$$

Now verify the same point in the original equation:

$$4(4)^2+9(-2)^2-8(4)+36(-2)+4=0$$

Simplify:

$$64+36-32-72+4=0$$

$$\boxed{0=0}$$

The point satisfies both equations.

### Step 1.12: Make a qualitative sketch

The ellipse has:

- Center at $(1,-2)$.
- Horizontal major axis with length $6$.
- Vertical minor axis with length $4$.
- Vertices at $(-2,-2)$ and $(4,-2)$.
- Co-vertices at $(1,0)$ and $(1,-4)$.

```text
                    y
                    |
                    |
                    B1 (1,0)
                       *
                     /   \
                   /       \
                  /         \
                 /           \
  (-2,-2) ------*---- C ------*------ (4,-2)
                 \           /       x-axis direction
                  \         /
                   \       /
                     \   /
                       *
                    B2 (1,-4)
                    |
                    |
```

The sketch shows a horizontally stretched ellipse shifted to the right and downward.

---

## Part 2. Second Equation: $4x^2+y^2=z^2$

We will first examine its cross-sections without assigning a name to the surface.

### Step 2.1: Find the horizontal cross-section $z=c$

Start with:

$$4x^2+y^2=z^2$$

Set:

$$z=c$$

Substitute:

$$4x^2+y^2=c^2$$

Therefore:

$$\boxed{4x^2+y^2=c^2}$$

For $c\neq0$, divide the entire equation by $c^2$:

$$\frac{4x^2}{c^2}+\frac{y^2}{c^2}=1$$

Rewrite:

$$\boxed{ \frac{x^2}{c^2/4}+ \frac{y^2}{c^2}=1 }$$

This is the canonical equation of an ellipse.

Its semiaxis lengths are:

$$a_x=\frac{\lvert c\rvert}{2}$$

$$a_y=\lvert c\rvert$$

Therefore:

- The horizontal semiaxis along $x$ is $\lvert c\rvert/2$.
- The horizontal semiaxis along $y$ is $\lvert c\rvert$.

The ellipse is twice as long along the $y$-axis as along the $x$-axis.

**Special case: $c=0$**

If $z=0$:

$$4x^2+y^2=0$$

Since both terms are nonnegative, the only solution is:

$$x=0,\qquad y=0$$

The cross-section reduces to a single point:

$$\boxed{(0,0,0)}$$

### Step 2.2: Examine several horizontal cross-sections

**Case 1: $z=1$**

Substitute $c=1$:

$$4x^2+y^2=1$$

Divide by $1$:

$$\boxed{ \frac{x^2}{1/4}+\frac{y^2}{1}=1 }$$

The semiaxis lengths are:

$$a_x=\frac{1}{2},\qquad a_y=1$$

**Case 2: $z=2$**

Substitute $c=2$:

$$4x^2+y^2=4$$

Divide by $4$:

$$\boxed{ \frac{x^2}{1}+\frac{y^2}{4}=1 }$$

The semiaxis lengths are:

$$a_x=1,\qquad a_y=2$$

**Case 3: $z=-2$**

Substitute $c=-2$:

$$4x^2+y^2=(-2)^2$$

$$4x^2+y^2=4$$

The cross-section is identical to the one at $z=2$.

The semiaxis lengths are again:

$$a_x=1,\qquad a_y=2$$

**Observation:**

The horizontal cross-sections are ellipses that become larger as $\lvert z\rvert$ increases.

The major semiaxis is always twice the minor semiaxis.

### Step 2.3: Find the vertical cross-section $x=0$

Set:

$$x=0$$

Substitute into the original equation:

$$4(0)^2+y^2=z^2$$

Simplify:

$$y^2=z^2$$

Factor:

$$(y-z)(y+z)=0$$

Therefore:

$$\boxed{y=z\quad\text{or}\quad y=-z}$$

The cross-section consists of two intersecting straight lines in the $yz$-plane.

### Step 2.4: Find the vertical cross-section $y=0$

Set:

$$y=0$$

Substitute:

$$4x^2+(0)^2=z^2$$

Simplify:

$$4x^2=z^2$$

Take the square root:

$$2x=\pm z$$

Therefore:

$$\boxed{z=2x\quad\text{or}\quad z=-2x}$$

The cross-section consists of two intersecting straight lines in the $xz$-plane.

### Step 2.5: Compare the two vertical cross-sections

We obtained:

**In the $yz$-plane:**

$$y=\pm z$$

**In the $xz$-plane:**

$$z=\pm2x$$

The slopes are different because the coefficient of $x^2$ is $4$, while the coefficient of $y^2$ is $1$.

This means the surface is narrower along the $x$-direction and wider along the $y$-direction.

We can also see this from the horizontal ellipses:

$$a_x=\frac{\lvert c\rvert}{2}$$

$$a_y=\lvert c\rvert$$

The semiaxis along $y$ is twice the semiaxis along $x$.

This difference in scale is important when drawing the surface.

### Step 2.6: Verify points on the surface

Consider the horizontal cross-section $z=2$:

$$4x^2+y^2=4$$

Choose the point:

$$P_1=(1,0,2)$$

Substitute into the original equation:

$$4(1)^2+0^2=2^2$$

$$4=4$$

$$\boxed{4=4}$$

Choose another point:

$$P_2=(0,2,2)$$

Substitute:

$$4(0)^2+2^2=2^2$$

$$4=4$$

$$\boxed{4=4}$$

Both points belong to the surface.

### Step 2.7: Identify the surface

We have established that:

- Horizontal cross-sections are ellipses for $z\neq0$.
- The ellipses become larger as $\lvert z\rvert$ increases.
- The cross-section at $z=0$ is a single point.
- Vertical cross-sections in the $yz$-plane consist of two intersecting lines.
- Vertical cross-sections in the $xz$-plane also consist of two intersecting lines.
- The horizontal ellipses are twice as long along the $y$-axis as along the $x$-axis.

These properties describe an **elliptic double cone**.

Its vertex is at the origin, and its axis is the $z$-axis.

### Step 2.8: Make a qualitative sketch

```text
                           z
                           ^
                           |
             . - ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ - .           <-- upper elliptic cross-section (z > 0)
         . '               |               ' .         a_y = |c| (wide along y)
       (-------------------+-------------------)       a_x = |c|/2 (narrow along x)
         ' .               |               . '
             ' - ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ - '
              \            |            /
               \           |           /
                \      . - ~ - .      /
                 \   (-----+-----)   /             <-- smaller horizontal ellipse
                  \    ' - - - '    /
                   \       |       /
                    \      |      /
                     \     |     /
                      \    |    /
                       \   |   /
                        \  |  /
                         \ | /
       -------------------(0,0,0)----------------> y   <-- single vertex at origin (z = 0)
                         / | \
                        /  |  \
                       /   |   \
                      /    |    \
                     /     |     \
                    /      |      \
                   /       |       \
                  /    . - ~ - .    \
                 /   (-----+-----)   \             <-- smaller horizontal ellipse
                /      ' - - - '      \
               /           |           \
              /            |            \
             . - ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ - .
         . '               |               ' .
       (-------------------+-------------------)       a_y = |c| (wide along y)
         ' .               |               . '         a_x = |c|/2 (narrow along x)
             ' - ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ - '           <-- lower elliptic cross-section (z < 0)
                           |

       Elliptic double cone (vertex at (0,0,0), widening in +/-z; a_y = 2 a_x)
```

The sketch shows the two nappes meeting at the single vertex $(0,0,0)$ and widening linearly in both the positive and negative $z$-directions.

The horizontal cross-sections are drawn as ellipses elongated along the $y$-axis ($a_y = \lvert c \rvert$) and narrower in depth along the $x$-axis ($a_x = \lvert c \rvert / 2$, so $a_y = 2a_x$).

---

## Part 3. Compare the Two Surfaces

### Step 3.1: Compare the two equations and their geometry

We now compare the plane curve from Part 1 with the three-dimensional surface from Part 2:

**First equation (2D plane curve):**

$$
4x^2+9y^2-8x+36y+4=0 \iff \frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1
$$

- Lives in $\mathbb{R}^2$ (two variables, $x$ and $y$).
- Has linear terms ($-8x$ and $36y$), shifting the center away from the origin to $C=(1,-2)$.
- Both squared terms have positive signs on the same side, producing a single bounded **ellipse** with semiaxes $A=3$ (along $x$) and $B=2$ (along $y$).

**Second equation (3D surface):**

$$
4x^2+y^2=z^2 \iff 4x^2+y^2-z^2=0
$$

- Lives in $\mathbb{R}^3$ (three variables, $x$, $y$, and $z$).
- Has no linear terms, keeping the vertex centered at the origin $(0,0,0)$.
- Horizontal slices $z=c$ ($c\neq0$) are **ellipses** $\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1$ whose semiaxes $a_x=\frac{\lvert c\rvert}{2}$ and $a_y=\lvert c\rvert$ grow linearly with $\lvert z\rvert$, while vertical slices through the $z$-axis are pairs of intersecting straight lines.
- Produces an unbounded **elliptic double cone** opening along both the $+z$ and $-z$ directions.

## Summary Table

### Part 1: First Equation

| Feature | Result |
|---|---|
| Original equation | $4x^2+9y^2-8x+36y+4=0$ |
| Canonical equation | $\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1$ |
| Curve | Ellipse |
| Center | $(1,-2)$ |
| Semimajor axis | $3$ |
| Semiminor axis | $2$ |
| Major axis | Horizontal, parallel to $x$ |
| Vertex 1 | $(-2,-2)$ |
| Vertex 2 | $(4,-2)$ |
| Co-vertex 1 | $(1,0)$ |
| Co-vertex 2 | $(1,-4)$ |
| Foci | $(1\pm\sqrt{5},-2)$ |
| Eccentricity | $\frac{\sqrt{5}}{3}$ |
| $x$-axis intersection | $(1,0)$ |

### Part 2: Second Equation

| Feature | Result |
|---|---|
| Original equation | $4x^2+y^2=z^2$ |
| Cross-section $z=c$ | $4x^2+y^2=c^2$ |
| Cross-section for $c\neq0$ | Ellipse |
| $x$-semiaxis | $\frac{\lvert c\rvert}{2}$ |
| $y$-semiaxis | $\lvert c\rvert$ |
| Cross-section $z=0$ | Single point $(0,0,0)$ |
| Cross-section $x=0$ | $y=\pm z$ |
| Cross-section $y=0$ | $z=\pm2x$ |
| Vertex | $(0,0,0)$ |
| Axis | $z$-axis |
| Surface type | Elliptic double cone |

## Final Answer

### 1. First Equation

The canonical form is:

$$
\boxed{
\frac{(x-1)^2}{9}+
\frac{(y+2)^2}{4}=1
}
$$

It describes an ellipse with:

- Center: $C=(1,-2)$.
- Semimajor axis: $3$.
- Semiminor axis: $2$.
- Major axis parallel to the $x$-axis.
- Vertices: $(-2,-2)$ and $(4,-2)$.
- Co-vertices: $(1,0)$ and $(1,-4)$.
- Foci: $(1\pm\sqrt{5},-2)$.
- Eccentricity: $\sqrt{5}/3$.

### 2. Second Equation

The original equation is:

$$
\boxed{4x^2+y^2=z^2}
$$

Its cross-sections are:

- $z=c$: $4x^2+y^2=c^2$, ellipses for $c\neq0$.
- $x=0$: $y=\pm z$, two intersecting straight lines.
- $y=0$: $z=\pm2x$, two intersecting straight lines.

The horizontal semiaxis lengths are:

$$
\boxed{
a_x=\frac{\lvert c\rvert}{2},
\qquad
a_y=\lvert c\rvert
}
$$

The resulting surface is:

$$
\boxed{\text{Elliptic double cone}}
$$

**Key points to remember:**

- Completing the square transforms the first equation into an ellipse.
- The first ellipse is shifted to the center $(1,-2)$.
- The second equation produces expanding horizontal ellipses.
- Its horizontal sections are twice as long along the $y$-axis as along the $x$-axis.
- Both vertical coordinate-plane sections consist of two intersecting straight lines.
- The second surface has its vertex at the origin and opens in both positive and negative $z$-directions.

The essential idea is to use completing the square for the first equation and cross-sections for the second, rather than relying only on memorized equation names.