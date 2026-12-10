# Exercise 11. Two Similar Surfaces

## Given & Problem Statement

Compare

$$x^2+y^2-z^2=1$$

and

$$x^2+y^2-z^2=-1$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Step 1: Mechanism

To understand a surface in three-dimensional space, examine its horizontal cross-sections by fixing the value of $z$.

Set:

$$z=c$$

Then substitute this value into the surface equation.

A circle in the horizontal plane has the canonical equation:

$$x^2+y^2=r^2$$

where $r$ is its radius.

Three situations are possible:

- If $r^2>0$, the cross-section is a circle.
- If $r^2=0$, the cross-section is a single point.
- If $r^2<0$, no real cross-section exists.

The main goal is to determine how the radius changes as $c$ changes.

## Step-by-Step Solution

### 1. First Surface: $x^2+y^2-z^2=1$

### Step 1.1: Find the general cross-section $z=c$

Start with the given equation:

$$x^2+y^2-z^2=1$$

Set:

$$z=c$$

Substitute into the equation:

$$x^2+y^2-c^2=1$$

Move $c^2$ to the right-hand side:

$$\boxed{x^2+y^2=1+c^2}$$

Compare this with the equation of a circle:

$$x^2+y^2=r^2$$

Therefore:

$$r^2=1+c^2$$

Taking the square root:

$$\boxed{r=\sqrt{1+c^2}}$$

### Step 1.2: Check several values of $c$

**Case 1: $z=0$**

Substitute $c=0$:

$$x^2+y^2=1+0^2$$

$$\boxed{x^2+y^2=1}$$

The radius is:

$$r=\sqrt{1}=1$$

The cross-section is a circle with radius $1$.

**Case 2: $z=1$**

Substitute $c=1$:

$$x^2+y^2=1+1^2$$

$$\boxed{x^2+y^2=2}$$

The radius is:

$$r=\sqrt{2}$$

The cross-section is a circle with radius $\sqrt{2}$.

**Case 3: $z=-1$**

Substitute $c=-1$:

$$x^2+y^2=1+(-1)^2$$

$$\boxed{x^2+y^2=2}$$

The radius is:

$$r=\sqrt{2}$$

The cross-section has the same radius as the one at $z=1$.

**Case 4: $z=2$**

Substitute $c=2$:

$$x^2+y^2=1+2^2$$

$$\boxed{x^2+y^2=5}$$

The radius is:

$$r=\sqrt{5}$$

The cross-section is a circle with radius $\sqrt{5}$.

**Case 5: $z=-2$**

Substitute $c=-2$:

$$x^2+y^2=1+(-2)^2$$

$$\boxed{x^2+y^2=5}$$

The radius is:

$$r=\sqrt{5}$$

The cross-section has the same radius as the one at $z=2$.

### Step 1.3: Determine whether cross-sections always exist

The general radius is:

$$r=\sqrt{1+c^2}$$

Since:

$$c^2\geq 0$$

we have:

$$1+c^2\geq 1>0$$

Therefore, the radius is always a positive real number.

This means that:

- A circular cross-section exists for every real value of $c$.
- There are no horizontal cross-sections consisting of a single point.
- There are no values of $c$ for which the cross-section is empty.

The smallest radius occurs at $c=0$:

$$\boxed{r_{\min}=1}$$

As $\vert{}c\vert{}$ increases, the radius increases.

### Step 1.4: Describe the surface and make a sketch

The surface has the following properties:

- Every horizontal cross-section is a circle.
- The smallest circle (the waist or throat) has radius $r_{\min} = 1$ at $z=0$.
- The radius $r = \sqrt{1+c^2}$ widens smoothly in both positive and negative $z$-directions as $\vert{}z\vert{}$ grows.
- The surface is connected in a single piece.

This surface is a one-sheet hyperboloid.

Its shape resembles an hourglass or a cooling tower, pinching inward to its narrowest waist at $z=0$ and flaring outward toward both top and bottom:

```text
                      z
                      ^
                      |
           . - ~ ~ ~ ~ ~ ~ - .        <-- wide upper circle (z > 0, r = sqrt(1 + c^2))
        .'            |            '.
       (--------------+--------------)
        '.            |            .'
          \       . - ~ - .       /
           \     (----+----)     /    <-- narrowest waist at z = 0 (r_min = 1)
            \     ' - - - '     /
          .'          |          '.
        .'        . - ~ - .        '.
       (--------------+--------------)
        '.            |            .'
           ' - ~ ~ ~ ~ ~ ~ - '        <-- wide lower circle (z < 0, r = sqrt(1 + c^2))
                      |

       One-sheet hyperboloid (narrow waist at z = 0, widening as |z| grows)
```

