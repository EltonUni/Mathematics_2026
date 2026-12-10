# Exercise 14. Cone and Cylinder

## Given & Problem Statement

Compare

$$x^2+y^2=z^2$$

and

$$x^2+y^2=4$$

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Step 1: Mechanism

To distinguish a cone from a cylinder, examine how their horizontal cross-sections change as the value of $z$ changes.

A circle centered at the origin in a horizontal plane has the equation:

$$x^2+y^2=r^2$$

where $r$ is its radius.

For vertical cross-sections, substitute:

- $x=0$ to obtain a curve in the $yz$-plane.
- $y=0$ to obtain a curve in the $xz$-plane.

The main difference is whether the equation contains $z$.

- If the radius depends on $z$, the horizontal cross-sections change size.
- If there is no $z$ in the equation, the horizontal cross-sections have a constant radius.

## Step-by-Step Solution

### 1. First Surface: $x^2+y^2=z^2$

### Step 1.1: Find the cross-section $z=c$

Set:

$$z=c$$

Substitute into the original equation:

$$x^2+y^2=c^2$$

Therefore:

$$\boxed{x^2+y^2=c^2}$$

Compare this with the canonical circle equation:

$$x^2+y^2=r^2$$

We obtain:

$$r^2=c^2$$

Therefore, the radius is:

$$\boxed{r=\lvert c\rvert}$$

The radius depends on the absolute value of the height.

### Step 1.2: Examine different values of $c$

**Case 1: $z=0$**

Substitute $c=0$:

$$x^2+y^2=0$$

The only solution is:

$$x=0,\qquad y=0$$

Therefore, the cross-section is a single point:

$$\boxed{(0,0,0)}$$

**Case 2: $z=1$**

Substitute $c=1$:

$$x^2+y^2=1$$

The cross-section is a circle with radius:

$$\boxed{r=1}$$

**Case 3: $z=2$**

Substitute $c=2$:

$$x^2+y^2=4$$

The cross-section is a circle with radius:

$$\boxed{r=2}$$

**Case 4: $z=-2$**

Substitute $c=-2$:

$$x^2+y^2=(-2)^2$$

$$x^2+y^2=4$$

The cross-section is also a circle with radius:

$$\boxed{r=2}$$

The cross-sections at $z=2$ and $z=-2$ have identical radii because the equation contains $z^2$.

### Step 1.3: Find the cross-section $x=0$

Set:

$$x=0$$

Substitute into the original equation:

$$0^2+y^2=z^2$$

Simplify:

$$y^2=z^2$$

Factor the difference of squares:

$$(y-z)(y+z)=0$$

Therefore:

$$\boxed{y=z\quad\text{or}\quad y=-z}$$

The cross-section consists of two intersecting straight lines in the $yz$-plane.

Both lines pass through the origin.

### Step 1.4: Find the cross-section $y=0$

Set:

$$y=0$$

Substitute into the original equation:

$$x^2+0^2=z^2$$

Simplify:

$$x^2=z^2$$

Factor:

$$(x-z)(x+z)=0$$

Therefore:

$$\boxed{x=z\quad\text{or}\quad x=-z}$$

The cross-section consists of two intersecting straight lines in the $xz$-plane.

Both lines pass through the origin.

### Step 1.5: Describe the surface and make a sketch

The surface has the following characteristics:

- Vertex: $(0,0,0)$.
- Axis of symmetry: the $z$-axis.
- Horizontal cross-sections: circles.
- Radius: $r=\lvert z\rvert$.
- Cross-sections above and below the origin have equal radii at equal distances from the origin.
- Vertical cross-sections through the $Oz$ axis consist of two intersecting straight lines.

The surface is a double cone with both nappes meeting at a single sharp vertex at $(0,0,0)$ and widening linearly as $\lvert z \rvert$ increases:

```text
                      z
                      ^
                      |
           . - ~ ~ ~ ~ ~ ~ - .        <-- wide upper circle (z > 0, r = |z|)
        .'            |            '.
       (--------------+--------------)
        '.            |            .'
          \           |           /
           \          |          /
            \         |         /
             \        |        /
              \       |       /
               \      |      /
                \     |     /
                 \    |    /
                  \   |   /
                   \  |  /
                    \ | /
         ------------(0,0,0)--------> y   <-- single apex where both nappes meet
                    / | \
                   /  |  \
                  /   |   \
                 /    |    \
                /     |     \
               /      |      \
              /       |       \
             /        |        \
            /         |         \
           /          |          \
          /           |           \
        .'            |            '.
       (--------------+--------------)
        '.            |            .'
           ' - ~ ~ ~ ~ ~ ~ - '        <-- wide lower circle (z < 0, r = |z|)
                      |

       Double cone (single vertex at (0,0,0), widening as |z| grows)
```

The upper and lower nappes meet at the single vertex $(0,0,0)$ and widen outward as $\lvert z \rvert$ increases.

---

### 2. Second Surface: $x^2+y^2=4$

### Step 2.1: Find the cross-section $z=c$

Set:

$$z=c$$

However, the original equation does not contain $z$:

$$x^2+y^2=4$$

Therefore, the horizontal cross-section remains:

$$\boxed{x^2+y^2=4}$$

Compare this with the circle equation:

$$x^2+y^2=r^2$$

We obtain:

$$r^2=4$$

Therefore:

$$\boxed{r=2}$$

The radius is always $2$, regardless of the value of $c$.

