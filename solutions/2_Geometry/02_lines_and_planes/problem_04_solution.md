# Exercise 4. Plane Through Three Points

## Given

Consider the three points in $\mathbb{R}^3$:

$$
A = (1, 0, 0), \qquad B = (0, 1, 0), \qquad C = (0, 0, 1).
$$

## Problem statement

Find the equation of the plane through

$$
A = (1, 0, 0), \qquad B = (0, 1, 0), \qquad C = (0, 0, 1).
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

---

## Step 1: Mechanism — Constructing a Plane from Three Points

Three non-collinear points $A, B, C \in \mathbb{R}^3$ uniquely determine a flat plane $\Pi$ in three-dimensional space:

**1. Two in-plane direction vectors:** Anchoring two displacement vectors at a common vertex $A$ produces two vectors lying entirely within the plane $\Pi$:

$$
u = \overrightarrow{AB} = B - A, \qquad v = \overrightarrow{AC} = C - A.
$$

Because $A, B, C$ are non-collinear, $u$ and $v$ are linearly independent and span the plane $\Pi$.

**2. Normal vector via the cross product:** Taking the cross product of $u$ and $v$ yields a nonzero vector perpendicular to both $u$ and $v$, and hence perpendicular to the entire plane $\Pi$:

$$
n = u \times v = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \cr u_1 & u_2 & u_3 \cr v_1 & v_2 & v_3 \end{vmatrix}.
$$

**3. Point-normal plane equation:** Using the normal vector $n = (a, b, c)$ and anchor point $A = (x_0, y_0, z_0)$, a point $X = (x, y, z)$ lies on $\Pi$ if and only if $n \cdot \overrightarrow{AX} = 0$:

$$
a(x - x_0) + b(y - y_0) + c(z - z_0) = 0.
$$

---

## Step 2: Construct Two Vectors Lying in the Plane

Using $A = (1, 0, 0)$ as the common initial point, compute $u = \overrightarrow{AB}$ and $v = \overrightarrow{AC}$:

$$
u = \overrightarrow{AB} = B - A = (0 - 1,\ 1 - 0,\ 0 - 0) = (-1, 1, 0),
$$

$$
v = \overrightarrow{AC} = C - A = (0 - 1,\ 0 - 0,\ 1 - 0) = (-1, 0, 1).
$$

**Non-collinearity check:**
The vector $u = (-1, 1, 0)$ has third component $0$ while $v = (-1, 0, 1)$ has third component $1$ (and similarly for their second components). Thus neither vector is a scalar multiple of the other, confirming that $A$, $B$, and $C$ are non-collinear and uniquely define a plane.

Therefore:

$$
\boxed{u = \overrightarrow{AB} = (-1, 1, 0), \qquad v = \overrightarrow{AC} = (-1, 0, 1)}
$$

---

## Step 3: Compute a Normal Vector $n$ Using the Cross Product

Expand the $3 \times 3$ determinant for $n = u \times v = \overrightarrow{AB} \times \overrightarrow{AC}$ along the first row:

$$
n = \overrightarrow{AB} \times \overrightarrow{AC} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \cr -1 & 1 & 0 \cr -1 & 0 & 1 \end{vmatrix} = \begin{vmatrix} 1 & 0 \cr 0 & 1 \end{vmatrix}\mathbf{i} - \begin{vmatrix} -1 & 0 \cr -1 & 1 \end{vmatrix}\mathbf{j} + \begin{vmatrix} -1 & 1 \cr -1 & 0 \end{vmatrix}\mathbf{k}.
$$

Evaluate each $2 \times 2$ determinant:

$$
n = (1 \cdot 1 - 0 \cdot 0)\mathbf{i} - \big((-1) \cdot 1 - 0 \cdot (-1)\big)\mathbf{j} + \big((-1) \cdot 0 - 1 \cdot (-1)\big)\mathbf{k}.
$$

Simplify the components:

