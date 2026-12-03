# Exercise 5. Relative Position of Two Lines

## Given

Consider the two lines in $\mathbb{R}^3$ given in vector-parametric form:

$$
L_1: (x, y, z) = (1, 1, 0) + t(1, 2, 1), \qquad t \in \mathbb{R},
$$

$$
L_2: (x, y, z) = (2, 0, 1) + s(0, 1, -1), \qquad s \in \mathbb{R}.
$$

## Problem statement

Analyze the position of

$$
L_1: (x, y, z) = (1, 1, 0) + t(1, 2, 1),
$$

$$
L_2: (x, y, z) = (2, 0, 1) + s(0, 1, -1).
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

---

## Step 1: Mechanism — Relative Position of Two Lines in $\mathbb{R}^3$

Let $L_1: X = P_1 + t v_1$ and $L_2: X = P_2 + s v_2$ be two lines in three-dimensional space $\mathbb{R}^3$, where $t, s \in \mathbb{R}$ are distinct parameters so that each line can be traversed independently. Comparing their direction vectors $v_1$ and $v_2$ and testing for common points yields four mutually exclusive cases:

**1. Parallel direction vectors:** If $v_2 = k v_1$ for some scalar $k \neq 0$, which is equivalent to $v_1 \times v_2 = \mathbf{0}$, there are two subcases:

- **Coincident lines:** $P_2 \in L_1$, meaning $\overrightarrow{P_1 P_2}$ is also parallel to $v_1$; the lines are identical and share infinitely many points.
- **Distinct parallel lines:** $P_2 \notin L_1$; the lines have no intersection points and lie in a single plane.

**2. Non-parallel direction vectors:** If $v_2 \neq k v_1$ for all $k \in \mathbb{R}$, which is equivalent to $v_1 \times v_2 \neq \mathbf{0}$, there are two subcases:

- **Intersecting lines:** The vector equation $P_1 + t v_1 = P_2 + s v_2$ has a unique solution pair $t$ and $s$; the lines meet at exactly one point and are coplanar.
- **Skew lines:** The vector equation $P_1 + t v_1 = P_2 + s v_2$ has no solution; the lines neither intersect nor are parallel, and they do not lie in any common plane.

---

## Step 2: Extract Points and Direction Vectors & Test for Parallelism

Read the anchor points and direction vectors directly from the parametric equations:

$$
P_1 = (1, 1, 0), \qquad v_1 = (1, 2, 1),
$$

$$
P_2 = (2, 0, 1), \qquad v_2 = (0, 1, -1).
$$

**Test whether $v_1$ and $v_2$ are parallel:**

Suppose there existed a scalar $k \in \mathbb{R}$ such that $v_2 = k v_1$, so $(0, 1, -1) = (k, 2k, k)$. Comparing the first two components gives:

$$
k = 0 \quad \text{and} \quad 2k = 1 \implies k = \frac{1}{2},
$$

which is a contradiction. Equivalently, their cross product is nonzero:

$$
v_1 \times v_2 = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \cr 1 & 2 & 1 \cr 0 & 1 & -1 \end{vmatrix} = (-2 - 1)\mathbf{i} - (-1 - 0)\mathbf{j} + (1 - 0)\mathbf{k} = (-3, 1, 1) \neq (0, 0, 0).
$$

Thus $v_1$ and $v_2$ are not parallel, which immediately rules out both coincident and parallel lines. The two lines must either intersect at a single point or be skew.

---

## Step 3: Solve the Intersection System $L_1(t) = L_2(s)$

Write out the scalar parametric equations of both lines:

$$
L_1: \begin{cases} x = 1 + t,\cr y = 1 + 2t,\cr z = t, \end{cases} \qquad L_2: \begin{cases} x = 2,\cr y = s,\cr z = 1 - s. \end{cases}
$$

Set the corresponding coordinates equal to test whether real numbers $t$ and $s$ produce the same point on both lines:

$$
\begin{cases}
1 + t = 2 & \text{Equation 1},\cr
1 + 2t = s & \text{Equation 2},\cr
t = 1 - s & \text{Equation 3}.
\end{cases}
$$

**1. Solve Equations 1 and 2 for $t$ and $s$:**

From Equation 1:

$$
1 + t = 2 \implies t = 1.
$$

Substitute $t = 1$ into Equation 2:

$$
s = 1 + 2(1) = 3.
$$

