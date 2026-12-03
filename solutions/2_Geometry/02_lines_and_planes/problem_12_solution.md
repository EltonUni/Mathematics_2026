# Exercise 12. Intersection Line of Two Planes

## Given

Consider the two planes $\Pi_1$ and $\Pi_2$ in $\mathbb{R}^3$:

$$
\Pi_1: x + y + z = 3, \qquad \Pi_2: x - y + z = 1.
$$

## Problem statement

Find a parametric equation of the line that is the intersection of

$$
x + y + z = 3, \qquad x - y + z = 1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

---

## Step 1: Mechanism — Algebraic vs. Geometric Construction of an Intersection Line

Two planes $\Pi_1: n_1 \cdot X = d_1$ and $\Pi_2: n_2 \cdot X = d_2$ in $\mathbb{R}^3$ whose normal vectors $n_1$ and $n_2$ are not parallel, meaning $n_1 \times n_2 \neq \mathbf{0}$, intersect along a unique line $L = \Pi_1 \cap \Pi_2$. We can construct $L$ in two equivalent ways:

**1. Algebraic method via the linear system:**
A point $X = (x, y, z)$ lies on $L = \Pi_1 \cap \Pi_2$ if and only if its coordinates satisfy both plane equations simultaneously. Because $2$ independent linear equations in $3$ variables have rank $2$, the solution set has $3 - 2 = 1$ free parameter $t \in \mathbb{R}$. Solving the system in terms of $t$ directly yields $(x, y, z) = P_0 + t v_{\text{alg}}$, revealing both a base point $P_0 \in L$ and a direction vector $v_{\text{alg}}$.

**2. Geometric method via the cross product of normals:**
Every vector parallel to the intersection line $L$ lies inside both $\Pi_1$ and $\Pi_2$ simultaneously, so it must be perpendicular to both normal vectors $n_1$ and $n_2$. Consequently, their cross product

$$
v_{\text{geo}} = n_1 \times n_2
$$

is guaranteed to be a nonzero direction vector along $L$. Pairing $v_{\text{geo}}$ with any particular solution point $P_0 \in \Pi_1 \cap \Pi_2$ produces $(x, y, z) = P_0 + s v_{\text{geo}}$ for $s \in \mathbb{R}$.

---

## Step 2: Method 1 — Parametric Equation and Direction Vector from the System of Equations

First extract the normal vectors of the two planes:

$$
n_1 = (1, 1, 1), \qquad n_2 = (1, -1, 1).
$$

Since $n_2$ is not a scalar multiple of $n_1$, the planes are not parallel and intersect in a single line $L$.

Now solve the system of two linear equations:

$$
\begin{cases}
x + y + z = 3 & \text{Equation 1},\cr
x - y + z = 1 & \text{Equation 2}.
\end{cases}
$$

**1. Eliminate $x$ and $z$ by subtracting Equation 2 from Equation 1:**

$$
(x + y + z) - (x - y + z) = 3 - 1 \implies 2y = 2 \implies y = 1.
$$

**2. Substitute $y = 1$ back into Equation 1:**

$$
x + 1 + z = 3 \implies x + z = 2 \implies x = 2 - z.
$$

**3. Introduce a free parameter $z = t \in \mathbb{R}$:**

Setting $z = t$ gives the scalar parametric equations of the intersection line $L$:

$$
\begin{cases}
x = 2 - t,\cr
y = 1,\cr
z = t,
\end{cases}
\qquad t \in \mathbb{R}.
$$

Writing this in vector-parametric form $(x, y, z) = P_0 + t v_{\text{alg}}$ gives:

$$
L: (x, y, z) = (2, 1, 0) + t(-1, 0, 1), \qquad t \in \mathbb{R}.
$$

Thus, the system of equations yields the base point $P_0 = (2, 1, 0)$ and the direction vector:

$$
\boxed{v_{\text{alg}} = (-1, 0, 1)}
$$

---

## Step 3: Method 2 — Direction Vector from the Cross Product of Normal Vectors

Compute the cross product $v_{\text{geo}} = n_1 \times n_2$ of $n_1 = (1, 1, 1)$ and $n_2 = (1, -1, 1)$ by expanding the $3 \times 3$ determinant along the first row:

$$
v_{\text{geo}} = n_1 \times n_2 = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \cr 1 & 1 & 1 \cr 1 & -1 & 1 \end{vmatrix} = \begin{vmatrix} 1 & 1 \cr -1 & 1 \end{vmatrix}\mathbf{i} - \begin{vmatrix} 1 & 1 \cr 1 & 1 \end{vmatrix}\mathbf{j} + \begin{vmatrix} 1 & 1 \cr 1 & -1 \end{vmatrix}\mathbf{k}.
$$

Evaluate each $2 \times 2$ determinant:

$$
v_{\text{geo}} = \big(1 \cdot 1 - 1 \cdot (-1)\big)\mathbf{i} - \big(1 \cdot 1 - 1 \cdot 1\big)\mathbf{j} + \big(1 \cdot (-1) - 1 \cdot 1\big)\mathbf{k}.
$$

