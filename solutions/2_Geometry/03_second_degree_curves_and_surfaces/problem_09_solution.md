# Exercise 9. Ellipsoid and Its Cross-Sections

## Given & Problem Statement

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1
$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Step 1: Mechanism

To understand an ellipsoid and its cross-sections, use its canonical equation:

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1
$$

Where:
- $a$ is the semiaxis along the $x$-axis.
- $b$ is the semiaxis along the $y$-axis.
- $c$ is the semiaxis along the $z$-axis.

A cross-section is obtained by fixing one coordinate to a constant value.

For horizontal cross-sections, set:

$$
z=c_0
$$

Here, $c_0$ is a fixed number, not the semiaxis length.

The resulting equation describes a two-dimensional curve in the $xy$-plane.

The main idea is to examine how the size and shape of these curves change as the value of the fixed coordinate changes.

## Step-by-Step Solution

### Step 1.1: Identify the semiaxis lengths

The given equation is:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1
$$

Compare it with the canonical equation:

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1
$$

We obtain:

$$
a^2=9,\qquad b^2=4,\qquad c^2=16
$$

Take the square roots:

$$
a=3,\qquad b=2,\qquad c=4
$$

Therefore, the semiaxis lengths are:

- Along the $x$-axis: $3$.
- Along the $y$-axis: $2$.
- Along the $z$-axis: $4$.

The ellipsoid is centered at the origin $(0,0,0)$.

Its longest semiaxis is along the $z$-axis, while its shortest semiaxis is along the $y$-axis.

### Step 1.2: Describe the cross-section $z=0$

To find the cross-section in the $xy$-plane, substitute:

$$
z=0
$$

Into the original equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{0^2}{16}=1
$$

Simplify:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1}
$$

This is the canonical equation of an ellipse.

Its semiaxis lengths are:

$$
a=3,\qquad b=2
$$

Therefore, the cross-section $z=0$ is an ellipse centered at $(0,0)$ in the $xy$-plane.

Its intercepts are:

$$
(\pm 3,0),\qquad (0,\pm 2)
$$

**Verification:**

Check the point $(3,0,0)$ in the original equation:

$$
\frac{3^2}{9}+\frac{0^2}{4}+\frac{0^2}{16}=1
$$

$$
1=1
$$

Therefore, $(3,0,0)$ belongs to the ellipsoid.

### Step 1.3: Find the general cross-section $z=c_0$

Now consider horizontal cross-sections at different heights.

Set:

$$
z=c_0
$$

Substitute this into the original equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{c_0^2}{16}=1
$$

Move the constant term to the right-hand side:

$$
\frac{x^2}{9}+\frac{y^2}{4}
=1-\frac{c_0^2}{16}
$$

For convenience, define:

$$
k=1-\frac{c_0^2}{16}
$$

Then:

$$
\frac{x^2}{9}+\frac{y^2}{4}=k
$$

For $|c_0|<4$, we have:

$$
1-\frac{c_0^2}{16}>0
$$

Therefore, a non-degenerate ellipse exists.

Divide both sides by $k$:

$$
\frac{x^2}{9k}+\frac{y^2}{4k}=1
$$

Substitute the expression for $k$:

$$
\frac{x^2}{9\left(1-\frac{c_0^2}{16}\right)}
+
\frac{y^2}{4\left(1-\frac{c_0^2}{16}\right)}
=1
$$

Thus, the cross-section is an ellipse with semiaxis lengths:

$$
\boxed{
a(c_0)=3\sqrt{1-\frac{c_0^2}{16}}
}
$$

$$
\boxed{
b(c_0)=2\sqrt{1-\frac{c_0^2}{16}}
}
$$

Its center in the horizontal plane is:

$$
(0,0,c_0)
$$

### Step 1.4: Examine how the cross-sections change

The cross-sections become smaller as we move away from the $xy$-plane.

Consider several values of $c_0$.

**Case 1: $z=0$**

Substitute $c_0=0$:

$$
a(0)=3\sqrt{1}=3
$$

$$
b(0)=2\sqrt{1}=2
$$

The cross-section is the largest ellipse:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1}
$$

**Case 2: $z=2$**

Substitute $c_0=2$:

$$
\frac{x^2}{9}+\frac{y^2}{4}
=1-\frac{2^2}{16}
$$

