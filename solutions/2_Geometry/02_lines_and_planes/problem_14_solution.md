# Exercise 14. Contrast: Intersection and Parallelism

## Given

Consider the common anchor point $P$, the two direction vectors $v_1$ and $v_2$, and the coordinate plane $\Pi$ in $\mathbb{R}^3$:

$$
P = (0, 0, 1), \qquad v_1 = (2, 1, -1), \qquad v_2 = (2, 1, 0), \qquad \Pi: z = 0.
$$

## Problem statement

From the point $P = (0, 0, 1)$, two lines are drawn with direction vectors

$$
v_1 = (2, 1, -1), \qquad v_2 = (2, 1, 0).
$$

For each line, analyze its position relative to the plane $z = 0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

---

## Step 1: Mechanism — Testing Line–Plane Position Before Solving

Let $L: X(t) = P + t v$, where $t \in \mathbb{R}$ and $v \neq \mathbf{0}$, be a line and $\Pi: n \cdot X = d$, where $n \neq \mathbf{0}$, be a plane in $\mathbb{R}^3$. Substituting $X(t) = P + t v$ into the plane equation yields:

$$
n \cdot (P + t v) = d \iff (n \cdot v)t = d - n \cdot P.
$$

Evaluating the directional dot product $n \cdot v$ immediately separates the geometric possibilities:

**1. Transversal intersection, when $n \cdot v \neq 0$:**
The line's direction has a nonzero component along the plane's normal vector $n$. The line crosses the plane at a single unique point corresponding to $t = \frac{d - n \cdot P}{n \cdot v}$.

**2. Parallelism, when $n \cdot v = 0$:**
The direction vector $v$ is orthogonal to $n$, meaning $v$ is parallel to the plane $\Pi$. Checking whether the anchor point $P$ lies on $\Pi$ distinguishes the two parallel cases:

- If $n \cdot P \neq d$, the line is **strictly parallel** to $\Pi$ at a constant nonzero distance and has no intersection points.
- If $n \cdot P = d$, the line **lies entirely inside** $\Pi$.

For the coordinate plane $\Pi: z = 0$, the equation $0 \cdot x + 0 \cdot y + 1 \cdot z = 0$ gives the unit normal vector $n = (0, 0, 1)$ and constant $d = 0$.

---

## Step 2: Analyze Line $L_1$ and Find Its Intersection Point

Write the vector-parametric and scalar parametric equations of $L_1$ through $P = (0, 0, 1)$ with direction vector $v_1 = (2, 1, -1)$:

$$
L_1: (x, y, z) = (0, 0, 1) + t(2, 1, -1) \implies \begin{cases} x = 2t,\cr y = t,\cr z = 1 - t, \end{cases} \qquad t \in \mathbb{R}.
$$

**1. Directional test against $n = (0, 0, 1)$:**

$$
n \cdot v_1 = (0, 0, 1) \cdot (2, 1, -1) = 0(2) + 0(1) + 1(-1) = -1 \neq 0.
$$

Because $n \cdot v_1 = -1 \neq 0$, the line $L_1$ is not parallel to the plane $z = 0$ and must intersect it at exactly one point.

**2. Solve for the intersection parameter $t$:**

Substitute $z = 1 - t$ into the plane equation $z = 0$:

$$
1 - t = 0 \implies t = 1.
$$

**3. Compute the intersection point $Q$:**

Substitute $t = 1$ back into the parametric equations of $L_1$:

$$
Q = (0, 0, 1) + 1(2, 1, -1) = (2, 1, 0).
$$

**Verification:**

- **On the plane $\Pi$:** The third coordinate of $Q = (2, 1, 0)$ is $z = 0$, so $Q \in \Pi$. $\checkmark$
- **On the line $L_1$:** Setting $t = 1$ in $(2t,\ t,\ 1 - t)$ produces $(2, 1, 0) = Q$. $\checkmark$

Therefore, **$L_1$ intersects the plane $z = 0$ at the unique point**:

$$
\boxed{Q = (2, 1, 0)}
$$

---

## Step 3: Analyze Line $L_2$ and Recognize Parallelism Without Solving an Equation

Write the vector-parametric and scalar parametric equations of $L_2$ through $P = (0, 0, 1)$ with direction vector $v_2 = (2, 1, 0)$:

$$
L_2: (x, y, z) = (0, 0, 1) + s(2, 1, 0) \implies \begin{cases} x = 2s,\cr y = s,\cr z = 1, \end{cases} \qquad s \in \mathbb{R}.
$$

