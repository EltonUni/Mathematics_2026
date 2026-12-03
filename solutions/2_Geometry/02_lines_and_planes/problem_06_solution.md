# Exercise 6. Angle Between Planes

## Given

Consider the two planes in $\mathbb{R}^3$ given in general Cartesian form:

$$
\Pi_1: x + y + z = 1, \qquad \Pi_2: x - y = 2.
$$

## Problem statement

Given

$$
\Pi_1: x + y + z = 1, \qquad \Pi_2: x - y = 2.
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

---

## Step 1: Mechanism — Normal Vectors, Parallelism, and Angle Between Planes

Every plane $\Pi: Ax + By + Cz = d$ in $\mathbb{R}^3$ has a **nonzero normal vector** $n = (A, B, C)$ perpendicular to the plane:

**1. Parallelism criterion:** Two planes $\Pi_1$ and $\Pi_2$ with normal vectors $n_1$ and $n_2$ are **parallel** (or coincident) **if and only if** their normal vectors are parallel—that is, one is a nonzero scalar multiple of the other:

$$
\Pi_1 \parallel \Pi_2 \iff n_2 = k\,n_1 \text{ for some } k \neq 0 \iff n_1 \times n_2 = \mathbf{0}.
$$

If $n_1$ and $n_2$ are not scalar multiples of each other, the two planes are **not parallel** and must intersect along a straight line.

**2. Dihedral angle formula:** By convention, the angle $\theta$ between two intersecting planes is defined as the **acute** (or right) angle $\theta \in [0, \frac{\pi}{2}]$ (i.e., $[0^\circ, 90^\circ]$) between their normal lines:

$$
\cos\theta = \frac{|n_1 \cdot n_2|}{\|n_1\|\,\|n_2\|}, \qquad \theta = \arccos\!\left(\frac{|n_1 \cdot n_2|}{\|n_1\|\,\|n_2\|}\right).
$$

---

## Step 2: Extract Normal Vectors and Decide Whether the Planes Are Parallel

Read the coefficients of $x$, $y$, and $z$ from each plane equation (noting that $x - y = 2$ is $1x - 1y + 0z = 2$):

$$
n_1 = (1, 1, 1), \qquad n_2 = (1, -1, 0).
$$

Both vectors are nonzero ($\|n_1\| = \sqrt{3} \neq 0$ and $\|n_2\| = \sqrt{2} \neq 0$).

**Test whether $n_1$ and $n_2$ are parallel:**

Suppose there existed a scalar $k \in \mathbb{R}$ such that $n_2 = k\,n_1$, i.e., $(1, -1, 0) = (k, k, k)$. Comparing components gives:

$$
k = 1, \qquad k = -1, \qquad k = 0,
$$

which is a contradiction. Equivalently, their cross product is nonzero:

$$
n_1 \times n_2 = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \cr 1 & 1 & 1 \cr 1 & -1 & 0 \end{vmatrix} = \big(0 - (-1)\big)\mathbf{i} - (0 - 1)\mathbf{j} + (-1 - 1)\mathbf{k} = (1, 1, -2) \neq (0, 0, 0).
$$

Therefore, $n_1$ and $n_2$ are **not parallel**, so **the planes $\Pi_1$ and $\Pi_2$ are not parallel** (they intersect along a line).

---

## Step 3: Compute the Angle Between $\Pi_1$ and $\Pi_2$

**1. Compute the dot product $n_1 \cdot n_2$:**

$$
n_1 \cdot n_2 = (1, 1, 1) \cdot (1, -1, 0) = 1(1) + 1(-1) + 1(0) = 1 - 1 + 0 = 0.
$$

**2. Compute the Euclidean norms $\|n_1\|$ and $\|n_2\|$:**

$$
\|n_1\| = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}, \qquad \|n_2\| = \sqrt{1^2 + (-1)^2 + 0^2} = \sqrt{2}.
$$

**3. Compute $\cos\theta$ and $\theta$:**

$$
\cos\theta = \frac{|n_1 \cdot n_2|}{\|n_1\|\,\|n_2\|} = \frac{|0|}{\sqrt{3} \cdot \sqrt{2}} = \frac{0}{\sqrt{6}} = 0.
$$

Taking the inverse cosine on $[0^\circ, 90^\circ]$ gives:

