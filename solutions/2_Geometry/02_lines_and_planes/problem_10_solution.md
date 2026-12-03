# Exercise 10. Projection of a Point onto a Plane

## Given

Consider the point $P$ and the plane $\Pi$ in $\mathbb{R}^3$:

$$
P = (2, 1, 3), \qquad \Pi: x + y + z = 3.
$$

## Problem statement

Find the orthogonal projection of $P = (2, 1, 3)$ onto the plane $x + y + z = 3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

---

## Step 1: Mechanism — Orthogonal Projection and Reflection Across a Plane

Let $P = (x_0, y_0, z_0)$ be a point in $\mathbb{R}^3$ and $\Pi: Ax + By + Cz = d$ be a plane with nonzero normal vector $n = (A, B, C)$:

**1. Normal line through $P$:**
The unique line $L$ passing through $P$ and perpendicular to $\Pi$ uses $n$ as its direction vector:

$$
L: X(t) = P + t n = (x_0 + At,\ y_0 + Bt,\ z_0 + Ct), \qquad t \in \mathbb{R}.
$$

**2. Orthogonal projection $Q$:**
The orthogonal projection $Q = \mathrm{proj}_\Pi(P)$ is the unique point where the normal line $L$ intersects the plane $\Pi$ (so $Q \in \Pi$ and $\overrightarrow{PQ} \perp \Pi$). Substituting $X(t) = P + t n$ into $n \cdot X = d$ gives the parameter $t^{\ast}$:

$$
n \cdot (P + t^{\ast} n) = d \implies t^{\ast} = \frac{d - n \cdot P}{\lVert n \rVert^2}, \qquad Q = P + t^{\ast} n.
$$

**3. Reflection $P'$ across $\Pi$:**
By symmetry across the mirror plane $\Pi$, the projection $Q$ is the **midpoint** of the segment $PP'$ joining $P$ and its reflection $P'$. Equivalently, stepping twice as far along the normal vector from $P$ reaches $P'$:

$$
Q = \frac{P + P'}{2} \iff P' = 2Q - P = P + 2\overrightarrow{PQ} = P + 2t^{\ast} n.
$$

---

## Step 2: Find the Orthogonal Projection $Q$ onto the Plane

Read the normal vector $n$ from $\Pi: x + y + z = 3$:

$$
n = (1, 1, 1), \qquad \lVert n \rVert^2 = 1^2 + 1^2 + 1^2 = 3 \neq 0.
$$

**1. Write the normal line $L$ through $P = (2, 1, 3)$:**

$$
L: (x, y, z) = (2, 1, 3) + t(1, 1, 1) \implies \begin{cases} x = 2 + t,\cr y = 1 + t,\cr z = 3 + t, \end{cases} \qquad t \in \mathbb{R}.
$$

**2. Intersect $L$ with $\Pi: x + y + z = 3$:**

Substitute $x = 2 + t$, $y = 1 + t$, and $z = 3 + t$ into the plane equation:

$$
(2 + t) + (1 + t) + (3 + t) = 3 \iff 6 + 3t = 3 \iff 3t = -3 \iff t = -1.
$$

**3. Compute the coordinates of $Q$:**

Substitute $t = -1$ back into the parametric equations of $L$:

$$
Q = (2, 1, 3) + (-1)(1, 1, 1) = (2 - 1,\ 1 - 1,\ 3 - 1) = (1, 0, 2).
$$

**Quick verification of $Q$:**
- **Membership in $\Pi$:** $1 + 0 + 2 = 3$. $\checkmark$
- **Perpendicularity to $\Pi$:** $\overrightarrow{PQ} = Q - P = (1 - 2,\ 0 - 1,\ 2 - 3) = (-1, -1, -1) = -n$, which is parallel to the normal vector $n$. $\checkmark$

Therefore, the orthogonal projection of $P$ onto $\Pi$ is:

$$
\boxed{Q = (1, 0, 2)}
$$

---

## Step 3: Find the Reflection $P'$ Across the Plane

Because $Q = (1, 0, 2)$ is the midpoint of $P = (2, 1, 3)$ and its reflection $P'$, use the midpoint relation $P' = 2Q - P$:

$$
P' = 2(1, 0, 2) - (2, 1, 3) = (2, 0, 4) - (2, 1, 3) = (2 - 2,\ 0 - 1,\ 4 - 3) = (0, -1, 1).
$$

*(Equivalently, doubling the normal displacement $\overrightarrow{PQ} = (-1, -1, -1)$ from $P$—that is, setting $t = 2(-1) = -2$ on the normal line $L$—gives $P' = (2, 1, 3) + 2(-1, -1, -1) = (0, -1, 1)$.)*

Therefore, the reflection of $P$ across $\Pi$ is:

$$
\boxed{P' = (0, -1, 1)}
$$

---

## Step 4: Check That the Midpoint of $PP'$ Lies on the Plane

**1. Compute the midpoint $M$ of the segment joining $P = (2, 1, 3)$ and $P' = (0, -1, 1)$:**

$$
M = \left(\frac{2 + 0}{2},\ \frac{1 + (-1)}{2},\ \frac{3 + 1}{2}\right) = \left(\frac{2}{2},\ \frac{0}{2},\ \frac{4}{2}\right) = (1, 0, 2).
$$

Notice that $M = (1, 0, 2) = Q$, recovering the orthogonal projection exactly. $\checkmark$

**2. Substitute $M = (1, 0, 2)$ into the plane equation $x + y + z = 3$:**

$$
1 + 0 + 2 = 3. \quad \checkmark
$$

**3. Additional geometric symmetry checks:**
- **Equal distances to $\Pi$:** $d(P, \Pi) = \lVert \overrightarrow{PQ} \rVert = \lVert (-1, -1, -1) \rVert = \sqrt{3}$ and $d(P', \Pi) = \lVert \overrightarrow{P'Q} \rVert = \lVert (1, 1, 1) \rVert = \sqrt{3}$, with $P$ and $P'$ on opposite sides of $\Pi$ ($2 + 1 + 3 - 3 = +3 > 0$ vs. $0 - 1 + 1 - 3 = -3 < 0$).
- **Segment perpendicular to $\Pi$:** $\overrightarrow{PP'} = P' - P = (-2, -2, -2) = -2(1, 1, 1) = -2n$, confirming that $PP'$ is perpendicular to the plane. $\checkmark$

---

## Summary Table

| Item / Check | Formula / Method | Calculation | Result |
|---|---|---|---|
| Normal line $L$ through $P$ | $P + t n$ ($t \in \mathbb{R}$) | $(2, 1, 3) + t(1, 1, 1)$ | $(2 + t,\ 1 + t,\ 3 + t)$ |
| Orthogonal projection $Q$ | Intersect $L$ with $x + y + z = 3$ | $6 + 3t = 3 \implies t = -1$ | $Q = (1, 0, 2)$ |
| Reflection $P'$ across $\Pi$ | $2Q - P$ (or $P + 2\overrightarrow{PQ}$) | $2(1, 0, 2) - (2, 1, 3)$ | $P' = (0, -1, 1)$ |
| Midpoint $M$ of $PP'$ | $\frac{P + P'}{2}$ | $\left(\frac{2+0}{2},\ \frac{1-1}{2},\ \frac{3+1}{2}\right)$ | $M = (1, 0, 2) = Q$ |
| Plane check on midpoint $M$ | Substitute $(1, 0, 2)$ into $x + y + z = 3$ | $1 + 0 + 2 = 3$ | Satisfied ($M \in \Pi$) ✓ |

---

## Final answer

$$
\boxed{
\text{Orthogonal projection: } Q = (1, 0, 2), \qquad
\text{Reflection: } P' = (0, -1, 1)
}
$$

- **Orthogonal projection:** Intersecting the normal line $(2 + t,\ 1 + t,\ 3 + t)$ with $x + y + z = 3$ gives $t = -1$, yielding $Q = (1, 0, 2)$.
- **Reflection:** Using $P' = 2Q - P$ gives $P' = (0, -1, 1)$.
- **Midpoint verification:** The midpoint of $PP'$ is $M = \left(\frac{2+0}{2},\ \frac{1+(-1)}{2},\ \frac{3+1}{2}\right) = (1, 0, 2)$, which satisfies $1 + 0 + 2 = 3$ and therefore lies on the plane $\Pi$.