**Examples:**

- At $z=0$, the radius is $2$.
- At $z=1$, the radius is $2$.
- At $z=5$, the radius is $2$.
- At $z=-5$, the radius is $2$.

Every horizontal cross-section is an identical circle.

### Step 2.2: Find the cross-section $x=0$

Set:

$$x=0$$

Substitute into the original equation:

$$0^2+y^2=4$$

Simplify:

$$y^2=4$$

Therefore:

$$\boxed{y=2\quad\text{or}\quad y=-2}$$

These equations describe two straight lines parallel to the $z$-axis in the $yz$-plane.

The value of $z$ can be any real number.

### Step 2.3: Find the cross-section $y=0$

Set:

$$y=0$$

Substitute into the original equation:

$$x^2+0^2=4$$

Simplify:

$$x^2=4$$

Therefore:

$$\boxed{x=2\quad\text{or}\quad x=-2}$$

These equations describe two straight lines parallel to the $z$-axis in the $xz$-plane.

The value of $z$ can again be any real number.

### Step 2.4: Describe the surface and make a sketch

The surface has the following characteristics:

- Its axis is the $z$-axis.
- Every horizontal cross-section is a circle.
- Every horizontal cross-section has radius $2$.
- The radius does not change with height.
- The vertical cross-sections through the $Oz$ axis consist of two parallel straight lines.

The surface is an infinite circular cylinder:

```text
                      z
                      ^
                      |
               . - ~ ~ ~ - .          <-- constant radius r = 2
            .'        |        '.
           (----------+----------)
            '.        |        .'
              |       |       |
              |       |       |
              |   . - ~ - .   |
              | .'    |    '. |
         -----+-------+-------+-----> y
              | '.  (0,0,0) .' |
              |   ' - - - '   |
              |       |       |
              |       |       |
            .'        |        '.
           (----------+----------)
            '.        |        .'
               ' - ~ ~ ~ - '          <-- constant radius r = 2
                      |

       Circular cylinder (constant radius r = 2 for all z)
```

The cylinder extends infinitely in both directions along the $z$-axis with constant radius $r=2$.

---

### 3. Compare the Two Surfaces

Now compare the results obtained from both equations.

**First surface:**

$$
x^2+y^2=z^2
$$

Its horizontal cross-sections are:

$$
x^2+y^2=c^2
$$

The radius is:

$$
\boxed{r_1=\lvert c\rvert}
$$

Therefore, the radius increases as we move away from the origin.

At $z=0$, the cross-section is a point. At $z=2$, the radius is $2$. At $z=-2$, the radius is also $2$.

**Second surface:**

$$
x^2+y^2=4
$$

Its horizontal cross-sections are:

$$
x^2+y^2=4
$$

The radius is:

$$
\boxed{r_2=2}
$$

The radius stays constant at every height because the equation does not contain $z$.

### Step 3.1: Verify points on both surfaces

**First surface:**

Choose the point:

$$
P_1=(1,0,1)
$$

Substitute into the original equation:

$$
1^2+0^2=1^2
$$

$$
\boxed{1=1}
$$

The point belongs to the cone.

**Second surface:**

Choose the point:

$$
P_2=(2,0,5)
$$

Substitute into the original equation:

$$
2^2+0^2=4
$$

$$
\boxed{4=4}
$$

The point belongs to the cylinder.

Both points satisfy their respective equations.

## Summary Table

| Feature | First Surface | Second Surface |
|---|---|---|
| Equation | $x^2+y^2=z^2$ | $x^2+y^2=4$ |
| Cross-section $z=c$ | $x^2+y^2=c^2$ | $x^2+y^2=4$ |
| Radius | $\lvert c\rvert$ | $2$ |
| Cross-section $x=0$ | $y=\pm z$ | $y=\pm2$ |
| Cross-section $y=0$ | $x=\pm z$ | $x=\pm2$ |
| Shape of horizontal sections | Circles | Circles |
| Radius at $z=0$ | $0$ | $2$ |
| Radius at $z=2$ | $2$ | $2$ |
| Radius behavior | Changes with height | Constant |
| Axis | $z$-axis | $z$-axis |
| Surface type | Double cone | Circular cylinder |

## Final Answer

**First surface:**

$$
\boxed{x^2+y^2=z^2}
$$

Its cross-sections are:

- $z=c$: $x^2+y^2=c^2$, circles with radius $r=\lvert c\rvert$ (a point when $c=0$).
- $x=0$: $y=\pm z$, two intersecting straight lines.
- $y=0$: $x=\pm z$, two intersecting straight lines.

The surface is a double cone with vertex at the origin.

**Second surface:**

$$
\boxed{x^2+y^2=4}
$$

Its cross-sections are:

- $z=c$: $x^2+y^2=4$, circles with radius $r=2$.
- $x=0$: $y=\pm2$, two parallel straight lines.
- $y=0$: $x=\pm2$, two parallel straight lines.

The surface is an infinite circular cylinder with radius $2$.

**Key points to remember:**

- The cone's radius is $r=\lvert z\rvert$, so it changes with height.
- The cylinder's radius is always $r=2$, so it does not change with height.
- Both surfaces have the $z$-axis as their axis.
- The cone has a vertex at the origin.
- The cylinder has no vertex and extends infinitely along the $z$-axis.

The essential difference is that the cone expands as we move away from its vertex, while the cylinder maintains the same radius at every height.