Simplify the components:

$$
v_{\text{geo}} = (1 + 1)\mathbf{i} - (1 - 1)\mathbf{j} + (-1 - 1)\mathbf{k} = 2\mathbf{i} + 0\mathbf{j} - 2\mathbf{k} = (2, 0, -2).
$$

**Orthogonality check against both plane normals:**

$$
v_{\text{geo}} \cdot n_1 = (2, 0, -2) \cdot (1, 1, 1) = 2 + 0 - 2 = 0, \qquad v_{\text{geo}} \cdot n_2 = (2, 0, -2) \cdot (1, -1, 1) = 2 + 0 - 2 = 0. \quad \checkmark
$$

Pairing $v_{\text{geo}} = (2, 0, -2)$ with the particular intersection point $P_0 = (2, 1, 0)$ yields an equivalent vector-parametric equation for $L$:

$$
L: (x, y, z) = (2, 1, 0) + s(2, 0, -2), \qquad s \in \mathbb{R}.
$$

Thus, the cross product method yields the direction vector:

$$
\boxed{v_{\text{geo}} = (2, 0, -2)}
$$

---

## Step 4: Comparison of the Two Results and Verification

### 1. Comparison of the two direction vectors

Comparing $v_{\text{alg}} = (-1, 0, 1)$ from Step 2 and $v_{\text{geo}} = (2, 0, -2)$ from Step 3 shows that one is a nonzero scalar multiple of the other:

$$
v_{\text{geo}} = (2, 0, -2) = -2(-1, 0, 1) = -2 v_{\text{alg}}.
$$

- **Same direction line in $\mathbb{R}^3$:** Because a line's direction is defined up to any nonzero scalar factor, $v_{\text{alg}}$ and $v_{\text{geo}}$ are collinear and define the exact same one-dimensional direction subspace.
- **Orientation and step size:** The cross-product vector $v_{\text{geo}}$ points in the opposite direction, due to the minus sign, and has twice the Euclidean length, since $\lVert v_{\text{geo}} \rVert = 2\sqrt{2}$ whereas $\lVert v_{\text{alg}} \rVert = \sqrt{2}$. Both parameterizations trace the identical set of points via the parameter change $t = -2s$.

### 2. Verification that the line lies in both planes

Substitute $(x, y, z) = (2 - t,\ 1,\ t)$ into both original plane equations:

- **In $\Pi_1: x + y + z = 3$:**

$$
(2 - t) + 1 + t = (2 + 1) + (-1 + 1)t = 3. \quad \checkmark
$$

- **In $\Pi_2: x - y + z = 1$:**

$$
(2 - t) - 1 + t = (2 - 1) + (-1 + 1)t = 1. \quad \checkmark
$$

Both equations hold identically for every $t \in \mathbb{R}$, confirming that the entire line lies in $\Pi_1 \cap \Pi_2$.

---

## Summary Table

| Approach / Check | Method | Calculation | Result |
|---|---|---|---|
| Algebraic direction vector $v_{\text{alg}}$ | Solve $\Pi_1$ and $\Pi_2$ with $z = t$ | $y = 1$, $x = 2 - t$, $z = t$ | $v_{\text{alg}} = (-1, 0, 1)$ |
| Geometric direction vector $v_{\text{geo}}$ | Cross product $n_1 \times n_2$ | $(1, 1, 1) \times (1, -1, 1)$ | $v_{\text{geo}} = (2, 0, -2)$ |
| Comparison | Ratio between direction vectors | $(2, 0, -2) = -2(-1, 0, 1)$ | Collinear; $v_{\text{geo}} = -2 v_{\text{alg}}$ |
| Parametric equation of $L$ | Point $P_0 = (2, 1, 0)$ + direction | $(2, 1, 0) + t(-1, 0, 1)$ | $(x, y, z) = (2 - t,\ 1,\ t)$, $t \in \mathbb{R}$ |
| Verification in $\Pi_1$ and $\Pi_2$ | Substitute $(2 - t,\ 1,\ t)$ | $\Pi_1: 3 = 3$; $\Pi_2: 1 = 1$ | Holds for all $t \in \mathbb{R}$ ✓ |

---

## Final answer

$$
\boxed{
L: (x, y, z) = (2, 1, 0) + t(-1, 0, 1), \qquad t \in \mathbb{R}
}
$$

- **Scalar parametric equations:** $x = 2 - t$, $y = 1$, $z = t$ for $t \in \mathbb{R}$.
- **Direction vector from the linear system:** $v_{\text{alg}} = (-1, 0, 1)$.
- **Direction vector from the cross product of normals:** $v_{\text{geo}} = n_1 \times n_2 = (1, 1, 1) \times (1, -1, 1) = (2, 0, -2)$.
- **Comparison:** The two direction vectors satisfy $v_{\text{geo}} = -2 v_{\text{alg}}$; because they are nonzero scalar multiples of each other, they define the exact same direction along the intersection line, differing only in orientation and length.