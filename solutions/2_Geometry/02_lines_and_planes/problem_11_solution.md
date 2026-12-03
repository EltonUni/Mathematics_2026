# Exercise 11. Plane Containing a Line and a Point

## Given

Consider the line $L$ and the point $P$ in $\mathbb{R}^3$:

$$
L: (x, y, z) = (1, 0, 2) + t(1, 1, -1), \qquad t \in \mathbb{R}, \qquad P = (0, 2, 1).
$$

## Problem statement

Find the equation of the plane containing

$$
(x, y, z) = (1, 0, 2) + t(1, 1, -1)
$$

and the point $P = (0, 2, 1)$. Check that both the entire line and the point lie in the plane you obtain.

---

## Step 1: Mechanism — Constructing a Plane from a Line and an External Point

A line $L: X(t) = P_0 + t v$, where $t \in \mathbb{R}$ and $v \neq \mathbf{0}$, and a point $P \notin L$ uniquely determine a flat plane $\Pi$ in $\mathbb{R}^3$ via three steps:

**1. Two linearly independent in-plane direction vectors:**
Since $L \subset \Pi$, the line's direction vector $v$ lies parallel to $\Pi$ and its anchor point $P_0$ lies in $\Pi$. Because $P \in \Pi$ as well, the displacement vector from $P_0$ to $P$,

$$
w = \overrightarrow{P_0 P} = P - P_0,
$$

also lies entirely in $\Pi$. Provided $P \notin L$, the vectors $v$ and $w$ are non-collinear and span the direction space of $\Pi$.

**2. Normal vector via the cross product:**
Taking the cross product of $v$ and $w$ produces a nonzero vector perpendicular to both in-plane directions, and hence normal to the plane $\Pi$:

$$
n = v \times w = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \cr v_1 & v_2 & v_3 \cr w_1 & w_2 & w_3 \end{vmatrix}.
$$

**3. Point-normal plane equation:**
Using the normal vector $n = (A, B, C)$ and anchor point $P_0 = (x_0, y_0, z_0) \in \Pi$, a point $X = (x, y, z)$ lies on $\Pi$ if and only if $n \cdot \overrightarrow{P_0 X} = 0$:

$$
A(x - x_0) + B(y - y_0) + C(z - z_0) = 0.
$$

---

## Step 2: Extract Line Data, Verify $P \notin L$, and Construct Two In-Plane Vectors

Read the anchor point $P_0$ and direction vector $v$ directly from $L: (x, y, z) = (1, 0, 2) + t(1, 1, -1)$:

$$
P_0 = (1, 0, 2), \qquad v = (1, 1, -1).
$$

**1. Verify that $P = (0, 2, 1)$ does not lie on $L$:**
Setting $(1 + t,\ t,\ 2 - t) = (0, 2, 1)$ requires $1 + t = 0 \implies t = -1$ from the first coordinate, whereas the second coordinate requires $t = 2$. Because $-1 \neq 2$, we have $P \notin L$, confirming that $L$ and $P$ determine a unique plane $\Pi$.

**2. Construct the second in-plane vector $w = \overrightarrow{P_0 P}$:**
Subtract $P_0 = (1, 0, 2)$ from $P = (0, 2, 1)$:

$$
w = \overrightarrow{P_0 P} = P - P_0 = (0 - 1,\ 2 - 0,\ 1 - 2) = (-1, 2, -1).
$$

Notice that $w = (-1, 2, -1)$ is not a scalar multiple of $v = (1, 1, -1)$, since $\frac{-1}{1} = -1 \neq \frac{2}{1} = 2$, so $v$ and $w$ are linearly independent.

Therefore:

$$
\boxed{v = (1, 1, -1), \qquad w = \overrightarrow{P_0 P} = (-1, 2, -1)}
$$

---

## Step 3: Compute a Normal Vector $n$ via the Cross Product

Expand the $3 \times 3$ determinant for $n = v \times w$ along the first row:

$$
n = v \times w = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \cr 1 & 1 & -1 \cr -1 & 2 & -1 \end{vmatrix} = \begin{vmatrix} 1 & -1 \cr 2 & -1 \end{vmatrix}\mathbf{i} - \begin{vmatrix} 1 & -1 \cr -1 & -1 \end{vmatrix}\mathbf{j} + \begin{vmatrix} 1 & 1 \cr -1 & 2 \end{vmatrix}\mathbf{k}.
$$

Evaluate each $2 \times 2$ determinant:

$$
n = \big(1 \cdot (-1) - (-1) \cdot 2\big)\mathbf{i} - \big(1 \cdot (-1) - (-1) \cdot (-1)\big)\mathbf{j} + \big(1 \cdot 2 - 1 \cdot (-1)\big)\mathbf{k}.
$$

Simplify the components:

$$
n = (-1 + 2)\mathbf{i} - (-1 - 1)\mathbf{j} + (2 + 1)\mathbf{k} = 1\mathbf{i} + 2\mathbf{j} + 3\mathbf{k} = (1, 2, 3).
$$

**Quick verification of $n$:**

- **Nonzero length:** $\lVert n \rVert = \sqrt{1^2 + 2^2 + 3^2} = \sqrt{1 + 4 + 9} = \sqrt{14} \neq 0$.
- **Orthogonality to both $v$ and $w$:**