$$
\theta = \arccos(0) = 90^\circ \quad \left(\text{or } \frac{\pi}{2}\text{ rad}\right).
$$

Since $n_1 \cdot n_2 = 0$, the normal vectors are orthogonal, meaning $\Pi_1$ and $\Pi_2$ are **perpendicular planes**.

Therefore:

$$
\boxed{\theta = 90^\circ \ \left(\frac{\pi}{2}\text{ rad}\right)}
$$

---

## Step 4: Why Normal Vectors Alone Are Enough for This Calculation

Knowing only $n_1$ and $n_2$ (without finding the line of intersection or using the constant terms $1$ and $2$) is completely sufficient for three geometric reasons:

**1. Translation invariance (independence from the constant terms):**
In $Ax + By + Cz = d$, the normal vector $n = (A, B, C)$ completely fixes the **orientation (tilt)** of the plane in $\mathbb{R}^3$, whereas the constant $d$ only translates the plane parallel to itself. Shifting a plane parallel to itself does not change the angle it makes with another plane, so $d_1 = 1$ and $d_2 = 2$ have no effect on $\theta$.

**2. Preservation of angles under a $90^\circ$ cross-sectional rotation:**
Consider a cross-section sliced perpendicular to the line of intersection of $\Pi_1$ and $\Pi_2$. In this cross-sectional plane, $\Pi_1$ and $\Pi_2$ appear as two lines meeting at the dihedral angle $\theta$, while $n_1$ and $n_2$ lie in that same cross-sectional plane perpendicular to those respective lines. Rotating both lines by $90^\circ$ produces the directions of $n_1$ and $n_2$; because a rigid rotation preserves angles, the angle between the normal lines equals the angle between the planes.

**3. Independence from normal orientation (the absolute value $|n_1 \cdot n_2|$):**
A plane has two opposite normal directions ($\pm n$). Using $|n_1 \cdot n_2|$ in $\cos\theta = \frac{|n_1 \cdot n_2|}{\|n_1\|\,\|n_2\|}$ ensures the same acute/right angle $\theta \in [0^\circ, 90^\circ]$ regardless of whether the equation is multiplied by $-1$ (and here $n_1 \cdot n_2 = 0$ directly confirms orthogonality).

---

## Summary Table

| Step / Quantity | Formula / Method | Calculation | Result |
|---|---|---|---|
| Normal vectors | Coefficients of $(x, y, z)$ | $\Pi_1: x+y+z=1$, $\Pi_2: x-y+0z=2$ | $n_1 = (1, 1, 1)$, $n_2 = (1, -1, 0)$ |
| Parallelism test | Check $n_2 = k\,n_1$ or $n_1 \times n_2$ | $n_1 \times n_2 = (1, 1, -2) \neq \mathbf{0}$ | **Not parallel** |
| Dot product $n_1 \cdot n_2$ | $1(1) + 1(-1) + 1(0)$ | $1 - 1 + 0$ | $0$ ($n_1 \perp n_2$) ✓ |
| Angle $\theta$ between planes | $\arccos\!\left(\frac{\lvert n_1 \cdot n_2 \rvert}{\lVert n_1 \rVert\,\lVert n_2 \rVert}\right)$ | $\arccos\!\left(\frac{0}{\sqrt{6}}\right) = \arccos(0)$ | $90^\circ$ ($\frac{\pi}{2}\text{ rad}$) |

---

## Final answer

$$
\boxed{
\text{Not parallel } (n_1 \times n_2 = (1, 1, -2) \neq \mathbf{0}), \qquad
\theta = 90^\circ \ \left(\frac{\pi}{2}\text{ rad}\right)
}
$$

- **Parallelism:** The normal vectors $n_1 = (1, 1, 1)$ and $n_2 = (1, -1, 0)$ are not scalar multiples of each other, so $\Pi_1$ and $\Pi_2$ are **not parallel**.
- **Angle:** Because $n_1 \cdot n_2 = 0$, the normal vectors are perpendicular and the angle between the two planes is $\theta = 90^\circ$ ($\frac{\pi}{2}\text{ rad}$).
- **Why normals suffice:** Normal vectors uniquely encode each plane's orientation in space (while the right-hand-side constants only shift the planes without changing their tilt), and rotating two intersecting lines by $90^\circ$ into their normal directions preserves the angle between them.