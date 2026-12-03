# Exercise 1. Recognizing Curves from Canonical Form

## Given

Consider the four second-degree equations in the Cartesian plane $\mathbb{R}^2$:

$$x^2 + y^2 = 9, \qquad \frac{x^2}{16} + \frac{y^2}{9} = 1, \qquad y^2 = 8x, \qquad \frac{x^2}{9} - \frac{y^2}{4} = 1.$$

## Problem statement

Recognize the curves

$$x^2 + y^2 = 9,$$

$$\frac{x^2}{16} + \frac{y^2}{9} = 1,$$

$$y^2 = 8x,$$

$$\frac{x^2}{9} - \frac{y^2}{4} = 1.$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

---

## Step 1: Mechanism — Reading Second-Degree Curve Types from Canonical Equations

A standard second-degree equation in $x$ and $y$ without mixed $xy$ terms or linear shifts reveals its geometric family immediately through three algebraic cues:

**1. Which variables are squared:**
- If **only one variable is squared** and the other is linear, the curve is a **parabola**.
- If **both $x^2$ and $y^2$ appear**, the curve is a **central conic** centered at $(0, 0)$: a circle, an ellipse, or a hyperbola.

**2. Signs and coefficients of the $x^2$ and $y^2$ terms:**
- **Same sign, equal coefficients:** $x^2 + y^2 = r^2$ with $r > 0$ defines a **circle** of radius $r$.
- **Same sign, unequal positive denominators:** $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ with $a \neq b$ defines an **ellipse** with semiaxes $a$ and $b$.
- **Opposite signs:** $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ or $\frac{y^2}{b^2} - \frac{x^2}{a^2} = 1$ defines a **hyperbola** opening along the axis of the positive squared term.

---

## Step 2: Curve 1 — $x^2 + y^2 = 9$

### 1. Curve type and recognition cues
- **Type:** **Circle** centered at the origin.
- **How to recognize it from the equation:** Both $x^2$ and $y^2$ appear with the **same positive coefficient** ($1 = 1$), and the right-hand side is a positive constant $r^2 = 9 > 0$. Comparing with $x^2 + y^2 = r^2$ gives $r = \sqrt{9} = 3$.

### 2. Most important features
- **Center:** $(0, 0)$.
- **Radius:** $r = 3$, giving diameter $6$.
- **Coordinate intercepts:** $(-3, 0)$ and $(3, 0)$ on the $x$-axis; $(0, -3)$ and $(0, 3)$ on the $y$-axis.
- **Domain and range:** $x \in [-3, 3]$ and $y \in [-3, 3]$.
- **Symmetry:** Symmetric about the $x$-axis, the $y$-axis, and the origin.

### 3. Sketch

```text
            y
            ^
        (0,3)+
         . ' | ' .
       .'    |    '.
(-3,0)+------+------+--> x
      |    (0,0)  (3,0)
       '.    |    .'
         ' . | . '
       (0,-3)+
```

---

## Step 3: Curve 2 — $\frac{x^2}{16} + \frac{y^2}{9} = 1$

### 1. Curve type and recognition cues
- **Type:** **Ellipse** centered at the origin, elongated horizontally.
- **How to recognize it from the equation:** Both $x^2$ and $y^2$ appear with **positive signs** ($+$ between the fractions), the right-hand side equals $1$, and the denominators $16$ and $9$ are **unequal**. Comparing with $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ gives $a = \sqrt{16} = 4$ and $b = \sqrt{9} = 3$. Because $a > b$, the major axis lies along the $x$-axis.

### 2. Most important features
- **Center:** $(0, 0)$.
- **Semiaxis lengths:** Horizontal semimajor axis $a = 4$; vertical semiminor axis $b = 3$.
- **Vertices and intercepts:** $x$-intercepts at $(-4, 0)$ and $(4, 0)$; $y$-intercepts at $(0, -3)$ and $(0, 3)$.
- **Foci:** Focal distance $c = \sqrt{a^2 - b^2} = \sqrt{16 - 9} = \sqrt{7}$, so the foci lie at $(-\sqrt{7}, 0)$ and $(\sqrt{7}, 0)$.
- **Domain and range:** $x \in [-4, 4]$ and $y \in [-3, 3]$.
- **Symmetry:** Symmetric about both coordinate axes and the origin.

### 3. Sketch

```text
               y
               ^
           (0,3)+
       . '     |     ' .
     .'        |        '.
(-4,0)+--------+--------+--> x
     '.      (0,0)    (4,0)
       ' .     |     . '
          (0,-3)+
```

---

## Step 4: Curve 3 — $y^2 = 8x$

### 1. Curve type and recognition cues
- **Type:** **Parabola** with vertex at the origin, opening to the right.
- **How to recognize it from the equation:** **Only one variable is squared** ($y^2$), while the other variable appears **linearly** ($8x$, degree 1). Comparing with $y^2 = 4px$ gives $4p = 8 \implies p = 2 > 0$. Because $y$ is squared and the coefficient $8$ is positive, the parabola has a horizontal axis and opens toward $+x$.