**2. Substitute $t = 1$ and $s = 3$ into Equation 3 to check consistency:**

$$
\text{Left-hand side: } t = 1, \qquad \text{Right-hand side: } 1 - s = 1 - 3 = -2.
$$

Since $1 \neq -2$, Equation 3 fails. Specifically, at $t = 1$, the line $L_1$ passes through $(2, 3, 1)$, whereas at $s = 3$, the line $L_2$ passes through $(2, 3, -2)$—matching in $x$ and $y$, but separated by $3$ units in $z$.

Therefore, the system is inconsistent and has no solution, so $L_1$ and $L_2$ do not intersect.

---

## Step 4: Classification, Justification, and Independent Verification

**1. Classification:**
The lines $L_1$ and $L_2$ are **skew**.

**2. Justification:**
By definition, two lines in $\mathbb{R}^3$ are skew when they are not parallel and do not intersect:

- Step 2 established that $v_1 = (1, 2, 1)$ and $v_2 = (0, 1, -1)$ are not scalar multiples, since $v_1 \times v_2 = (-3, 1, 1) \neq \mathbf{0}$, so $L_1$ and $L_2$ are not parallel.
- Step 3 proved that the system $L_1(t) = L_2(s)$ is inconsistent, since $1 \neq -2$, so $L_1$ and $L_2$ have no common point.

**3. Independent geometric verification via the scalar triple product:**
Two non-parallel lines in $\mathbb{R}^3$ lie in a common plane—and therefore intersect—if and only if the vector $\overrightarrow{P_1 P_2} = P_2 - P_1$ connecting their anchor points lies in the plane spanned by $v_1$ and $v_2$, meaning $\overrightarrow{P_1 P_2} \cdot (v_1 \times v_2) = 0$. Computing $\overrightarrow{P_1 P_2}$ gives:

$$
\overrightarrow{P_1 P_2} = (2, 0, 1) - (1, 1, 0) = (1, -1, 1).
$$

Taking the dot product with $v_1 \times v_2 = (-3, 1, 1)$ gives:

$$
\overrightarrow{P_1 P_2} \cdot (v_1 \times v_2) = (1, -1, 1) \cdot (-3, 1, 1) = 1(-3) + (-1)(1) + 1(1) = -3 - 1 + 1 = -3 \neq 0.
$$

Because the scalar triple product is nonzero, the vectors $\overrightarrow{P_1 P_2}$, $v_1$, and $v_2$ span a parallelepiped of positive volume $\lvert -3 \rvert = 3 > 0$. Thus $L_1$ and $L_2$ do not lie in any common plane, independently confirming that they are skew.

---

## Summary Table

| Check / Property | Method | Calculation | Conclusion |
|---|---|---|---|
| Direction vectors parallel? | Compare $v_1 = (1, 2, 1)$ and $v_2 = (0, 1, -1)$ | $v_1 \times v_2 = (-3, 1, 1) \neq \mathbf{0}$ | **No**, not parallel or coincident |
| Intersection system $L_1(t) = L_2(s)$ | Solve $x, y$, then test $z$ | $t = 1$ and $s = 3$ give $1 \neq -2$ | **Inconsistent**, no intersection point |
| Coplanarity check | Scalar triple product $\overrightarrow{P_1 P_2} \cdot (v_1 \times v_2)$ | $(1, -1, 1) \cdot (-3, 1, 1) = -3 \neq 0$ | **Non-coplanar** |
| Final classification | Non-parallel and non-intersecting | Both criteria satisfied | **Skew lines** |

---

## Final answer

$$
\boxed{\text{The lines } L_1 \text{ and } L_2 \text{ are skew (they neither intersect nor are parallel).}}
$$

- **Not parallel:** Their direction vectors $v_1 = (1, 2, 1)$ and $v_2 = (0, 1, -1)$ are not scalar multiples of each other, as shown by $v_1 \times v_2 = (-3, 1, 1) \neq \mathbf{0}$.
- **No intersection:** Equating coordinates yields $t = 1$ from $x$ and $s = 3$ from $y$, which contradicts the $z$-equation because $1 \neq 1 - 3 = -2$.
- **Justification:** Because $L_1$ and $L_2$ are neither parallel nor intersecting—and are non-coplanar, with $\overrightarrow{P_1 P_2} \cdot (v_1 \times v_2) = -3 \neq 0$—they are skew lines.