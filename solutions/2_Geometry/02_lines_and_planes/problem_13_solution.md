# Exercise 13. Closest Point on a Plane

## Given

Consider the point $P$ and the plane $\Pi$ in $\mathbb{R}^3$:

$$
P = (3, 0, 0), \qquad \Pi: x + 2y + 2z = 4.
$$

## Problem statement

Find the point on the plane $x + 2y + 2z = 4$ closest to $P = (3, 0, 0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

---

## Step 1: Mechanism — Closest Point, Distance, and Perpendicularity

Let $P = (x_0, y_0, z_0)$ be a point in $\mathbb{R}^3$ and $\Pi: Ax + By + Cz = d$ be a plane with nonzero normal vector $n = (A, B, C)$:

**1. Closest point as the orthogonal projection:**
For any point $X \in \Pi$, the right-triangle relation $\lVert \overrightarrow{PX} \rVert^2 = \lVert \overrightarrow{PQ} \rVert^2 + \lVert \overrightarrow{QX} \rVert^2$ shows that the Euclidean distance $\lVert \overrightarrow{PX} \rVert$ is minimized uniquely at the foot $Q$ of the perpendicular dropped from $P$ to $\Pi$. Thus, the closest point $Q \in \Pi$ is the intersection of $\Pi$ with the normal line through $P$:

$$
L: X(t) = P + t n = (x_0 + At,\ y_0 + Bt,\ z_0 + Ct), \qquad t \in \mathbb{R}.
$$

**2. Shortest distance:**
Once $Q$ is found, the shortest distance from $P$ to $\Pi$ equals the length of the perpendicular segment $PQ$:

$$
d(P, \Pi) = d(P, Q) = \lVert \overrightarrow{PQ} \rVert = \frac{|Ax_0 + By_0 + Cz_0 - d|}{\sqrt{A^2 + B^2 + C^2}}.
$$

**3. Perpendicularity condition:**
The segment $PQ$ is perpendicular to $\Pi$ if and only if its direction vector $\overrightarrow{PQ} = Q - P$ is a nonzero scalar multiple of the plane's normal vector $n$, or equivalently, $\overrightarrow{PQ}$ has zero dot product with every direction vector lying in $\Pi$.

---

## Step 2: Find the Closest Point $Q$ on the Plane

Read the normal vector $n$ from $\Pi: x + 2y + 2z = 4$:

$$
n = (1, 2, 2), \qquad \lVert n \rVert = \sqrt{1^2 + 2^2 + 2^2} = \sqrt{1 + 4 + 4} = \sqrt{9} = 3 \neq 0.
$$

**1. Write the normal line $L$ passing through $P = (3, 0, 0)$:**

$$
L: (x, y, z) = (3, 0, 0) + t(1, 2, 2) \implies \begin{cases} x = 3 + t,\cr y = 2t,\cr z = 2t, \end{cases} \qquad t \in \mathbb{R}.
$$

**2. Intersect $L$ with $\Pi: x + 2y + 2z = 4$:**

Substitute $x = 3 + t$, $y = 2t$, and $z = 2t$ into the plane equation:

$$
(3 + t) + 2(2t) + 2(2t) = 4 \iff 3 + t + 4t + 4t = 4 \iff 3 + 9t = 4.
$$

Subtract $3$ from both sides and divide by $9$:

$$
9t = 1 \implies t = \frac{1}{9}.
$$

**3. Compute the coordinates of $Q$:**

Substitute $t = \frac{1}{9}$ back into the parametric equations of $L$:

$$
Q = (3, 0, 0) + \frac{1}{9}(1, 2, 2) = \left(3 + \frac{1}{9},\ \frac{2}{9},\ \frac{2}{9}\right) = \left(\frac{28}{9},\ \frac{2}{9},\ \frac{2}{9}\right).
$$

**Membership verification that $Q$ lies on $\Pi$:**

$$
x + 2y + 2z = \frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) = \frac{28 + 4 + 4}{9} = \frac{36}{9} = 4. \quad \checkmark
$$

Therefore, the point on $\Pi$ closest to $P$ is:

$$
\boxed{Q = \left(\frac{28}{9},\ \frac{2}{9},\ \frac{2}{9}\right)}
$$

---

## Step 3: Compute the Distance from $P$ to $\Pi$

### Method 1: Euclidean distance between $P$ and $Q$

Form the displacement vector $\overrightarrow{PQ} = Q - P$:

$$
\overrightarrow{PQ} = \left(\frac{28}{9} - 3,\ \frac{2}{9} - 0,\ \frac{2}{9} - 0\right) = \left(\frac{1}{9},\ \frac{2}{9},\ \frac{2}{9}\right).
$$

Compute its Euclidean norm:

$$
d(P, Q) = \lVert \overrightarrow{PQ} \rVert = \sqrt{\left(\frac{1}{9}\right)^2 + \left(\frac{2}{9}\right)^2 + \left(\frac{2}{9}\right)^2} = \sqrt{\frac{1 + 4 + 4}{81}} = \sqrt{\frac{9}{81}} = \frac{3}{9} = \frac{1}{3}.
$$