$$
n \cdot v = (1, 2, 3) \cdot (1, 1, -1) = 1 + 2 - 3 = 0, \qquad n \cdot w = (1, 2, 3) \cdot (-1, 2, -1) = -1 + 4 - 3 = 0. \quad \checkmark
$$

Therefore, a normal vector to the plane is:

$$
\boxed{n = (1, 2, 3)}
$$

---

## Step 4: Construct the Equation of the Plane

Let $X = (x, y, z)$ be an arbitrary point on $\Pi$. Using the normal vector $n = (1, 2, 3)$ and anchor point $P_0 = (1, 0, 2)$, form the displacement vector $\overrightarrow{P_0 X} = (x - 1,\ y - 0,\ z - 2)$ and apply $n \cdot \overrightarrow{P_0 X} = 0$:

$$
(1, 2, 3) \cdot (x - 1,\ y,\ z - 2) = 0 \iff 1(x - 1) + 2(y) + 3(z - 2) = 0.
$$

Expand and collect constant terms:

$$
x - 1 + 2y + 3z - 6 = 0 \iff x + 2y + 3z - 7 = 0 \iff x + 2y + 3z = 7.
$$

Therefore, the equation of the plane is:

$$
\boxed{x + 2y + 3z = 7}
$$

In zero-right-hand-side form, this is equivalently written as $x + 2y + 3z - 7 = 0$.

---

## Step 5: Verify That Both the Point $P$ and the Entire Line $L$ Lie in the Plane

### 1. Check that the point $P = (0, 2, 1)$ lies in the plane

Substitute $x = 0$, $y = 2$, and $z = 1$ into $x + 2y + 3z = 7$:

$$
0 + 2(2) + 3(1) = 0 + 4 + 3 = 7. \quad \checkmark
$$

Thus $P = (0, 2, 1)$ lies on the plane.

### 2. Check that the entire line $L$ lies in the plane for all $t \in \mathbb{R}$

Write the scalar parametric equations of $L$:

$$
\begin{cases}
x = 1 + t,\cr
y = t,\cr
z = 2 - t,
\end{cases}
\qquad t \in \mathbb{R}.
$$

Substitute $x = 1 + t$, $y = t$, and $z = 2 - t$ into the left-hand side of $x + 2y + 3z = 7$:

$$
(1 + t) + 2(t) + 3(2 - t) = 1 + t + 2t + 6 - 3t = (1 + 6) + (1 + 2 - 3)t = 7 + 0 \cdot t = 7. \quad \checkmark
$$

Because the parameter $t$ cancels out identically and the identity $7 = 7$ holds for every $t \in \mathbb{R}$, every point on the line $L$ satisfies the plane equation.

As an independent two-point check on $L$, setting $t = 0$ gives $P_0 = (1, 0, 2)$ with $1 + 2(0) + 3(2) = 7$, and setting $t = 1$ gives $Q_1 = (2, 1, 1)$ with $2 + 2(1) + 3(1) = 7$. Since two distinct points of $L$ lie in the flat plane, the entire line lies in the plane.

---

## Summary Table

| Step / Check | Formula / Operation | Calculation | Result |
|---|---|---|---|
| In-plane direction 1, $v$ | Direction vector of $L$ | Read from $(1, 0, 2) + t(1, 1, -1)$ | $v = (1, 1, -1)$ |
| In-plane direction 2, $w$ | $\overrightarrow{P_0 P} = P - P_0$ | $(0 - 1,\ 2 - 0,\ 1 - 2)$ | $w = (-1, 2, -1)$ |
| Normal vector $n = v \times w$ | $3 \times 3$ determinant | $((-1 + 2),\ -(-1 - 1),\ (2 + 1))$ | $n = (1, 2, 3)$ with $\lVert n \rVert = \sqrt{14} \neq 0$ |
| Plane equation | $n \cdot (X - P_0) = 0$ | $1(x - 1) + 2y + 3(z - 2) = 0$ | $x + 2y + 3z = 7$, or $x + 2y + 3z - 7 = 0$ |
| Point check for $P$ | Substitute $(0, 2, 1)$ | $0 + 2(2) + 3(1) = 7$ | Satisfied, $P \in \Pi$ ✓ |
| Entire line check for $L$ | Substitute $(1 + t,\ t,\ 2 - t)$ | $(1 + t) + 2t + 3(2 - t) = 7$ | True for all $t \in \mathbb{R}$, $L \subset \Pi$ ✓ |

---

## Final answer

$$
\boxed{x + 2y + 3z = 7}
$$

- **Equivalent zero-right-hand-side form:** $x + 2y + 3z - 7 = 0$.
- **In-plane vectors and normal:** Using the line's direction vector $v = (1, 1, -1)$ and the vector $w = P - P_0 = (-1, 2, -1)$ from $P_0 = (1, 0, 2)$ to $P = (0, 2, 1)$, their cross product yields the normal vector $n = v \times w = (1, 2, 3)$.
- **Verification:** Substituting $P = (0, 2, 1)$ gives $0 + 2(2) + 3(1) = 7$, and substituting $(1 + t,\ t,\ 2 - t)$ gives $(1 + t) + 2t + 3(2 - t) = 7$ for all $t \in \mathbb{R}$, confirming that both the point $P$ and the entire line $L$ lie in the plane.