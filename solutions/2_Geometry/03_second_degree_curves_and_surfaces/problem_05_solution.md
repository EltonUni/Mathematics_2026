# Exercise 5. Hyperbola and Asymptotes

## Given

Consider the canonical equation of a hyperbola in $\mathbb{R}^2$:

$$\frac{x^2}{16} - \frac{y^2}{9} = 1.$$

## Problem statement

For

$$\frac{x^2}{16} - \frac{y^2}{9} = 1,$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

---

## Step 1: Mechanism — Reading Hyperbola Vertices and Asymptotes from Canonical Form

A standard hyperbola centered at the origin $(0, 0)$ whose transverse axis lies along the $x$-axis has the canonical equation

$$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1, \qquad a > 0, \quad b > 0.$$

We extract its vertices, asymptotes, and global shape directly from $a$ and $b$:

**1. Intercepts with the $x$-axis (vertices):**
Setting $y = 0$ yields $\frac{x^2}{a^2} = 1 \implies x^2 = a^2 \implies x = \pm a$, giving the two vertices $(-a, 0)$ and $(a, 0)$. Setting $x = 0$ yields $-\frac{y^2}{b^2} = 1$, which has no real solutions, so there are no $y$-intercepts and the curve consists of two separate branches in the regions $x \le -a$ and $x \ge a$.

**2. Equations of the asymptotes:**
Replacing the $1$ on the right-hand side with $0$ factors into the two intersecting lines that bound the branches:

$$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 0 \iff \left(\frac{x}{a} - \frac{y}{b}\right)\left(\frac{x}{a} + \frac{y}{b}\right) = 0 \iff y = \pm \frac{b}{a} x.$$

**3. Asymptotic behavior for large $\vert{}x\vert{}$:**
Solving $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ explicitly for $y$ shows how the hyperbola approaches the lines $y = \pm \frac{b}{a} x$ as $\vert{}x\vert{} \to \infty$.

---

## Step 2: Find the Intercepts with the $x$-Axis

Compare $\frac{x^2}{16} - \frac{y^2}{9} = 1$ with $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$:

$$a^2 = 16 \implies a = \sqrt{16} = 4, \qquad b^2 = 9 \implies b = \sqrt{9} = 3.$$

To find the $x$-axis intercepts, set $y = 0$:

$$\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies \frac{x^2}{16} = 1 \implies x^2 = 16 \implies x = \pm 4.$$

Therefore, the intercepts with the $x$-axis (the vertices of the hyperbola) are:

$$(-4, 0) \qquad \text{and} \qquad (4, 0).$$

**Verification:** Substituting $(\pm 4, 0)$ gives $\frac{(\pm 4)^2}{16} - \frac{0^2}{9} = \frac{16}{16} - 0 = 1$. $\checkmark$

(Note that setting $x = 0$ gives $-\frac{y^2}{9} = 1 \implies y^2 = -9$, confirming there are no $y$-axis intercepts.)

Therefore:

$$\boxed{x\text{-intercepts: } (-4, 0) \text{ and } (4, 0)}$$

---

## Step 3: Find the Equations of the Asymptotes

Set the left-hand side equal to $0$ (or apply $y = \pm \frac{b}{a} x$ with $a = 4$ and $b = 3$):

$$\frac{x^2}{16} - \frac{y^2}{9} = 0 \implies \frac{y^2}{9} = \frac{x^2}{16} \implies y^2 = \frac{9}{16} x^2 \implies y = \pm \frac{3}{4} x.$$

This gives two straight lines passing through the center $(0, 0)$ with slopes $\frac{3}{4}$ and $-\frac{3}{4}$:

$$y = \frac{3}{4} x \qquad \text{and} \qquad y = -\frac{3}{4} x.$$

Therefore, the asymptotes are:

$$\boxed{y = \frac{3}{4} x \qquad \text{and} \qquad y = -\frac{3}{4} x}$$

---

## Step 4: Sketch of the Hyperbola and Its Asymptotes

The central guiding rectangle has corners at $(\pm 4, \pm 3)$, its diagonals are the asymptotes $y = \pm \frac{3}{4} x$, and the two branches of the hyperbola touch the $x$-axis at $(-4, 0)$ and $(4, 0)$ before approaching the asymptotes:

```text
                  y
            \     ^     /
             \    |    /   y = (3/4)x
         '.   \   |   /   .'
           '.  \  |  /  .'
    ---------+-+--+--+-+---------> x
         (-4,0) (0,0) (4,0)
           .'  /  |  \  '.
         .'   /   |   \   '.
             /    |    \   y = -(3/4)x
            /     |     \
```

---

