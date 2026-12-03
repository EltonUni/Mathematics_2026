# Exercise 3. Plane Through a Point with a Given Normal Vector

## Given

Consider the point $P$ and normal vector $n$ in $\mathbb{R}^3$:

$$
P = (1, -2, 3), \qquad n = (2, 1, -1).
$$

## Problem statement

Find the equation of the plane through $P = (1, -2, 3)$ and perpendicular to $n = (2, 1, -1)$. Check the result by substituting the point $P$ and explain the role of the normal vector.

---

## Step 1: Mechanism — Point-Normal Construction of a Plane in $\mathbb{R}^3$

A plane $\Pi$ in three-dimensional space $\mathbb{R}^3$ is uniquely determined by an anchor point $P_0 = (x_0, y_0, z_0) \in \Pi$ and a nonzero normal vector $n = (A, B, C)$ perpendicular to the plane:

**1. Geometric orthogonality condition:** A point $X = (x, y, z) \in \mathbb{R}^3$ lies on the plane $\Pi$ if and only if the in-plane displacement vector $\overrightarrow{P_0 X} = X - P_0 = (x - x_0,\ y - y_0,\ z - z_0)$ is perpendicular to $n$:

$$
n \cdot \overrightarrow{P_0 X} = 0.
$$

**2. Component form:** Expanding the dot product gives the point-normal equation:

$$
A(x - x_0) + B(y - y_0) + C(z - z_0) = 0.
$$

**3. General Cartesian form:** Distributing and collecting constants yields the standard linear equation in three variables:

$$
Ax + By + Cz + D = 0 \qquad \text{or equivalently} \qquad Ax + By + Cz = d, \quad d = n \cdot P_0 = -D.
$$

---

## Step 2: Construct the Equation of the Plane

First verify that $n = (2, 1, -1)$ is a nonzero vector so it defines a valid normal direction:

$$
\lVert n \rVert = \sqrt{2^2 + 1^2 + (-1)^2} = \sqrt{4 + 1 + 1} = \sqrt{6} \neq 0.
$$

Let $X = (x, y, z)$ be an arbitrary point on the plane $\Pi$. Form the displacement vector from $P = (1, -2, 3)$ to $X$:

$$
\overrightarrow{PX} = X - P = (x - 1,\ y - (-2),\ z - 3) = (x - 1,\ y + 2,\ z - 3).
$$

Apply the orthogonality condition $n \cdot \overrightarrow{PX} = 0$:

$$
(2, 1, -1) \cdot (x - 1,\ y + 2,\ z - 3) = 0,
$$

which gives the point-normal equation:

$$
2(x - 1) + 1(y + 2) - 1(z - 3) = 0.
$$

Expand the parentheses and combine like terms to obtain the general Cartesian form:

$$
2x - 2 + y + 2 - z + 3 = 0 \iff 2x + y - z + 3 = 0.
$$

Equivalently, moving the constant to the right-hand side gives $2x + y - z = -3$.

Therefore, the equation of the plane is:

$$
\boxed{2x + y - z + 3 = 0}
$$

In shifted-constant form, this is equivalently written as $2x + y - z = -3$.

---

## Step 3: Check the Result by Substituting $P = (1, -2, 3)$

Substitute $x = 1$, $y = -2$, and $z = 3$ into the general equation $2x + y - z + 3 = 0$:

$$
2(1) + (-2) - 3 + 3 = 2 - 2 - 3 + 3 = 0. \quad \checkmark
$$

Equivalently, checking $2x + y - z = -3$ gives:

$$
2(1) + (-2) - 3 = 2 - 2 - 3 = -3. \quad \checkmark
$$

The coordinates of $P$ satisfy the equation identically, confirming that $P = (1, -2, 3)$ lies on the plane.

---

## Step 4: Role of the Normal Vector $n = (2, 1, -1)$

The normal vector $n = (2, 1, -1)$ governs the plane in three key ways:

**1. Determines the plane's orientation in space:**
Infinitely many planes pass through the single point $P = (1, -2, 3)$. Requiring $n \cdot \overrightarrow{PX} = 0$ selects the unique plane through $P$ whose every in-plane direction is perpendicular to $n = (2, 1, -1)$.

**2. Appears directly as the variable coefficients:**
In the general equation $Ax + By + Cz + D = 0$, the coefficients $(A, B, C) = (2, 1, -1)$ are precisely the components of $n$. Any nonzero scalar multiple $k n = (2k, k, -k)$, where $k \neq 0$, points along the same normal line and produces an equivalent equation for the exact same plane.

**3. Separates orientation from position:**
The normal vector $n$ fixes the tilt of the plane, while the anchor point $P$ fixes its position via $d = n \cdot P = (2, 1, -1) \cdot (1, -2, 3) = -3$. Varying the constant term while keeping $(2, 1, -1)$ fixed generates the entire family of parallel planes.

---

## Summary Table

| Item | Formula / Method | Calculation | Result |
|---|---|---|---|
| Displacement vector $\overrightarrow{PX}$ | $X - P$ | $(x - 1,\ y - (-2),\ z - 3)$ | $(x - 1,\ y + 2,\ z - 3)$ |
| Point-normal equation | $n \cdot \overrightarrow{PX} = 0$ | $2(x - 1) + 1(y + 2) - 1(z - 3) = 0$ | $2(x - 1) + (y + 2) - (z - 3) = 0$ |
| General Cartesian form | Expand and simplify | $2x - 2 + y + 2 - z + 3 = 0$ | $2x + y - z + 3 = 0$, or $2x + y - z = -3$ |
| Point verification at $P$ | Substitute $(1, -2, 3)$ | $2(1) + (-2) - 3 + 3$ | $0$ ✓ |

---

## Final answer

$$
\boxed{2x + y - z + 3 = 0}
$$

- **Equivalent shifted-constant form:** $2x + y - z = -3$.
- **Verification:** Substituting $P = (1, -2, 3)$ yields $2(1) + (-2) - 3 + 3 = 0$, confirming that $P$ lies on the plane.
- **Role of the normal vector:** $n = (2, 1, -1)$ uniquely fixes the plane's orientation in $\mathbb{R}^3$ because every vector in the plane is perpendicular to $n$, and its components provide the coefficients $(2, 1, -1)$ of $x$, $y$, and $z$ in the Cartesian equation, while the point $P$ determines the constant term via $n \cdot P = -3$.