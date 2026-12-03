# Exercise 7. A Line Relative to a Plane

## Given

Consider the line $L$ and the plane $\Pi$ in $\mathbb{R}^3$:

$$
L: (x, y, z) = (1, 1, 0) + t(1, -1, 0), \qquad t \in \mathbb{R},
$$

$$
\Pi: x + y + z = 2.
$$

## Problem statement

For

$$
L: (x, y, z) = (1, 1, 0) + t(1, -1, 0), \qquad \Pi: x + y + z = 2,
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

---

## Step 1: Mechanism — Relative Position of a Line and a Plane in $\mathbb{R}^3$

Let $L: X(t) = P_0 + t v$, where $t \in \mathbb{R}$ and $v \neq \mathbf{0}$, be a line and $\Pi: n \cdot X = d$, where $n \neq \mathbf{0}$, be a plane in $\mathbb{R}^3$. Substituting $X(t) = P_0 + t v$ into the plane equation yields a single linear equation in the parameter $t$:

$$
n \cdot (P_0 + t v) = d \iff (n \cdot v)t = d - n \cdot P_0.
$$

Comparing $n \cdot v$ and $n \cdot P_0$ yields three mutually exclusive geometric positions:

**1. Intersects at one unique point, when $n \cdot v \neq 0$:**
The coefficient of $t$ is nonzero, giving the unique intersection parameter $t = \frac{d - n \cdot P_0}{n \cdot v}$. The line pierces the plane at a single point.

**2. Strictly parallel to the plane, when $n \cdot v = 0$ and $n \cdot P_0 \neq d$:**
The equation becomes $0 \cdot t = d - n \cdot P_0 \neq 0$, which has no solution. The line runs parallel to the plane at a constant nonzero distance and shares no points with it.

**3. Lies entirely in the plane, when $n \cdot v = 0$ and $n \cdot P_0 = d$:**
The equation reduces to $0 \cdot t = 0$, which is satisfied by every $t \in \mathbb{R}$. Every point of the line belongs to the plane.

---

## Step 2: Extract Vectors and Compute $n \cdot v$

Read the anchor point $P_0$ and direction vector $v$ from $L$, and the normal vector $n$ and constant $d$ from $\Pi$:

$$
P_0 = (1, 1, 0), \qquad v = (1, -1, 0), \qquad n = (1, 1, 1), \qquad d = 2.
$$

Both vectors are nonzero, since $\lVert v \rVert = \sqrt{1^2 + (-1)^2 + 0^2} = \sqrt{2} \neq 0$ and $\lVert n \rVert = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3} \neq 0$.

Compute the dot product of the direction vector $v$ and the normal vector $n$:

$$
n \cdot v = (1, 1, 1) \cdot (1, -1, 0) = 1(1) + 1(-1) + 1(0) = 1 - 1 + 0 = 0.
$$

Because $n \cdot v = 0$, the direction vector $v$ is perpendicular to the plane's normal vector $n$, meaning $v \perp n$. This immediately rules out a single intersection point: the line $L$ either is strictly parallel to $\Pi$ or lies entirely inside $\Pi$.

---

## Step 3: Test Whether $L$ Lies in $\Pi$ or Is Strictly Parallel

To distinguish between the two remaining cases, check whether the anchor point $P_0 = (1, 1, 0)$ satisfies the equation of $\Pi$:

$$
n \cdot P_0 = 1(1) + 1(1) + 1(0) = 2 = d. \quad \checkmark
$$

**Full parametric verification for all $t \in \mathbb{R}$:**

Write the scalar parametric equations of $L$:

$$
\begin{cases}
x = 1 + t,\cr
y = 1 - t,\cr
z = 0,
\end{cases}
\qquad t \in \mathbb{R},
$$

and substitute them into $x + y + z = 2$:

$$
(1 + t) + (1 - t) + 0 = 2 \iff 2 + 0 \cdot t = 2 \iff 2 = 2. \quad \checkmark
$$

Since this identity holds for every real number $t \in \mathbb{R}$, every point on $L$ satisfies the equation of $\Pi$.