The sketch illustrates the inward narrowing around the middle waist at $z=0$ and the outward flaring as $\vert{}z\vert{}$ grows.

---

### 2. Second Surface: $x^2+y^2-z^2=-1$

### Step 2.1: Find the general cross-section $z=c$

Start with the given equation:

$$x^2+y^2-z^2=-1$$

Set:

$$z=c$$

Substitute into the equation:

$$x^2+y^2-c^2=-1$$

Move $c^2$ to the right-hand side and simplify:

$$\boxed{x^2+y^2=c^2-1}$$

Compare this with the equation of a circle:

$$x^2+y^2=r^2$$

Therefore:

$$r^2=c^2-1$$

Taking the square root:

$$\boxed{r=\sqrt{c^2-1}}$$

However, the expression under the square root must be nonnegative for a real cross-section to exist.

### Step 2.2: Determine when cross-sections exist

We require:

$$c^2-1\geq 0$$

Therefore:

$$c^2\geq 1$$

Taking the absolute value:

$$\boxed{\vert{}c\vert{}\geq 1}$$

There are three possibilities:

- If $\vert{}c\vert{}>1$, the cross-section is a circle.
- If $\vert{}c\vert{}=1$, the cross-section is a single point.
- If $\vert{}c\vert{}<1$, no real cross-section exists.

### Step 2.3: Check several values of $c$

**Case 1: $z=0$**

Substitute $c=0$:

$$x^2+y^2=0^2-1$$

$$\boxed{x^2+y^2=-1}$$

This is impossible because the sum of two squares cannot be negative.

Therefore, no real cross-section exists at $z=0$.

**Case 2: $z=1$**

Substitute $c=1$:

$$x^2+y^2=1^2-1$$

$$\boxed{x^2+y^2=0}$$

The only solution is:

$$x=0,\qquad y=0$$

Therefore, the cross-section is a single point:

$$\boxed{(0,0,1)}$$

**Case 3: $z=-1$**

Substitute $c=-1$:

$$x^2+y^2=(-1)^2-1$$

$$\boxed{x^2+y^2=0}$$

The only solution is:

$$x=0,\qquad y=0$$

Therefore, the cross-section is a single point:

$$\boxed{(0,0,-1)}$$

**Case 4: $z=2$**

Substitute $c=2$:

$$x^2+y^2=2^2-1$$

$$\boxed{x^2+y^2=3}$$

The radius is:

$$r=\sqrt{3}$$

The cross-section is a circle with radius $\sqrt{3}$.

**Case 5: $z=-2$**

Substitute $c=-2$:

$$x^2+y^2=(-2)^2-1$$

$$\boxed{x^2+y^2=3}$$

The radius is:

$$r=\sqrt{3}$$

The cross-section has the same radius as the one at $z=2$.

### Step 2.4: Describe the surface and make a sketch

The surface has the following properties:

- No horizontal cross-sections exist in the empty gap $-1<z<1$.
- At $z=1$ and $z=-1$, the cross-sections are single apex points $(0,0,1)$ and $(0,0,-1)$.
- For $z>1$, circular cross-sections emerge from $(0,0,1)$ and widen upward as $z$ increases.
- For $z<-1$, circular cross-sections emerge from $(0,0,-1)$ and widen downward as $z$ decreases.
- The surface consists of two disconnected bowl-like sheets facing away from each other.

This surface is a two-sheet hyperboloid:

```text
                      z
                      ^
                      |
           . - ~ ~ ~ ~ ~ ~ - .        <-- upper sheet widens for z > 1
        .'            |            '.
       (--------------+--------------)
        '.            |            .'
          \       . - ~ - .       /
           \     (----+----)     /
            '.    ' - - - '    .'
              '.      |      .'
                ' . (0,0,1) '         <-- upper vertex point at z = 1
                      |
               (empty gap: -1 < z < 1)
                      |
                . ' (0,0,-1) .        <-- lower vertex point at z = -1
              .'      |      '.
            .'    . - ~ - .    '.
           /     (----+----)     \
          /       ' - - - '       \
        .'            |            '.
       (--------------+--------------)
        '.            |            .'
           ' - ~ ~ ~ ~ ~ ~ - '        <-- lower sheet widens for z < -1
                      |

       Two-sheet hyperboloid (starts at points z = +/-1 and widens outward)
```