## Step 5: Why the Asymptotes Describe the Behavior Far from the Center

To see precisely why the curve hugs the lines $y = \pm \frac{3}{4} x$ far from the origin $(0, 0)$, solve $\frac{x^2}{16} - \frac{y^2}{9} = 1$ explicitly for $y$ in the region $|x| \ge 4$:

$$
\frac{y^2}{9} = \frac{x^2}{16} - 1 \implies y^2 = \frac{9}{16} x^2 \left(1 - \frac{16}{x^2}\right) \implies y = \pm \frac{3}{4} |x| \sqrt{1 - \frac{16}{x^2}} = \pm \frac{3}{4} x \sqrt{1 - \frac{16}{x^2}}.
$$

**1. Relative behavior as $|x| \to \infty$:**
When $|x|$ is very large (far from the center), the fraction $\frac{16}{x^2}$ becomes negligible compared to $1$ ($\frac{16}{x^2} \to 0$). Consequently, the factor $\sqrt{1 - \frac{16}{x^2}}$ approaches $1$, so the constant $1$ on the right-hand side of $\frac{x^2}{16} - \frac{y^2}{9} = 1$ becomes insignificant relative to the large terms $\frac{x^2}{16}$ and $\frac{y^2}{9}$.

**2. Vertical gap vanishes as $|x| \to \infty$:**
For $x \ge 4$, the vertical distance between the upper right branch $y = \frac{3}{4} x \sqrt{1 - \frac{16}{x^2}}$ and the asymptote $y = \frac{3}{4} x$ is

$$
\Delta y(x) = \frac{3}{4} x \left(1 - \sqrt{1 - \frac{16}{x^2}}\right) = \frac{3}{4} x \cdot \frac{\frac{16}{x^2}}{1 + \sqrt{1 - \frac{16}{x^2}}} = \frac{12}{x\left(1 + \sqrt{1 - \frac{16}{x^2}}\right)}.
$$

As $x \to \infty$, the denominator grows without bound, so $\Delta y(x) \to 0$ (specifically, $\Delta y(x) \approx \frac{6}{x}$). By symmetry, the same convergence holds in all four quadrants: the branches approach the asymptotes arbitrarily closely without ever intersecting them.

---

## Summary Table

| Feature / Property | Formula / Method | Calculation | Result |
|---|---|---|---|
| Transverse & conjugate semiaxes | Compare with $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ | $a = \sqrt{16} = 4$, $b = \sqrt{9} = 3$ | $a = 4$, $b = 3$ |
| $x$-axis intercepts (vertices) | Set $y = 0$ in $\frac{x^2}{16} - \frac{y^2}{9} = 1$ | $\frac{x^2}{16} = 1 \implies x = \pm 4$ | $(-4, 0)$ and $(4, 0)$ |
| $y$-axis intercepts | Set $x = 0$ in $\frac{x^2}{16} - \frac{y^2}{9} = 1$ | $-\frac{y^2}{9} = 1 \implies y^2 = -9$ | None (no real solutions) |
| Asymptotes | Solve $\frac{x^2}{16} - \frac{y^2}{9} = 0$, or $y = \pm \frac{b}{a}x$ | $y^2 = \frac{9}{16}x^2 \implies y = \pm \frac{3}{4}x$ | $y = \frac{3}{4}x$ and $y = -\frac{3}{4}x$ |
| Global behavior for large $\lvert x \rvert$ | $y = \pm \frac{3}{4}x\sqrt{1 - \frac{16}{x^2}}$ | As $\lvert x \rvert \to \infty$, $\frac{16}{x^2} \to 0$ and gap $\approx \frac{6}{\lvert x \rvert} \to 0$ | Branches hug $y = \pm \frac{3}{4}x$ |

---

## Final answer

$$
\boxed{
x\text{-intercepts: } (-4, 0),\ (4, 0), \qquad
\text{Asymptotes: } y = \frac{3}{4}x,\ y = -\frac{3}{4}x
}
$$

- **Intercepts with the $x$-axis:** $(-4, 0)$ and $(4, 0)$, obtained by setting $y = 0$.
- **Asymptotes:** $y = \frac{3}{4} x$ and $y = -\frac{3}{4} x$, obtained from $\frac{x^2}{16} - \frac{y^2}{9} = 0$.
- **Behavior far from the center:** Solving for $y$ gives $y = \pm \frac{3}{4} x \sqrt{1 - \frac{16}{x^2}}$; as $|x| \to \infty$, $\frac{16}{x^2} \to 0$, so the vertical distance between the hyperbola and the lines $y = \pm \frac{3}{4} x$ shrinks like $\frac{6}{|x|} \to 0$.