As an independent two-point check, setting $t = 0$ gives $P_0 = (1, 1, 0) \in \Pi$ with $1 + 1 + 0 = 2$, and setting $t = 1$ gives $Q = (2, 0, 0) \in L$, which satisfies $2 + 0 + 0 = 2$. Because two distinct points of $L$ lie in the plane $\Pi$, the entire line lies in $\Pi$.

Therefore, **the line $L$ lies in the plane $\Pi$**.

---

## Step 4: Role of the Dot Product $n \cdot v$

The dot product $n \cdot v$ serves as the primary directional test for any line–plane pair for three key reasons:

**1. Measures motion perpendicular to the plane:**
Because $n$ is perpendicular to $\Pi$, the dot product $n \cdot v = \lVert n \rVert \lVert v \rVert \cos\alpha$, where $\alpha$ is the angle between $v$ and $n$, measures the component of the line's direction along the normal. If $n \cdot v \neq 0$, moving along $L$ changes the signed distance to $\Pi$, so the line must cross $\Pi$ at exactly one point.

**2. Tests directional parallelism without solving equations:**
When $n \cdot v = 0$, we have $v \perp n$, meaning the direction of $L$ is completely parallel to the plane $\Pi$. Moving along $L$ produces zero displacement in the normal direction, so the signed distance from any point $X(t) = P_0 + t v$ to $\Pi$ remains constant:

$$
\frac{n \cdot (P_0 + t v) - d}{\lVert n \rVert} = \frac{(n \cdot P_0 - d) + t(n \cdot v)}{\lVert n \rVert} = \frac{n \cdot P_0 - d}{\lVert n \rVert}.
$$

**3. Separates directional alignment from position:**
Because $n \cdot v = 0$ alone only tells us that the line is parallel to the plane's orientation, we must also check a single point $P_0 \in L$ in the plane equation: if $n \cdot P_0 \neq d$, that constant distance is nonzero and the line is strictly parallel; if $n \cdot P_0 = d$, that constant distance is $0$ and the line is contained in the plane.

---

## Summary Table

| Step / Quantity | Formula / Operation | Calculation | Result |
|---|---|---|---|
| Line and plane vectors | Read from $L$ and $\Pi$ | $P_0 = (1, 1, 0)$, $v = (1, -1, 0)$, $n = (1, 1, 1)$ | $v \neq \mathbf{0}$, $n \neq \mathbf{0}$ |
| Directional dot product | $n \cdot v$ | $1(1) + 1(-1) + 1(0)$ | $0$, so $v \perp n$ and no unique intersection exists |
| Anchor point test | Evaluate $x + y + z$ at $P_0 = (1, 1, 0)$ | $1 + 1 + 0 = 2$ | Holds, so $P_0 \in \Pi$ ✓ |
| Full parametric check | Substitute $(1 + t, 1 - t, 0)$ into $\Pi$ | $(1 + t) + (1 - t) + 0 = 2 \implies 2 = 2$ | True for all $t \in \mathbb{R}$, so $L \subset \Pi$ |

---

## Final answer

$$
\boxed{\text{The line } L \text{ lies entirely in the plane } \Pi \quad (n \cdot v = 0 \text{ and } P_0 \in \Pi).}
$$

- **Classification:** Because $n \cdot v = (1, 1, 1) \cdot (1, -1, 0) = 0$ and the anchor point $P_0 = (1, 1, 0)$ satisfies $1 + 1 + 0 = 2$, the parametric equation reduces to $2 = 2$ for all $t \in \mathbb{R}$, proving that $L$ lies in $\Pi$.
- **Role of $n \cdot v$:** The dot product $n \cdot v$ determines whether the line's direction has a component perpendicular to the plane: $n \cdot v \neq 0$ guarantees a single intersection point, whereas $n \cdot v = 0$ means $v \perp n$ (directional parallelism), leaving a single-point substitution $n \cdot P_0 = d$ to distinguish between a line contained in the plane and one strictly parallel to it.