**1. Position relative to $z = 0$:**

Compute the dot product of $n = (0, 0, 1)$ and $v_2 = (2, 1, 0)$:

$$
n \cdot v_2 = (0, 0, 1) \cdot (2, 1, 0) = 0(2) + 0(1) + 1(0) = 0.
$$

In addition, the anchor point $P = (0, 0, 1)$ has $z$-coordinate $1 \neq 0$, so $P \notin \Pi$. Hence **$L_2$ is strictly parallel to the plane $z = 0$** and has no common points with it.

**2. How to recognize parallelism without solving an equation:**

We can see immediately from the given data that $L_2$ is strictly parallel to $z = 0$ without setting up or solving any equation in $s$:

- **Zero normal component in the direction vector:** The plane $z = 0$ is horizontal, with vertical normal vector $n = (0, 0, 1)$. Because the third component of $v_2 = (2, 1, 0)$ is $0$, we have $n \cdot v_2 = 0$, meaning $v_2 \perp n$. Every step along $v_2$ produces displacement $\Delta z = 0$, so the line's direction is purely horizontal and parallel to the $xy$-plane.
- **Constant height above the plane:** Because $L_2$ starts at $P = (0, 0, 1)$ at height $z = 1$ and moves with zero vertical rate of change $\Delta z = 0$, every point on $L_2$ lies in the parallel horizontal plane $z = 1$ at constant distance $1$ above $z = 0$. Since $z$ never changes from $1$, $L_2$ can never reach $z = 0$.

---

## Step 4: Geometric Contrast Between $L_1$ and $L_2$

Both lines start at the exact same point $P = (0, 0, 1)$ and share the exact same horizontal direction components $(2, 1)$ in the $xy$-plane. The only difference is the third component of their direction vectors, $-1$ versus $0$:

- For $L_1$, the nonzero vertical component $-1$ in $v_1 = (2, 1, -1)$ tilts the line downward toward $z = 0$ at rate $\Delta z = -1$ per unit of $t$, so it closes the initial vertical gap of $1$ unit in $t = 1$ step and pierces $z = 0$ at $Q = (2, 1, 0)$.
- For $L_2$, the zero vertical component $0$ in $v_2 = (2, 1, 0)$ keeps the line completely level at height $z = 1$, preventing it from ever meeting $z = 0$.

---

## Summary Table

| Line | Parametric Equation | Directional Test $n \cdot v$ | Anchor Check in $z = 0$ | Relative Position & Result |
|---|---|---|---|---|
| $L_1$ | $(2t,\ t,\ 1 - t)$, $t \in \mathbb{R}$ | $(0, 0, 1) \cdot (2, 1, -1) = -1 \neq 0$ | $z_P = 1 \neq 0$ | **Intersects** $z = 0$ at $Q = (2, 1, 0)$ |
| $L_2$ | $(2s,\ s,\ 1)$, $s \in \mathbb{R}$ | $(0, 0, 1) \cdot (2, 1, 0) = 0$ | $z_P = 1 \neq 0$ | **Strictly parallel** to $z = 0$, no intersection |

---

## Final answer

$$
\boxed{
L_1 \text{ intersects } z = 0 \text{ at } Q = (2, 1, 0); \qquad
L_2 \text{ is strictly parallel to } z = 0 \text{ with no intersection.}
}
$$

- **Line $L_1$ with $v_1 = (2, 1, -1)$:** Since $n \cdot v_1 = (0, 0, 1) \cdot (2, 1, -1) = -1 \neq 0$, $L_1$ intersects $z = 0$ at a unique point. Setting $z = 1 - t = 0$ gives $t = 1$, yielding the intersection point $Q = (2, 1, 0)$.
- **Line $L_2$ with $v_2 = (2, 1, 0)$:** Since $n \cdot v_2 = (0, 0, 1) \cdot (2, 1, 0) = 0$ and the base point $P = (0, 0, 1)$ does not satisfy $z = 0$, $L_2$ is strictly parallel to the plane.
- **Recognizing parallelism without solving an equation:** The plane $z = 0$ has normal vector $n = (0, 0, 1)$, and $v_2 = (2, 1, 0)$ has third component $0$, so $v_2 \perp n$ and moving along $L_2$ produces no change in $z$; starting at $z = 1$, every point on $L_2$ stays at constant height $z = 1$ above the plane $z = 0$.