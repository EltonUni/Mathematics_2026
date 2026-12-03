# Exercise 15. Complete Classification of a Line Relative to a Plane

## Given

Consider a general line $L$ and a general plane $\Pi$ in $\mathbb{R}^3$:

$$
L: x(t) = p + t v, \qquad t \in \mathbb{R}, \qquad \Pi: n \cdot x = d,
$$

where $p \in \mathbb{R}^3$ is an anchor point on $L$, $v \in \mathbb{R}^3$ with $v \neq \mathbf{0}$ is a direction vector of $L$, $n \in \mathbb{R}^3$ with $n \neq \mathbf{0}$ is a normal vector to $\Pi$, and $d \in \mathbb{R}$ is a scalar constant.

## Problem statement

Let

$$
L: p + t v, \qquad \Pi: n \cdot x = d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

---

## Step 1: Mechanism — Algebraic and Geometric Derivation of the Classification

A point $x(t) = p + t v$ on the line $L$ belongs to the plane $\Pi$ if and only if it satisfies the plane equation $n \cdot x = d$:

$$
n \cdot (p + t v) = d.
$$

Using the linearity of the dot product, expand the left-hand side and isolate the term containing the parameter $t$:

$$
n \cdot p + t(n \cdot v) = d \iff (n \cdot v)t = d - n \cdot p.
$$

This is a single linear equation of the form $a t = b$ in one real unknown $t \in \mathbb{R}$, with coefficient $a = n \cdot v$ and right-hand side $b = d - n \cdot p$:

**1. Geometric meaning of $n \cdot v$:**
Because $n$ is perpendicular to $\Pi$, the dot product $n \cdot v$ measures the component of the line's direction $v$ along the normal direction.
- If $n \cdot v \neq 0$, moving along $L$ changes the signed distance to $\Pi$, so the line is not parallel to the plane and must cross it once.
- If $n \cdot v = 0$, we have $v \perp n$, meaning the direction vector $v$ is parallel to the plane $\Pi$.

**2. Geometric meaning of $n \cdot p - d$:**
The signed distance from the anchor point $p \in L$ to the plane $\Pi$ is $\frac{n \cdot p - d}{\lVert n \rVert}$. Thus $n \cdot p = d$ holds if and only if the anchor point $p$ lies directly on $\Pi$.

---

## Step 2: Complete Classification Criterion

Assuming $v \neq \mathbf{0}$ and $n \neq \mathbf{0}$, the relative position of $L: x(t) = p + t v$ and $\Pi: n \cdot x = d$ is completely determined by the two scalar quantities $n \cdot v$ and $n \cdot p - d$:

### Case 1: One unique intersection point

- **Condition:**

$$
n \cdot v \neq 0.
$$

- **Algebraic consequence:** The linear equation $(n \cdot v)t = d - n \cdot p$ has a nonzero coefficient on $t$ and therefore admits the unique solution

$$
t^{\ast} = \frac{d - n \cdot p}{n \cdot v}.
$$

- **Geometric conclusion:** The line $L$ pierces the plane $\Pi$ transversely at the single point $Q = p + t^{\ast} v$.

### Case 2: Strictly parallel with no common points

- **Conditions:**

$$
n \cdot v = 0 \qquad \text{and} \qquad n \cdot p \neq d.
$$

- **Algebraic consequence:** The linear equation reduces to $0 \cdot t = d - n \cdot p \neq 0$, which is inconsistent and has no solution $t \in \mathbb{R}$.
- **Geometric conclusion:** The direction $v$ is orthogonal to $n$, so $L$ runs parallel to $\Pi$, while the anchor point $p$ lies outside $\Pi$ at a constant nonzero distance $\frac{\lvert n \cdot p - d \rvert}{\lVert n \rVert} > 0$. Thus $L \cap \Pi = \emptyset$.

### Case 3: Line contained entirely in the plane

- **Conditions:**

$$
n \cdot v = 0 \qquad \text{and} \qquad n \cdot p = d.
$$

- **Algebraic consequence:** The linear equation reduces to $0 \cdot t = 0$, which is satisfied by every real number $t \in \mathbb{R}$.
- **Geometric conclusion:** The line starts at a point $p \in \Pi$ and moves exclusively in a direction $v \perp n$ parallel to $\Pi$, so every point of $L$ lies inside $\Pi$, meaning $L \subset \Pi$.

---

## Step 3: Numerical Example 1 — One Intersection Point

Fix the reference plane $\Pi$ in $\mathbb{R}^3$:

$$
\Pi: x + y + z = 3, \qquad \text{so} \qquad n = (1, 1, 1), \quad d = 3.
$$

Define the line $L_1$ through $p_1 = (0, 0, 0)$ with direction vector $v_1 = (1, 1, 1)$:

$$
L_1: x(t) = (0, 0, 0) + t(1, 1, 1) = (t, t, t), \qquad t \in \mathbb{R}.
$$

**1. Check the classification condition:**

$$
n \cdot v_1 = (1, 1, 1) \cdot (1, 1, 1) = 1 + 1 + 1 = 3 \neq 0.
$$

Because $n \cdot v_1 \neq 0$, Case 1 applies: $L_1$ intersects $\Pi$ at a unique point.

**2. Compute and verify the intersection point:**

Using the formula $t^{\ast} = \frac{d - n \cdot p_1}{n \cdot v_1}$ with $n \cdot p_1 = (1, 1, 1) \cdot (0, 0, 0) = 0$:

$$
t^{\ast} = \frac{3 - 0}{3} = 1 \implies Q = (0, 0, 0) + 1(1, 1, 1) = (1, 1, 1).
$$