The two separate sheets start at the vertex points $(0,0,1)$ and $(0,0,-1)$ and widen outward in opposite directions, separated by the empty gap $-1 < z < 1$.

---

### 3. Compare the Two Surfaces

Now compare the cross-sections obtained from both equations.

**First surface:**

$$
x^2+y^2-z^2=1
$$

Its general horizontal cross-section is:

$$
x^2+y^2=1+c^2
$$

Its radius is:

$$
\boxed{r_1=\sqrt{1+c^2}}
$$

A circular cross-section exists for every real value of $c$.

The smallest radius is $1$, occurring at $z=0$.

**Second surface:**

$$
x^2+y^2-z^2=-1
$$

Its general horizontal cross-section is:

$$
x^2+y^2=c^2-1
$$

Its radius is:

$$
\boxed{r_2=\sqrt{c^2-1}}
$$

A real cross-section exists only when $|c|\geq 1$.

At $z=1$ and $z=-1$, the cross-sections reduce to points. Between these values, no real points exist.

### Step 3.1: Compare the radii

For the first surface:

$$
r_1^2=1+c^2
$$

For the second surface:

$$
r_2^2=c^2-1
$$

Whenever the second surface has a circular cross-section:

$$
r_1^2-r_2^2
=(1+c^2)-(c^2-1)
$$

$$
r_1^2-r_2^2=2
$$

Therefore, for $|c|>1$:

$$
\boxed{r_1>r_2}
$$

The first surface has larger horizontal circular cross-sections at the same height.

### Step 3.2: Verify points on both surfaces

**First surface:**

Choose the point:

$$
P_1=(1,0,0)
$$

Substitute into the original equation:

$$
1^2+0^2-0^2=1
$$

$$
\boxed{1=1}
$$

The point belongs to the first surface.

**Second surface:**

Choose the point:

$$
P_2=(\sqrt{3},0,2)
$$

Substitute into the original equation:

$$
(\sqrt{3})^2+0^2-2^2=-1
$$

$$
3-4=-1
$$

$$
\boxed{-1=-1}
$$

The point belongs to the second surface.

Both verifications confirm that the selected points satisfy their respective equations.

## Summary Table

| Feature | First Surface | Second Surface |
|---|---|---|
| Equation | $x^2+y^2-z^2=1$ | $x^2+y^2-z^2=-1$ |
| Cross-section $z=c$ | $x^2+y^2=1+c^2$ | $x^2+y^2=c^2-1$ |
| Radius | $\sqrt{1+c^2}$ | $\sqrt{c^2-1}$ |
| Cross-section for $c=0$ | Circle, radius $1$ | No real points |
| Cross-section for $c=\pm1$ | Circles, radius $\sqrt{2}$ | Single points |
| Cross-section for $c=\pm2$ | Circles, radius $\sqrt{5}$ | Circles, radius $\sqrt{3}$ |
| Existence condition | All real $c$ | $\lvert c\rvert\geq1$ |
| Minimum radius | $1$ | $0$ at $z=\pm1$ |
| Number of connected parts | One | Two |
| Surface type | One-sheet hyperboloid | Two-sheet hyperboloid |

## Final Answer

**First surface:**

$$
\boxed{x^2+y^2-z^2=1}
$$

Its horizontal cross-sections are:

$$
\boxed{x^2+y^2=1+c^2}
$$

The radius is:

$$
\boxed{r_1=\sqrt{1+c^2}}
$$

- A circle exists for every real value of $c$.
- The minimum radius is $1$ at $z=0$.
- The radius increases as we move away from $z=0$.
- The surface is a one-sheet hyperboloid.

**Second surface:**

$$
\boxed{x^2+y^2-z^2=-1}
$$

Its horizontal cross-sections are:

$$
\boxed{x^2+y^2=c^2-1}
$$

The radius is:

$$
\boxed{r_2=\sqrt{c^2-1}}
$$

- Circular cross-sections exist only for $\lvert c\rvert>1$.
- At $z=\pm1$, the cross-sections reduce to single points.
- For $-1<z<1$, no real cross-sections exist.
- The surface consists of two disconnected parts.
- The surface is a two-sheet hyperboloid.

**Key points to remember:**

- The sign of the constant on the right-hand side changes the geometry.
- The first surface exists at every height $z=c$.
- The second surface exists only outside the interval $-1<z<1$.
- The first surface has one connected part, while the second has two.
- Both surfaces are symmetric with respect to the $xy$-plane.

The essential difference is that the first surface has a connected middle section, while the second has two separate parts divided by a region with no real points.