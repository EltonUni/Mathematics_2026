# Exercise 9. Distances

## Given

Consider the following two point-to-hyperplane configurations:

1. **In two dimensions:** Point $P = (2, 3)$ and line $L: 3x + 4y - 10 = 0$ in $\mathbb{R}^2$.
2. **In three dimensions:** Point $Q = (2, -1, 3)$ and plane $\Pi: 2x - 2y + z - 4 = 0$ in $\mathbb{R}^3$.

## Problem statement

Compute:

1. the distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$,
2. the distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$.

Compare the two formulas and explain their common connection with the normal direction.

---

## Step 1: Mechanism — Unified Distance Formula via the Normal Direction

Both a line in $\mathbb{R}^2$, given by $Ax + By + C = 0$, and a plane in $\mathbb{R}^3$, given by $Ax + By + Cz + D = 0$, are codimension-1 **affine hyperplanes** defined by a nonzero normal vector $n$ and a scalar constant:

**1. Point-to-line distance in two dimensions:**
For a point $P = (x_0, y_0)$ and a line $L: Ax + By + C = 0$ in $\mathbb{R}^2$ with normal vector $n_L = (A, B) \neq (0, 0)$, the shortest distance is

$$
d(P, L) = \frac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}} = \frac{|n_L \cdot P + C|}{\lVert n_L \rVert}.
$$

**2. Point-to-plane distance in three dimensions:**
For a point $Q = (x_0, y_0, z_0)$ and a plane $\Pi: Ax + By + Cz + D = 0$ in $\mathbb{R}^3$ with normal vector $n_\Pi = (A, B, C) \neq (0, 0, 0)$, the shortest distance is

$$
d(Q, \Pi) = \frac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^2 + B^2 + C^2}} = \frac{|n_\Pi \cdot Q + D|}{\lVert n_\Pi \rVert}.
$$

---

## Step 2: Distance from $P = (2, 3)$ to the Line $3x + 4y - 10 = 0$

Identify the coefficients of $L: 3x + 4y - 10 = 0$ and the coordinates of $P = (2, 3)$:

$$
A = 3, \qquad B = 4, \qquad C = -10, \qquad n_L = (3, 4), \qquad (x_0, y_0) = (2, 3).
$$

**1. Evaluate the numerator by substituting $P$ into the line expression:**

$$
|Ax_0 + By_0 + C| = |3(2) + 4(3) - 10| = |6 + 12 - 10| = |8| = 8.
$$

**2. Evaluate the denominator as the Euclidean length of the normal vector:**

$$
\lVert n_L \rVert = \sqrt{A^2 + B^2} = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5.
$$

**3. Divide to obtain the shortest distance:**

$$
d(P, L) = \frac{8}{5} = 1.6.
$$

**Independent verification via orthogonal projection:**
Choose an anchor point on $L$, such as $P_0 = (2, 1)$, which satisfies $3(2) + 4(1) - 10 = 0$. Forming $\overrightarrow{P_0 P} = P - P_0 = (2 - 2,\ 3 - 1) = (0, 2)$ and using the unit normal

$$
\hat{n}_L = \frac{n_L}{\lVert n_L \rVert} = \left(\frac{3}{5},\ \frac{4}{5}\right),
$$

the orthogonal projection gives:

$$
d(P, L) = |\overrightarrow{P_0 P} \cdot \hat{n}_L| = \left|(0, 2) \cdot \left(\frac{3}{5},\ \frac{4}{5}\right)\right| = \left|0 + \frac{8}{5}\right| = \frac{8}{5}. \quad \checkmark
$$

Therefore:

$$
\boxed{d(P, L) = \frac{8}{5}}
$$

In decimal form, this distance is $1.6$.

---

## Step 3: Distance from $Q = (2, -1, 3)$ to the Plane $2x - 2y + z - 4 = 0$

Identify the coefficients of $\Pi: 2x - 2y + z - 4 = 0$ and the coordinates of $Q = (2, -1, 3)$:

$$
A = 2, \qquad B = -2, \qquad C = 1, \qquad D = -4, \qquad n_\Pi = (2, -2, 1), \qquad (x_0, y_0, z_0) = (2, -1, 3).
$$

**1. Evaluate the numerator by substituting $Q$ into the plane expression:**

$$
|Ax_0 + By_0 + Cz_0 + D| = |2(2) - 2(-1) + 1(3) - 4| = |4 + 2 + 3 - 4| = |5| = 5.
$$

**2. Evaluate the denominator as the Euclidean length of the normal vector:**

$$
\lVert n_\Pi \rVert = \sqrt{A^2 + B^2 + C^2} = \sqrt{2^2 + (-2)^2 + 1^2} = \sqrt{4 + 4 + 1} = \sqrt{9} = 3.
$$

**3. Divide to obtain the shortest distance:**

$$
d(Q, \Pi) = \frac{5}{3}.
$$

**Independent verification via orthogonal projection:**
Choose an anchor point on $\Pi$, such as $Q_0 = (2, 0, 0)$, which satisfies $2(2) - 2(0) + 0 - 4 = 0$. Forming $\overrightarrow{Q_0 Q} = Q - Q_0 = (2 - 2,\ -1 - 0,\ 3 - 0) = (0, -1, 3)$ and using the unit normal