### Method 2: Point-to-plane distance formula

Using $P = (3, 0, 0)$ and $\Pi: x + 2y + 2z - 4 = 0$ directly:

$$
d(P, \Pi) = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \frac{|-1|}{\sqrt{9}} = \frac{1}{3}. \quad \checkmark
$$

Both methods agree. Therefore, the shortest distance is:

$$
\boxed{d(P, \Pi) = \frac{1}{3}}
$$

---

## Step 4: Check That the Segment $PQ$ Is Perpendicular to the Plane

**1. Collinearity with the normal vector $n$:**

Compare $\overrightarrow{PQ}$ with the plane's normal vector $n = (1, 2, 2)$:

$$
\overrightarrow{PQ} = \left(\frac{1}{9},\ \frac{2}{9},\ \frac{2}{9}\right) = \frac{1}{9}(1, 2, 2) = \frac{1}{9} n.
$$

Because $\overrightarrow{PQ}$ is a nonzero scalar multiple of $n$, the segment $PQ$ is parallel to the normal direction and therefore perpendicular to the plane $\Pi$.

**2. Orthogonality to two linearly independent in-plane vectors:**

Choose three non-collinear points on $\Pi: x + 2y + 2z = 4$:

$$
A = (4, 0, 0), \qquad B = (0, 2, 0), \qquad C = (0, 0, 2).
$$

Each point satisfies $x + 2y + 2z = 4$, so the displacement vectors

$$
u = \overrightarrow{AB} = B - A = (-4, 2, 0), \qquad v = \overrightarrow{AC} = C - A = (-4, 0, 2)
$$

are linearly independent and span all directions in $\Pi$. Taking dot products with $\overrightarrow{PQ}$ gives:

$$
\overrightarrow{PQ} \cdot u = \left(\frac{1}{9},\ \frac{2}{9},\ \frac{2}{9}\right) \cdot (-4, 2, 0) = \frac{-4 + 4 + 0}{9} = 0, \quad \checkmark
$$

$$
\overrightarrow{PQ} \cdot v = \left(\frac{1}{9},\ \frac{2}{9},\ \frac{2}{9}\right) \cdot (-4, 0, 2) = \frac{-4 + 0 + 4}{9} = 0. \quad \checkmark
$$

Because $\overrightarrow{PQ}$ is orthogonal to two linearly independent vectors in $\Pi$, the segment $PQ$ is perpendicular to every line in $\Pi$ passing through $Q$.

---

## Summary Table

| Item / Check | Formula / Method | Calculation | Result |
|---|---|---|---|
| Normal line $L$ through $P$ | $P + t n$, $t \in \mathbb{R}$ | $(3, 0, 0) + t(1, 2, 2)$ | $(3 + t,\ 2t,\ 2t)$ |
| Closest point $Q$ on $\Pi$ | Intersect $L$ with $x + 2y + 2z = 4$ | $3 + 9t = 4 \implies t = \frac{1}{9}$ | $Q = \left(\frac{28}{9},\ \frac{2}{9},\ \frac{2}{9}\right)$ |
| Shortest distance $d(P, \Pi)$ | $\lVert \overrightarrow{PQ} \rVert$ and $\frac{\lvert n \cdot P - 4 \rvert}{\lVert n \rVert}$ | $\sqrt{\frac{1 + 4 + 4}{81}} = \frac{\lvert -1 \rvert}{3}$ | $\frac{1}{3}$ |
| Perpendicularity check | Compare $\overrightarrow{PQ}$ with $n$; dot with $u, v \subset \Pi$ | $\overrightarrow{PQ} = \frac{1}{9} n$; $\overrightarrow{PQ} \cdot u = 0$, $\overrightarrow{PQ} \cdot v = 0$ | $PQ \perp \Pi$ ✓ |

---

## Final answer

$$
\boxed{
\text{Closest point: } Q = \left(\frac{28}{9},\ \frac{2}{9},\ \frac{2}{9}\right), \qquad
\text{Distance: } d(P, \Pi) = \frac{1}{3}
}
$$

- **Closest point:** Intersecting the normal line $(3 + t,\ 2t,\ 2t)$ with $x + 2y + 2z = 4$ yields $t = \frac{1}{9}$, giving $Q = \left(\frac{28}{9},\ \frac{2}{9},\ \frac{2}{9}\right)$, which satisfies $\frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) = 4$.
- **Distance:** $d(P, Q) = \lVert \overrightarrow{PQ} \rVert = \left\lVert \left(\frac{1}{9},\ \frac{2}{9},\ \frac{2}{9}\right) \right\rVert = \frac{1}{3}$.
- **Perpendicularity verification:** $\overrightarrow{PQ} = \frac{1}{9}(1, 2, 2) = \frac{1}{9} n$ is parallel to the plane's normal vector and orthogonal to the in-plane vectors $(-4, 2, 0)$ and $(-4, 0, 2)$, confirming that segment $PQ$ is perpendicular to the plane.