### 2. Most important features
- **Vertex:** $(0, 0)$.
- **Axis of symmetry:** The $x$-axis ($y = 0$), since replacing $y$ with $-y$ leaves $y^2 = 8x$ unchanged.
- **Opening direction:** To the right (positive $x$-direction), since $x = \frac{y^2}{8} \ge 0$ for all real $y$.
- **Intercepts and guide points:** Intersects both axes only at $(0, 0)$; at $x = 2$, $y^2 = 16 \implies y = \pm 4$, giving guide points $(2, 4)$ and $(2, -4)$ aligned with the focus at $(2, 0)$.
- **Domain and range:** $x \in [0, \infty)$ and $y \in (-\infty, \infty)$.

### 3. Sketch

```text
             y
             ^        . (2,4)
             |      .'
             |    .'
      -------+---+---------> x
           (0,0) |  F(2,0)
             |    '.
             |      '.
             |        ' (2,-4)
```

---

## Step 5: Curve 4 — $\frac{x^2}{9} - \frac{y^2}{4} = 1$

### 1. Curve type and recognition cues
- **Type:** **Hyperbola** centered at the origin, opening left and right.
- **How to recognize it from the equation:** Both $x^2$ and $y^2$ appear, separated by a **minus sign** ($-$), and the right-hand side equals $1$. Comparing with $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ gives $a = \sqrt{9} = 3$ and $b = \sqrt{4} = 2$. Because the $x^2$-term is positive and the $y^2$-term is negative, the hyperbola crosses the $x$-axis and opens horizontally into two separate branches.

### 2. Most important features
- **Center:** $(0, 0)$.
- **Semiaxes:** Transverse semiaxis $a = 3$ along the $x$-axis; conjugate semiaxis $b = 2$ along the $y$-axis.
- **Vertices and intercepts:** $x$-intercepts (vertices) at $(-3, 0)$ and $(3, 0)$; **no $y$-intercepts**, since setting $x = 0$ gives $-\frac{y^2}{4} = 1 \implies y^2 = -4$, which has no real solutions.
- **Asymptotes:** $y = \pm \frac{b}{a} x = \pm \frac{2}{3} x$.
- **Foci:** Focal distance $c = \sqrt{a^2 + b^2} = \sqrt{9 + 4} = \sqrt{13}$, so the foci lie at $(-\sqrt{13}, 0)$ and $(\sqrt{13}, 0)$.
- **Domain and range:** $x \in (-\infty, -3] \cup [3, \infty)$ and $y \in (-\infty, \infty)$.

### 3. Sketch

```text
              y
         \    ^    /
          \   |   /   asymptotes: y = +/- (2/3)x
       '.  \  |  /  .'
         '. \ | / .'
    -------+-+---+-+-------> x
      (-3,0) (0,0) (3,0)
         .' / | \ '.
       .'  /  |  \  '.
          /   |   \
         /    |    \
```

---

## Summary Table

| Equation | Curve Type | Key Algebraic Cues | Center / Vertex | Key Dimensions & Intercepts |
|---|---|---|---|---|
| $x^2 + y^2 = 9$ | Circle | Both squared, same $+$ coefficient, $r^2 = 9 > 0$ | Center $(0, 0)$ | Radius $r = 3$; intercepts $(\pm 3, 0)$, $(0, \pm 3)$ |
| $\frac{x^2}{16} + \frac{y^2}{9} = 1$ | Ellipse | Both squared, $+$ sign, unequal denominators $16 > 9$ | Center $(0, 0)$ | Semiaxes $a = 4$, $b = 3$; intercepts $(\pm 4, 0)$, $(0, \pm 3)$ |
| $y^2 = 8x$ | Parabola | Only $y$ squared, $x$ linear with $4p = 8 > 0$ | Vertex $(0, 0)$ | Opens right along $+x$; focus $(2, 0)$ |
| $\frac{x^2}{9} - \frac{y^2}{4} = 1$ | Hyperbola | Both squared, $-$ sign between terms, $x^2$ positive | Center $(0, 0)$ | Vertices $(\pm 3, 0)$; asymptotes $y = \pm \frac{2}{3}x$ |

---

## Final answer

$$
\boxed{
\begin{aligned}
x^2 + y^2 = 9 &:\ \text{Circle, center } (0, 0), \text{ radius } r = 3 \cr
\frac{x^2}{16} + \frac{y^2}{9} = 1 &:\ \text{Ellipse, center } (0, 0), \text{ semiaxes } a = 4 \text{ and } b = 3 \cr
y^2 = 8x &:\ \text{Parabola, vertex } (0, 0), \text{ opening right along } +x \cr
\frac{x^2}{9} - \frac{y^2}{4} = 1 &:\ \text{Hyperbola, center } (0, 0), \text{ vertices } (\pm 3, 0), \text{ asymptotes } y = \pm \frac{2}{3}x
\end{aligned}
}
$$