$$
\hat{n}_\Pi = \frac{n_\Pi}{\lVert n_\Pi \rVert} = \left(\frac{2}{3},\ -\frac{2}{3},\ \frac{1}{3}\right),
$$

the orthogonal projection gives:

$$
d(Q, \Pi) = |\overrightarrow{Q_0 Q} \cdot \hat{n}_\Pi| = \left|(0, -1, 3) \cdot \left(\frac{2}{3},\ -\frac{2}{3},\ \frac{1}{3}\right)\right| = \left|0 + \frac{2}{3} + \frac{3}{3}\right| = \frac{5}{3}. \quad \checkmark
$$

Therefore:

$$
\boxed{d(Q, \Pi) = \frac{5}{3}}
$$

---

## Step 4: Comparison of the Two Formulas and Connection with the Normal Direction

### 1. Structural comparison of the two formulas

Both formulas are instances of a single dimension-independent vector formula for the distance from a point $X$ to an affine hyperplane $H: n \cdot X + c = 0$:

$$
d(X, H) = \frac{|n \cdot X + c|}{\lVert n \rVert}.
$$

- **In $\mathbb{R}^2$ for a line:** $X = (x_0, y_0)$, $n = (A, B)$, and $c = C$, giving two terms in the numerator and two squared components under the square root.
- **In $\mathbb{R}^3$ for a plane:** $X = (x_0, y_0, z_0)$, $n = (A, B, C)$, and $c = D$, adding the third coordinate $z_0$ and normal component $C$.

### 2. Common geometric connection with the normal direction

**1. Shortest distance is measured strictly perpendicular to the object:**
The closest point on a line in $\mathbb{R}^2$ or a plane in $\mathbb{R}^3$ to an external point $X$ is the foot of the perpendicular dropped from $X$. That perpendicular segment runs parallel to the normal vector $n$.

**2. Orthogonal projection onto the unit normal:**
Let $X_0$ be any point lying on the line or plane, so $n \cdot X_0 + c = 0$, meaning $c = -n \cdot X_0$. Rewriting the numerator gives:

$$
|n \cdot X + c| = |n \cdot X - n \cdot X_0| = |n \cdot (X - X_0)| = |n \cdot \overrightarrow{X_0 X}|.
$$

Dividing by $\lVert n \rVert$ normalizes $n$ into the unit normal vector $\hat{n} = \frac{n}{\lVert n \rVert}$:

$$
d(X, H) = \left|\overrightarrow{X_0 X} \cdot \frac{n}{\lVert n \rVert}\right| = |\overrightarrow{X_0 X} \cdot \hat{n}|.
$$

Thus, both formulas compute the exact same geometric quantity: the length of the orthogonal projection of $\overrightarrow{X_0 X}$ onto the normal direction.

**3. Normalization ensures scale invariance:**
Multiplying a line or plane equation by any nonzero constant $k$ scales both the numerator $|n \cdot X + c|$ and the normal norm $\lVert n \rVert$ by $|k|$, leaving the ratio $\frac{|n \cdot X + c|}{\lVert n \rVert}$ unchanged.

---

## Summary Table

| Problem | Point and Equation | Normal Vector $n$ | Numerator | Denominator | Distance |
|---|---|---|---|---|---|
| 1. Point to line in $\mathbb{R}^2$ | $P = (2, 3)$, $3x + 4y - 10 = 0$ | $(3, 4)$ | $\lvert 3(2) + 4(3) - 10 \rvert = 8$ | $\sqrt{3^2 + 4^2} = 5$ | $\frac{8}{5}$, or $1.6$ |
| 2. Point to plane in $\mathbb{R}^3$ | $Q = (2, -1, 3)$, $2x - 2y + z - 4 = 0$ | $(2, -2, 1)$ | $\lvert 2(2) - 2(-1) + 1(3) - 4 \rvert = 5$ | $\sqrt{2^2 + (-2)^2 + 1^2} = 3$ | $\frac{5}{3}$ |

---

## Final answer

$$
\boxed{
d(P, L) = \frac{8}{5}, \qquad
d(Q, \Pi) = \frac{5}{3}
}
$$

- **Point-to-line distance:** $d(P, L) = \frac{|3(2) + 4(3) - 10|}{\sqrt{3^2 + 4^2}} = \frac{8}{5} = 1.6$.
- **Point-to-plane distance:** $d(Q, \Pi) = \frac{|2(2) - 2(-1) + 1(3) - 4|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \frac{5}{3}$.
- **Unified geometric meaning:** Both formulas are instances of $d(X, H) = \frac{|n \cdot X + c|}{\lVert n \rVert} = |\overrightarrow{X_0 X} \cdot \hat{n}|$, which measures the length of the orthogonal projection of any displacement vector $\overrightarrow{X_0 X}$, starting from a point $X_0$ on the line or plane, onto the unit normal vector $\hat{n} = \frac{n}{\lVert n \rVert}$.