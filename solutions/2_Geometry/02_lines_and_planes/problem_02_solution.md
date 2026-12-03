# Exercise 2. A Line in Space

## Given

Consider the line $L$ in $\mathbb{R}^3$ given in vector-parametric form:

$$
L: (x, y, z) = (2, -1, 3) + t(1, 2, -2), \qquad t \in \mathbb{R}.
$$

## Problem statement

For the line $L: (x, y, z) = (2, -1, 3) + t(1, 2, -2)$:

1. State a point on the line and its direction vector.
2. Check whether $P = (4, 3, -1)$ lies on $L$.
3. Find the point corresponding to $t = -1$.

---

## Step 1: Mechanism — Vector-Parametric Form of a Line in $\mathbb{R}^3$

A line $L$ in three-dimensional space $\mathbb{R}^3$ is completely determined by an anchor point $P_0 = (x_0, y_0, z_0) \in L$ and a nonzero direction vector $v = (v_1, v_2, v_3)$:

$$
(x, y, z) = (x_0, y_0, z_0) + t(v_1, v_2, v_3), \qquad t \in \mathbb{R}.
$$

Writing out the three coordinates separately gives the scalar parametric equations:

$$
\begin{cases}
x = x_0 + v_1 t,\cr
y = y_0 + v_2 t,\cr
z = z_0 + v_3 t,
\end{cases}
\qquad t \in \mathbb{R}.
$$

**Key geometric interpretations:**

- **Point + direction:** Setting $t = 0$ recovers the base point $P_0 = (x_0, y_0, z_0)$. Varying $t$ moves along the line by $t$ multiples of the step vector $v$.
- **Point-membership test:** A point $P = (x_P, y_P, z_P)$ lies on $L$ if and only if there exists a single real number $t \in \mathbb{R}$ that satisfies all three coordinate equations simultaneously—equivalently, $\overrightarrow{P_0 P} = P - P_0$ is a scalar multiple of $v$.

---

## Step 2: Identify a Point on the Line and Its Direction Vector

Comparing $L: (x, y, z) = (2, -1, 3) + t(1, 2, -2)$ directly with $(x, y, z) = P_0 + t v$:

**1. A point on the line, obtained by setting $t = 0$:**

$$
P_0 = (2, -1, 3).
$$

**2. Direction vector:**

$$
v = (1, 2, -2).
$$

Since $\lVert v \rVert = \sqrt{1^2 + 2^2 + (-2)^2} = \sqrt{9} = 3 \neq 0$, the vector $v$ is nonzero, so $L$ is a well-defined line in $\mathbb{R}^3$.

Therefore:

$$
\boxed{P_0 = (2, -1, 3), \qquad v = (1, 2, -2)}
$$

---

## Step 3: Check Whether $P = (4, 3, -1)$ Lies on $L$

Write the scalar parametric equations of $L$:

$$
\begin{cases}
x = 2 + t,\cr
y = -1 + 2t,\cr
z = 3 - 2t.
\end{cases}
$$

Substitute the coordinates of $P = (4, 3, -1)$ into each equation and solve for $t$:

**1. First coordinate, $x = 4$:**

$$
2 + t = 4 \implies t = 4 - 2 = 2.
$$

**2. Second coordinate, $y = 3$:**

$$
-1 + 2t = 3 \implies 2t = 4 \implies t = 2.
$$

**3. Third coordinate, $z = -1$:**

$$
3 - 2t = -1 \implies -2t = -4 \implies t = 2.
$$

All three equations yield the exact same parameter value $t = 2$.

**Direct verification:** Substituting $t = 2$ back into the vector equation of $L$ gives:

$$
(2, -1, 3) + 2(1, 2, -2) = (2 + 2,\ -1 + 4,\ 3 - 4) = (4, 3, -1) = P. \quad \checkmark
$$

Geometrically, $\overrightarrow{P_0 P} = P - P_0 = (4 - 2,\ 3 - (-1),\ -1 - 3) = (2, 4, -4) = 2(1, 2, -2) = 2v$, confirming that $\overrightarrow{P_0 P}$ is parallel to $v$.

Therefore, **yes**, the point $P = (4, 3, -1)$ lies on $L$ at parameter value $t = 2$.

---

## Step 4: Find the Point Corresponding to $t = -1$

Substitute $t = -1$ into the vector-parametric equation of $L$:

$$
Q = (2, -1, 3) + (-1)(1, 2, -2).
$$

Multiply the direction vector by $-1$ and add component by component:

$$
Q = (2, -1, 3) + (-1, -2, 2) = (2 - 1,\ -1 - 2,\ 3 + 2) = (1, -3, 5).
$$

**Coordinate check:**

- $x = 2 + (-1) = 1$
- $y = -1 + 2(-1) = -3$
- $z = 3 - 2(-1) = 5$

Therefore, the point on $L$ corresponding to $t = -1$ is:

$$
\boxed{Q = (1, -3, 5)}
$$

---

## Summary Table

| Item | Method / Parameter | Calculation | Result |
|---|---|---|---|
| Point on $L$ | Anchor point at $t = 0$ | $(2, -1, 3) + 0(1, 2, -2)$ | $P_0 = (2, -1, 3)$ |
| Direction vector | Coefficient of $t$ | $(1, 2, -2)$ with $\lVert v \rVert = 3 \neq 0$ | $v = (1, 2, -2)$ |
| Does $P = (4, 3, -1)$ lie on $L$? | Solve $P_0 + t v = P$ | $t = 2$ in all 3 coordinates | **Yes**, at $t = 2$ ✓ |
| Point at $t = -1$ | Substitute $t = -1$ | $(2, -1, 3) - (1, 2, -2)$ | $Q = (1, -3, 5)$ |

---

## Final answer

$$
\boxed{
\text{Point on } L: (2, -1, 3), \qquad
\text{Direction vector: } v = (1, 2, -2), \qquad
\text{Point at } t = -1: (1, -3, 5)
}
$$

- **Point on the line:** $P_0 = (2, -1, 3)$, corresponding to $t = 0$.
- **Direction vector:** $v = (1, 2, -2)$.
- **Membership check for $P = (4, 3, -1)$:** **Yes**, $P$ lies on $L$, because $t = 2$ satisfies all three coordinate equations simultaneously.
- **Point for $t = -1$:** $(1, -3, 5)$.