$$
n = 1\mathbf{i} - (-1)\mathbf{j} + 1\mathbf{k} = \mathbf{i} + \mathbf{j} + \mathbf{k} = (1, 1, 1).
$$

**Quick verification of $n$:**

- **Nonzero length:** $\|n\| = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3} \neq 0$.
- **Orthogonality to $u$ and $v$:**

$$
n \cdot u = (1, 1, 1) \cdot (-1, 1, 0) = -1 + 1 + 0 = 0, \qquad n \cdot v = (1, 1, 1) \cdot (-1, 0, 1) = -1 + 0 + 1 = 0. \quad \checkmark
$$

Therefore, a normal vector to the plane is:

$$
\boxed{n = (1, 1, 1)}
$$

---

## Step 4: Construct the Equation of the Plane

Let $X = (x, y, z)$ be an arbitrary point on the plane. Form the displacement vector from $A = (1, 0, 0)$ to $X$:

$$
\overrightarrow{AX} = X - A = (x - 1,\ y - 0,\ z - 0) = (x - 1,\ y,\ z).
$$

Apply the point-normal orthogonality condition $n \cdot \overrightarrow{AX} = 0$:

$$
(1, 1, 1) \cdot (x - 1,\ y,\ z) = 0 \iff 1(x - 1) + 1(y) + 1(z) = 0.
$$

Expand and simplify to obtain the Cartesian equation of the plane:

$$
x - 1 + y + z = 0 \iff x + y + z = 1 \quad (\text{or } x + y + z - 1 = 0).
$$

Therefore:

$$
\boxed{x + y + z = 1} \quad (\text{equivalently, } x + y + z - 1 = 0)
$$

---

## Step 5: Check the Resulting Equation on All Three Points

Substitute the coordinates of $A$, $B$, and $C$ into $x + y + z = 1$:

**1. Point $A = (1, 0, 0)$:**

$$
1 + 0 + 0 = 1. \quad \checkmark
$$

**2. Point $B = (0, 1, 0)$:**

$$
0 + 1 + 0 = 1. \quad \checkmark
$$

**3. Point $C = (0, 0, 1)$:**

$$
0 + 0 + 1 = 1. \quad \checkmark
$$

All three points satisfy the equation identically. *(Geometrically, this is the plane that intercepts each coordinate axis at $1$.)*

---

## Summary Table

| Step / Quantity | Formula / Operation | Calculation | Result |
|---|---|---|---|
| In-plane vector $u = \overrightarrow{AB}$ | $B - A$ | $(0 - 1,\ 1 - 0,\ 0 - 0)$ | $(-1, 1, 0)$ |
| In-plane vector $v = \overrightarrow{AC}$ | $C - A$ | $(0 - 1,\ 0 - 0,\ 1 - 0)$ | $(-1, 0, 1)$ |
| Normal vector $n = u \times v$ | $3 \times 3$ determinant | $(1 - 0,\ -(-1 - 0),\ (0 + 1))$ | $(1, 1, 1)$ ($\lVert n \rVert = \sqrt{3} \neq 0$) |
| Plane equation | $n \cdot (X - A) = 0$ | $1(x - 1) + 1(y) + 1(z) = 0$ | $x + y + z = 1$ (or $x + y + z - 1 = 0$) |
| Verification on $A, B, C$ | Substitute each point | $A: 1+0+0=1$; $B: 0+1+0=1$; $C: 0+0+1=1$ | All 3 points satisfy the equation ✓ |

---

## Final answer

$$
\boxed{x + y + z = 1} \quad (\text{equivalently, } x + y + z - 1 = 0)
$$

- **Two in-plane vectors:** $u = \overrightarrow{AB} = (-1, 1, 0)$ and $v = \overrightarrow{AC} = (-1, 0, 1)$.
- **Normal vector:** $n = u \times v = (1, 1, 1)$.
- **Verification:** Substituting $A = (1, 0, 0)$, $B = (0, 1, 0)$, and $C = (0, 0, 1)$ into $x + y + z = 1$ gives $1 = 1$ in every case, confirming that all three points lie on the plane.