# Exercise 8. Intersection Point of a Line and a Plane

## Given

Consider the line $L$ and the plane $\Pi$ in $\mathbb{R}^3$:

$$
L: (x, y, z) = (1, 0, 2) + t(1, 2, -1), \qquad t \in \mathbb{R},
$$

$$
\Pi: x + y + z = 4.
$$

## Problem statement

Find the intersection point of

$$
(x, y, z) = (1, 0, 2) + t(1, 2, -1)
$$

with the plane $x + y + z = 4$. Check the result by substituting it into both descriptions.

---

## Step 1: Mechanism — Line–Plane Intersection via Parametric Substitution

To find the intersection of a line $L: X(t) = P_0 + t v$, where $t \in \mathbb{R}$, and a plane $\Pi: n \cdot X = d$ in $\mathbb{R}^3$:

**1. Check the transversality condition:**
If the dot product $n \cdot v$ of the plane's normal vector $n$ and the line's direction vector $v$ is nonzero, the line is not parallel to the plane and must pierce it at one unique point.

**2. Convert $L$ to scalar parametric equations:**
Write the coordinates $(x, y, z)$ of a general point on $L$ in terms of the single parameter $t$:

$$
\begin{cases}
x = x_0 + v_1 t,\cr
y = y_0 + v_2 t,\cr
z = z_0 + v_3 t.
\end{cases}
$$

**3. Substitute into $\Pi$ and solve for $t$:**
Replacing $x$, $y$, and $z$ in $Ax + By + Cz = d$ yields a single linear equation in $t$. Solving for the intersection parameter $t^{\ast}$ and substituting $t^{\ast}$ back into $X(t)$ gives the unique intersection point $Q = X(t^{\ast})$.

---

## Step 2: Check for a Unique Intersection and Write Parametric Equations

Extract the anchor point $P_0$ and direction vector $v$ of $L$, together with the normal vector $n$ of $\Pi$:

$$
P_0 = (1, 0, 2), \qquad v = (1, 2, -1), \qquad n = (1, 1, 1).
$$

**1. Directional check:**

$$
n \cdot v = (1, 1, 1) \cdot (1, 2, -1) = 1(1) + 1(2) + 1(-1) = 1 + 2 - 1 = 2 \neq 0.
$$

Because $n \cdot v = 2 \neq 0$, the line is not parallel to the plane and intersects it at exactly one point.

**2. Scalar parametric equations of $L$:**

$$
\begin{cases}
x = 1 + t,\cr
y = 2t,\cr
z = 2 - t,
\end{cases}
\qquad t \in \mathbb{R}.
$$

---

## Step 3: Solve for the Parameter $t$ and Find the Intersection Point

Substitute $x = 1 + t$, $y = 2t$, and $z = 2 - t$ into the plane equation $x + y + z = 4$:

$$
(1 + t) + (2t) + (2 - t) = 4.
$$

Group the constant terms and the $t$-terms together:

$$
(1 + 2) + (1 + 2 - 1)t = 4 \iff 3 + 2t = 4.
$$

Subtract $3$ from both sides and divide by $2$:

$$
2t = 1 \implies t = \frac{1}{2}.
$$

Now substitute $t = \frac{1}{2}$ back into the parametric equations of $L$ to find the coordinates of the intersection point $Q$:

$$
x = 1 + \frac{1}{2} = \frac{3}{2}, \qquad y = 2\left(\frac{1}{2}\right) = 1, \qquad z = 2 - \frac{1}{2} = \frac{3}{2}.
$$

Therefore, the intersection point is:

$$
\boxed{Q = \left(\frac{3}{2},\ 1,\ \frac{3}{2}\right)}
$$

In decimal form, this is equivalently written as $Q = (1.5, 1, 1.5)$.

---

## Step 4: Check the Result in Both Descriptions

### 1. Check in the plane description $\Pi: x + y + z = 4$

Substitute $x = \frac{3}{2}$, $y = 1$, and $z = \frac{3}{2}$ into the left-hand side of the plane equation:

$$
x + y + z = \frac{3}{2} + 1 + \frac{3}{2} = \frac{3}{2} + \frac{2}{2} + \frac{3}{2} = \frac{8}{2} = 4. \quad \checkmark
$$

The right-hand side is $4$, confirming that $Q$ lies on the plane $\Pi$.

### 2. Check in the line description $L: (x, y, z) = (1, 0, 2) + t(1, 2, -1)$

Equate $(1 + t,\ 2t,\ 2 - t)$ to $Q = \left(\frac{3}{2},\ 1,\ \frac{3}{2}\right)$ and verify that a single parameter value $t$ satisfies all three coordinates simultaneously:

- **First coordinate:** $1 + t = \frac{3}{2} \implies t = \frac{1}{2}$.
- **Second coordinate:** $2t = 1 \implies t = \frac{1}{2}$.
- **Third coordinate:** $2 - t = \frac{3}{2} \implies t = \frac{1}{2}$.

Evaluating $L$ at $t = \frac{1}{2}$ directly confirms:

$$
(1, 0, 2) + \frac{1}{2}(1, 2, -1) = \left(1 + \frac{1}{2},\ 0 + 1,\ 2 - \frac{1}{2}\right) = \left(\frac{3}{2},\ 1,\ \frac{3}{2}\right) = Q. \quad \checkmark
$$

Since $Q$ satisfies both equations simultaneously, it is verified as the unique point of intersection.

---

## Summary Table

| Step / Check | Formula / Equation | Calculation | Result |
|---|---|---|---|
| Unique-intersection test | $n \cdot v \neq 0$ | $(1, 1, 1) \cdot (1, 2, -1) = 2 \neq 0$ | Unique intersection exists |
| Intersection parameter $t$ | $(1 + t) + 2t + (2 - t) = 4$ | $3 + 2t = 4 \implies 2t = 1$ | $t = \frac{1}{2}$ |
| Intersection point $Q$ | $(1, 0, 2) + \frac{1}{2}(1, 2, -1)$ | $\left(1 + \frac{1}{2},\ 1,\ 2 - \frac{1}{2}\right)$ | $Q = \left(\frac{3}{2},\ 1,\ \frac{3}{2}\right)$ |
| Check in plane $\Pi$ | $x + y + z = 4$ | $\frac{3}{2} + 1 + \frac{3}{2} = 4$ | Satisfied ✓ |
| Check in line $L$ | Solve $P_0 + t v = Q$ | $t = \frac{1}{2}$ in all 3 coordinates | Satisfied ✓ |

---

## Final answer

$$
\boxed{Q = \left(\frac{3}{2},\ 1,\ \frac{3}{2}\right)}
$$

- **Intersection parameter:** Substituting the parametric equations of the line into $x + y + z = 4$ yields $3 + 2t = 4$, so $t = \frac{1}{2}$.
- **Verification in both descriptions:** At $t = \frac{1}{2}$, the line produces $(1, 0, 2) + \frac{1}{2}(1, 2, -1) = \left(\frac{3}{2},\ 1,\ \frac{3}{2}\right)$, and substituting these coordinates into the plane gives $\frac{3}{2} + 1 + \frac{3}{2} = 4$.