$$
\frac{x^2}{9}+\frac{y^2}{4}
=\frac{3}{4}
$$

Divide by $\frac{3}{4}$:

$$
\frac{x^2}{27/4}+\frac{y^2}{3}=1
$$

The semiaxis lengths are:

$$
a(2)=\frac{3\sqrt{3}}{2}
$$

$$
b(2)=\sqrt{3}
$$

The cross-section is a smaller ellipse.

**Case 3: $z=3$**

Substitute $c_0=3$:

$$
\frac{x^2}{9}+\frac{y^2}{4}
=1-\frac{9}{16}
$$

$$
\frac{x^2}{9}+\frac{y^2}{4}
=\frac{7}{16}
$$

The semiaxis lengths are:

$$
a(3)=\frac{3\sqrt{7}}{4}
$$

$$
b(3)=\frac{\sqrt{7}}{2}
$$

The ellipse is even smaller.

**Case 4: $z=-2$**

Since the equation contains $z^2$, replacing $z=2$ with $z=-2$ produces exactly the same equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}
=\frac{3}{4}
$$

Therefore, the cross-sections at $z=2$ and $z=-2$ have identical shapes and dimensions.

### Step 1.5: Verify a point on one of the cross-sections

Consider the cross-section $z=2$:

$$
\frac{x^2}{9}+\frac{y^2}{4}=\frac{3}{4}
$$

Choose the point:

$$
P=(0,\sqrt{3},2)
$$

Substitute it into the original ellipsoid equation:

$$
\frac{0^2}{9}+\frac{(\sqrt{3})^2}{4}+\frac{2^2}{16}=1
$$

Simplify:

$$
0+\frac{3}{4}+\frac{4}{16}=1
$$

$$
\frac{3}{4}+\frac{1}{4}=1
$$

$$
\boxed{1=1}
$$

The point belongs to the ellipsoid and lies on the cross-section $z=2$.

### Step 1.6: Understand what happens at the boundary

Although the exercise asks about $|c_0|<4$, it is useful to examine the boundary.

When $|c_0|=4$:

$$
1-\frac{c_0^2}{16}=0
$$

Therefore:

$$
\frac{x^2}{9}+\frac{y^2}{4}=0
$$

Since both terms are nonnegative, the only solution is:

$$
x=0,\qquad y=0
$$

The cross-section reduces to a single point:

$$
(0,0,4)\quad\text{or}\quad(0,0,-4)
$$

When $|c_0|>4$, the right-hand side becomes negative:

$$
1-\frac{c_0^2}{16}<0
$$

This is impossible because the left-hand side is always nonnegative.

Therefore, no real cross-section exists beyond $z=4$ or below $z=-4$.

## Summary Table

| Feature | Result |
|---|---|
| Original equation | $\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1$ |
| Object | Ellipsoid |
| Center | $(0,0,0)$ |
| $x$-semiaxis | $3$ |
| $y$-semiaxis | $2$ |
| $z$-semiaxis | $4$ |
| Cross-section $z=0$ | $\frac{x^2}{9}+\frac{y^2}{4}=1$ |
| Cross-section $z=c_0$ | $\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c_0^2}{16}$ |
| Cross-section for $\lvert c_0\rvert<4$ | Ellipse |
| Cross-section for $\lvert c_0\rvert=4$ | Single point |
| Cross-section for $\lvert c_0\rvert>4$ | No real points |

## Final Answer

The ellipsoid has the canonical equation:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1}
$$

Its semiaxis lengths are:

$$
\boxed{a=3,\qquad b=2,\qquad c=4}
$$

The cross-section at $z=0$ is:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1}
$$

The general cross-section at $z=c_0$ is:

$$
\boxed{
\frac{x^2}{9}+\frac{y^2}{4}
=1-\frac{c_0^2}{16}
}
$$

**Key points to remember:**

- The ellipsoid is centered at the origin.
- Its longest semiaxis is along the $z$-axis.
- The cross-section $z=0$ is the largest ellipse.
- For $|c_0|<4$, the cross-sections are ellipses.
- As $|c_0|$ increases, the ellipses become smaller.
- At $z=\pm4$, the cross-sections reduce to single points.
- For $|c_0|>4$, no real cross-sections exist.

The important idea is that an ellipsoid can be understood as a collection of horizontal ellipses whose sizes decrease as we approach its top and bottom points.