Substituting $Q = (1, 1, 1)$ into $\Pi$ gives $1 + 1 + 1 = 3$, confirming that $Q$ is the unique common point. $\checkmark$

---

## Step 4: Numerical Example 2 — Strictly Parallel with No Common Points

Keep the same plane $\Pi: x + y + z = 3$ with $n = (1, 1, 1)$ and $d = 3$. Define the line $L_2$ through $p_2 = (0, 0, 0)$ with direction vector $v_2 = (1, -1, 0)$:

$$
L_2: x(t) = (0, 0, 0) + t(1, -1, 0) = (t, -t, 0), \qquad t \in \mathbb{R}.
$$

**1. Check the classification conditions:**

$$
n \cdot v_2 = (1, 1, 1) \cdot (1, -1, 0) = 1 - 1 + 0 = 0,
$$

$$
n \cdot p_2 = (1, 1, 1) \cdot (0, 0, 0) = 0 \neq 3 = d.
$$

Because $n \cdot v_2 = 0$ and $n \cdot p_2 \neq d$, Case 2 applies: $L_2$ is strictly parallel to $\Pi$ and has no common points with it.

**2. Verify directly via substitution and distance:**

Substituting $x(t) = (t, -t, 0)$ into $x + y + z = 3$ yields:

$$
t + (-t) + 0 = 3 \iff 0 = 3,
$$

which is false for all $t \in \mathbb{R}$. Every point of $L_2$ stays at constant Euclidean distance $\frac{\lvert 0 - 3 \rvert}{\sqrt{1^2 + 1^2 + 1^2}} = \frac{3}{\sqrt{3}} = \sqrt{3}$ from $\Pi$. $\checkmark$

---

## Step 5: Numerical Example 3 — Line Contained in the Plane

Keep the same plane $\Pi: x + y + z = 3$ with $n = (1, 1, 1)$ and $d = 3$. Define the line $L_3$ through $p_3 = (1, 1, 1)$ with direction vector $v_3 = (1, -1, 0)$:

$$
L_3: x(t) = (1, 1, 1) + t(1, -1, 0) = (1 + t,\ 1 - t,\ 1), \qquad t \in \mathbb{R}.
$$

**1. Check the classification conditions:**

$$
n \cdot v_3 = (1, 1, 1) \cdot (1, -1, 0) = 1 - 1 + 0 = 0,
$$

$$
n \cdot p_3 = (1, 1, 1) \cdot (1, 1, 1) = 1 + 1 + 1 = 3 = d.
$$

Because $n \cdot v_3 = 0$ and $n \cdot p_3 = d$, Case 3 applies: $L_3$ lies entirely inside $\Pi$.

**2. Verify directly for all $t \in \mathbb{R}$:**

Substituting $x(t) = (1 + t,\ 1 - t,\ 1)$ into $x + y + z = 3$ yields:

$$
(1 + t) + (1 - t) + 1 = 3 \iff 3 = 3,
$$

which holds identically for every $t \in \mathbb{R}$, confirming $L_3 \subset \Pi$. $\checkmark$

---

## Summary Table

| Case | Condition on $n \cdot v$ | Condition on $n \cdot p$ | Solution for $t$ | Numerical Example with $\Pi: x + y + z = 3$ | Outcome |
|---|---|---|---|---|---|
| 1. One intersection point | $n \cdot v \neq 0$ | Any value in $\mathbb{R}$ | Unique $t^{\ast} = \frac{d - n \cdot p}{n \cdot v}$ | $L_1: (0,0,0) + t(1,1,1)$ | Single point $Q = (1, 1, 1)$ |
| 2. Parallel, no common points | $n \cdot v = 0$ | $n \cdot p \neq d$ | No solution | $L_2: (0,0,0) + t(1,-1,0)$ | $L_2 \cap \Pi = \emptyset$, distance $\sqrt{3}$ |
| 3. Line contained in plane | $n \cdot v = 0$ | $n \cdot p = d$ | All $t \in \mathbb{R}$ | $L_3: (1,1,1) + t(1,-1,0)$ | $L_3 \subset \Pi$, holds for all $t \in \mathbb{R}$ |

---

## Final answer

$$
\boxed{
\begin{aligned}
\text{1. One intersection point:} & \quad n \cdot v \neq 0 \cr
\text{2. Parallel, no common points:} & \quad n \cdot v = 0 \text{ and } n \cdot p \neq d \cr
\text{3. Line contained in plane:} & \quad n \cdot v = 0 \text{ and } n \cdot p = d
\end{aligned}
}
$$

- **General mechanism:** Substituting $x = p + t v$ into $n \cdot x = d$ gives $(n \cdot v)t = d - n \cdot p$. A nonzero dot product $n \cdot v \neq 0$ yields the unique parameter $t^{\ast} = \frac{d - n \cdot p}{n \cdot v}$; when $n \cdot v = 0$, the line is directionally parallel to $\Pi$ and either misses $\Pi$ completely when $n \cdot p \neq d$ or lies entirely inside $\Pi$ when $n \cdot p = d$.
- **Numerical illustrations with $\Pi: x + y + z = 3$:**
  1. **One intersection:** $L_1: (0, 0, 0) + t(1, 1, 1)$ has $n \cdot v_1 = 3 \neq 0$ and intersects $\Pi$ at $Q = (1, 1, 1)$.
  2. **Strictly parallel:** $L_2: (0, 0, 0) + t(1, -1, 0)$ has $n \cdot v_2 = 0$ and $n \cdot p_2 = 0 \neq 3$, so it never meets $\Pi$.
  3. **Contained in $\Pi$:** $L_3: (1, 1, 1) + t(1, -1, 0)$ has $n \cdot v_3 = 0$ and $n \cdot p_3 = 3 = d$, so it lies entirely in $\Pi$.