# Exercise 4. Parabola

## Given

Consider the canonical equation of a parabola in $\mathbb{R}^2$:

$$y^2 = 12x.$$

## Problem statement

For

$$y^2 = 12x,$$

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $x = 3$ and use them to make a sketch.

---

## Step 1: Mechanism — Reading Parabola Geometry from Canonical Form

A standard parabola with vertex at the origin $(0, 0)$ and a horizontal axis of symmetry has the canonical equation

$$y^2 = 4px, \qquad p \neq 0.$$

We read its geometric features directly from the squared variable and the focal parameter $p$:

**1. Vertex:**
Because neither $x$ nor $y$ is shifted, the turning point (vertex) lies at $V = (0, 0)$.

**2. Axis of symmetry:**
Because $y$ appears only through $y^2$, replacing $y$ with $-y$ leaves the equation unchanged. Therefore, the curve is symmetric about the horizontal line $y = 0$ (the $x$-axis).

**3. Opening direction:**
Solving for $x$ gives $x = \frac{y^2}{4p}$. Since $y^2 \ge 0$ for all real $y$, the sign of $p$ determines which half-plane contains the curve:
- If $p > 0$, then $x \ge 0$, so the parabola opens **to the right** (in the positive $x$-direction).
- If $p < 0$, then $x \le 0$, so the parabola opens **to the left** (in the negative $x$-direction).

**4. Focus and directrix:**
The focus lies on the axis of symmetry at $F = (p, 0)$, and the directrix is the vertical line $x = -p$.

---

## Step 2: Identify the Vertex, Axis of Symmetry, and Opening Direction

Compare the given equation $y^2 = 12x$ directly with the canonical form $y^2 = 4px$:

$$4p = 12 \implies p = \frac{12}{4} = 3.$$

From this comparison, we read off the key features:

- **Vertex:** $V = (0, 0)$, because the equation is in unshifted canonical form $y^2 = 12x$ and passes through $(0, 0)$.
- **Axis of symmetry:** The **$x$-axis** (equation $y = 0$), because replacing $y$ with $-y$ gives $(-y)^2 = y^2 = 12x$.
- **Opening direction:** **To the right** (positive $x$-direction), because $p = 3 > 0$ and $x = \frac{y^2}{12} \ge 0$ for every real value of $y$.
- **Additional focal elements:** Focus at $F = (3, 0)$ and directrix $x = -3$.
- **Domain and range:** $x \in [0, \infty)$ and $y \in (-\infty, \infty)$.

Therefore:

$$\boxed{ \text{Vertex: } (0, 0), \qquad \text{Axis of symmetry: } y = 0\ (x\text{-axis}), \qquad \text{Opening direction: right } (+x) }$$

---

## Step 3: Find Points on the Parabola for $x = 3$

Substitute $x = 3$ into $y^2 = 12x$:

$$y^2 = 12(3) = 36.$$

Take the square root of both sides:

$$y = \pm \sqrt{36} = \pm 6.$$

This yields two symmetric points on the parabola at $x = 3$, which are the endpoints of the latus rectum passing through the focus $F = (3, 0)$:

$$P_1 = (3, 6) \qquad \text{and} \qquad P_2 = (3, -6).$$

**Verification in $y^2 = 12x$:**
- At $P_1 = (3, 6)$: $6^2 = 36$ and $12(3) = 36$. $\checkmark$
- At $P_2 = (3, -6)$: $(-6)^2 = 36$ and $12(3) = 36$. $\checkmark$

Therefore, the points for $x = 3$ are:

$$\boxed{(3, 6) \qquad \text{and} \qquad (3, -6)}$$

---

## Step 4: Sketch of the Parabola

Using the vertex $V = (0, 0)$, the horizontal axis of symmetry $y = 0$, and the two symmetric guide points $P_1 = (3, 6)$ and $P_2 = (3, -6)$, the parabola opens smoothly to the right:

```text
               y
               ^           . P1(3,6)
               |         .'
               |       .'
               |     .'
      ---------+----+--------------> x
             V(0,0) | F(3,0)
               |     '.
               |       '.
               |         '.
               |           ' P2(3,-6)
```

---

## Summary Table

| Feature / Property | Formula / Method | Calculation | Result |
|---|---|---|---|
| Focal parameter $p$ | Compare $y^2 = 12x$ with $y^2 = 4px$ | $4p = 12 \implies p = 3$ | $p = 3$ |
| Vertex | Unshifted form $(x - 0)^2, (y - 0)^2$ | $(0, 0)$ satisfies $0^2 = 12(0)$ | $V = (0, 0)$ |
| Axis of symmetry | Symmetry under $y \mapsto -y$ | $(-y)^2 = y^2 = 12x$ | $y = 0$ ($x$-axis) |
| Opening direction | Sign of $p$ in $x = \frac{y^2}{4p}$ | $p = 3 > 0 \implies x \ge 0$ | Opens to the right ($+x$) |
| Points at $x = 3$ | Substitute $x = 3$ into $y^2 = 12x$ | $y^2 = 36 \implies y = \pm 6$ | $(3, 6)$ and $(3, -6)$ |

---

## Final answer

$$
\boxed{
\text{Vertex: } (0, 0), \qquad
\text{Axis of symmetry: } y = 0, \qquad
\text{Opens: right}, \qquad
\text{Points at } x = 3:\ (3, 6),\ (3, -6)
}
$$

- **Vertex:** $(0, 0)$.
- **Axis of symmetry:** The $x$-axis ($y = 0$).
- **Opening direction:** To the right (in the positive $x$-direction), since $p = 3 > 0$.
- **Points for $x = 3$:** $(3, 6)$ and $(3, -6)$, obtained from $y^2 = 12(3) = 36$.