# Exercise 1. Line Through Two Points

## Given

Consider the two points in $\mathbb{R}^2$:

$$
A = (1, 2), \qquad B = (4, -1).
$$

## Problem statement

Find the equation of the line through $A = (1, 2)$ and $B = (4, -1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

---

## Step 1: Mechanism — Vector Representations of a Line in $\mathbb{R}^2$

A line $L$ in the plane $\mathbb{R}^2$ passing through two distinct points $A = (x_1, y_1)$ and $B = (x_2, y_2)$ can be described both parametrically (using a point and a direction) and in general Cartesian form (using a point and a normal vector):

**1. Direction vector:** The displacement vector from $A$ to $B$ points along the line:

$$
v = \overrightarrow{AB} = B - A = (x_2 - x_1,\ y_2 - y_1).
$$

Any nonzero scalar multiple $k v$, where $k \neq 0$, points along the same line and is also a valid direction vector.

**2. Parametric form:** Starting at anchor point $A = (x_1, y_1)$ and moving along direction $v = (v_1, v_2)$ by a real parameter $t \in \mathbb{R}$ traces out every point $(x, y) \in L$:

$$
(x, y) = (x_1, y_1) + t(v_1, v_2), \qquad t \in \mathbb{R},
$$

or in component form:

$$
x = x_1 + v_1 t, \qquad y = y_1 + v_2 t, \qquad t \in \mathbb{R}.
$$

**3. Normal vector and general form:** In $\mathbb{R}^2$, rotating a direction vector $v = (v_1, v_2)$ by $90^\circ$ yields a perpendicular (normal) vector $n = (-v_2, v_1)$ or $n = (v_2, -v_1)$, satisfying $n \cdot v = 0$. A point $P = (x, y)$ lies on $L$ if and only if $\overrightarrow{AP} \perp n$:

$$
n \cdot \overrightarrow{AP} = 0 \iff a(x - x_1) + b(y - y_1) = 0 \iff ax + by + c = 0.
$$

---

## Step 2: Identify a Direction Vector

Subtract the coordinates of $A = (1, 2)$ from $B = (4, -1)$:

$$
v = \overrightarrow{AB} = B - A = (4 - 1,\ -1 - 2) = (3, -3).
$$

Since $\lVert v \rVert = \sqrt{3^2 + (-3)^2} = \sqrt{18} = 3\sqrt{2} \neq 0$, the two points are distinct and uniquely determine a line. Scaling $v$ by $\frac{1}{3}$ also gives the simplified direction vector $v_0 = (1, -1)$.

Therefore, a direction vector of the line is:

$$
\boxed{v = (3, -3)}
$$

In simplified form, we can also use $v_0 = (1, -1)$.

---

## Step 3: Write the Parametric Equation of the Line

Using $A = (1, 2)$ as the base point and $v = (3, -3)$ as the direction vector, the vector-parametric equation of the line is:

$$
(x, y) = (1, 2) + t(3, -3), \qquad t \in \mathbb{R}.
$$

Equating coordinates gives the system of scalar parametric equations:

$$
\begin{cases}
x = 1 + 3t,\cr
y = 2 - 3t,
\end{cases}
\qquad t \in \mathbb{R}.
$$

Equivalently, using the simplified direction vector $v_0 = (1, -1)$ with parameter $s \in \mathbb{R}$ gives $(x, y) = (1, 2) + s(1, -1)$.

---

## Step 4: Identify an Example of a Normal Vector

To find a nonzero vector $n = (a, b)$ perpendicular to the direction vector $v = (3, -3)$, require $n \cdot v = 0$:

$$
3a - 3b = 0 \iff a = b.
$$

Choosing $a = 1$ and $b = 1$ gives the simplest integer normal vector:

$$
n = (1, 1).
$$

**Orthogonality check:**

$$
n \cdot v = (1, 1) \cdot (3, -3) = 1(3) + 1(-3) = 3 - 3 = 0. \quad \checkmark
$$

Therefore, an example of a normal vector is:

$$
\boxed{n = (1, 1)}
$$

---

## Step 5: Find the General Form of the Line

### Method 1: Using the normal vector and point $A$

An arbitrary point $P = (x, y)$ lies on the line if and only if $\overrightarrow{AP} = (x - 1,\ y - 2)$ is orthogonal to $n = (1, 1)$:

$$
n \cdot \overrightarrow{AP} = 0 \iff 1(x - 1) + 1(y - 2) = 0.
$$

Expanding and simplifying gives the general form $ax + by + c = 0$:

$$
x - 1 + y - 2 = 0 \iff x + y - 3 = 0.
$$

### Method 2: Eliminating the parameter $t$ (independent check)

From the parametric equations $x = 1 + 3t$ and $y = 2 - 3t$, add the two equations together to eliminate $t$:

$$
x + y = (1 + 3t) + (2 - 3t) = 3 \iff x + y - 3 = 0. \quad \checkmark
$$

Therefore, the general equation of the line is:

$$
\boxed{x + y - 3 = 0}
$$

---

## Step 6: Verify That Both Points Satisfy the Equations

**1. Check in the general equation $x + y - 3 = 0$:**

**Point $A = (1, 2)$:**

$$
1 + 2 - 3 = 3 - 3 = 0. \quad \checkmark
$$

**Point $B = (4, -1)$:**

$$
4 + (-1) - 3 = 3 - 3 = 0. \quad \checkmark
$$

**2. Check in the parametric equation $(x, y) = (1 + 3t,\ 2 - 3t)$:**

- Setting $t = 0$ gives $(1 + 3(0),\ 2 - 3(0)) = (1, 2) = A$. $\checkmark$
- Setting $t = 1$ gives $(1 + 3(1),\ 2 - 3(1)) = (4, -1) = B$. $\checkmark$

Both points satisfy both descriptions of the line.

---

## Summary Table

| Item | Formula / Method | Result | Verification |
|---|---|---|---|
| Direction vector $v$ | $B - A$ | $(3, -3)$ or $(1, -1)$ | $\lVert v \rVert = 3\sqrt{2} \neq 0$ |
| Parametric form | $A + t v$, $t \in \mathbb{R}$ | $(x, y) = (1, 2) + t(3, -3)$ | $t = 0 \to A$, $t = 1 \to B$ ✓ |
| Normal vector $n$ | $n \cdot v = 0$ | $(1, 1)$ | $(1, 1) \cdot (3, -3) = 0$ ✓ |
| General form | $n \cdot (P - A) = 0$ | $x + y - 3 = 0$ | $A: 1+2-3=0$ ✓; $B: 4-1-3=0$ ✓ |

---

## Final answer

$$
\boxed{
\text{Parametric form: } (x, y) = (1, 2) + t(3, -3), \quad t \in \mathbb{R}, \qquad
\text{General form: } x + y - 3 = 0
}
$$

- **Direction vector:** $v = (3, -3)$, or simplified $v_0 = (1, -1)$.
- **Normal vector:** $n = (1, 1)$, satisfying $n \cdot v = 0$.
- **Verification:** Substituting $A = (1, 2)$ gives $1 + 2 - 3 = 0$, and substituting $B = (4, -1)$ gives $4 + (-1) - 3 = 0$, confirming that both points lie on the line.s