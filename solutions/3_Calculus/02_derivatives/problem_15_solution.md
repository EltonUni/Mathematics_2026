# Problem 15. Horizontal Tangents and Critical Points

## Given

Consider the cubic polynomial function defined on $\mathbb{R}$ by

$$
f(x) = x^3 - 3x^2 - 9x + 5.
$$

## Problem statement

For

$$
f(x)=x^3-3x^2-9x+5
$$

find all points on the graph where the tangent line is horizontal. Compute the derivative, solve the equation $f'(x)=0$, and return the corresponding points $(x,f(x))$.

---

## Step 1: Mechanism — Horizontal Tangents and Stationary (Critical) Points

The slope of the tangent line to the graph $y = f(x)$ at any point $(x, f(x))$ is given by the derivative $f'(x)$.

- A line in the $xy$-plane is **horizontal** if and only if its slope equals zero ($m_{\text{tan}} = 0$).
- Because a polynomial $f(x)$ is differentiable everywhere on $\mathbb{R}$, its critical points are precisely the stationary points where the first derivative vanishes:

$$
f'(x) = 0.
$$

- Each real root $x_0$ of $f'(x) = 0$ corresponds to a point of horizontal tangency $(x_0, f(x_0))$ on the graph of $f$, where the tangent line has equation $y = f(x_0)$.

---

## Step 2: Compute the Derivative $f'(x)$

Differentiate $f(x) = x^3 - 3x^2 - 9x + 5$ term by term using linearity and the Power Rule:

$$
f'(x) = \frac{d}{dx}(x^3) - 3\frac{d}{dx}(x^2) - 9\frac{d}{dx}(x) + \frac{d}{dx}(5)
$$

$$
f'(x) = 3x^2 - 3(2x) - 9(1) + 0
$$

Simplifying gives the quadratic derivative:

$$
\boxed{f'(x) = 3x^2 - 6x - 9}
$$

---

## Step 3: Solve the Equation $f'(x) = 0$

Set the derivative equal to zero to find all $x$-coordinates where the tangent line is horizontal:

$$
3x^2 - 6x - 9 = 0.
$$

Divide both sides by the common factor $3$:

$$
x^2 - 2x - 3 = 0.
$$

Factor the quadratic expression (seeking two integers whose product is $-3$ and whose sum is $-2$, namely $-3$ and $+1$):

$$
(x - 3)(x + 1) = 0.
$$

Applying the zero-product property yields two distinct real roots:

$$
x_1 = -1 \qquad \text{and} \qquad x_2 = 3.
$$

---

## Step 4: Find the Corresponding Points $(x, f(x))$ on the Graph

Evaluate the original function $f(x) = x^3 - 3x^2 - 9x + 5$ at each solution $x_1 = -1$ and $x_2 = 3$:

1. **At $x_1 = -1$:**

$$
f(-1) = (-1)^3 - 3(-1)^2 - 9(-1) + 5 = -1 - 3 + 9 + 5 = 10.
$$

   This gives the first point of horizontal tangency:

$$
(-1, 10)
$$

   *(with horizontal tangent line $y = 10$).*

2. **At $x_2 = 3$:**

$$
f(3) = (3)^3 - 3(3)^2 - 9(3) + 5 = 27 - 27 - 27 + 5 = -22.
$$

   This gives the second point of horizontal tangency:

$$
(3, -22)
$$

   *(with horizontal tangent line $y = -22$).*

---

## Step 5: Numerical and Derivative-Sign Sanity Check

1. **Sign classification of the critical points:**
   Since $f'(x) = 3(x + 1)(x - 3)$:
   - On $(-\infty, -1)$, $f'(x) > 0$ ($f$ increases up to $(-1, 10)$);
   - On $(-1, 3)$, $f'(x) < 0$ ($f$ decreases from $(-1, 10)$ down to $(3, -22)$);
   - On $(3, +\infty)$, $f'(x) > 0$ ($f$ increases away from $(3, -22)$).
   Thus $(-1, 10)$ is a local maximum and $(3, -22)$ is a local minimum, confirming horizontal tangents at both points.

2. **Difference quotient check with $h = 0.001$:**
   - **Around $x_1 = -1$ ($f(-1) = 10$):**

$$
f(-0.999) = (-0.999)^3 - 3(-0.999)^2 - 9(-0.999) + 5 = -0.997002999 - 2.994003 + 8.991 + 5 = 9.999994001
$$

$$
\frac{f(-0.999) - f(-1)}{0.001} = \frac{9.999994001 - 10}{0.001} = -0.005999 \approx 0.
$$

   - **Around $x_2 = 3$ ($f(3) = -22$):**

$$
f(3.001) = (3.001)^3 - 3(3.001)^2 - 9(3.001) + 5 = 27.027009001 - 27.018003 - 27.009 + 5 = -21.999993999
$$

$$
\frac{f(3.001) - f(3)}{0.001} = \frac{-21.999993999 - (-22)}{0.001} = 0.006001 \approx 0.
$$

---

## Summary Table

| Critical $x$-value | Derivative Check $f'(x) = 3(x+1)(x-3)$ | Function Value $f(x) = x^3 - 3x^2 - 9x + 5$ | Point $(x, f(x))$ | Horizontal Tangent Line & Nature |
|---|---|---|---|---|
| $x_1 = -1$ | $f'(-1) = 3(0)(-4) = 0$ | $f(-1) = (-1)^3 - 3(-1)^2 - 9(-1) + 5 = 10$ | $(-1, 10)$ | $y = 10$ (local maximum) |
| $x_2 = 3$ | $f'(3) = 3(4)(0) = 0$ | $f(3) = 3^3 - 3(3)^2 - 9(3) + 5 = -22$ | $(3, -22)$ | $y = -22$ (local minimum) |

---

## Final Answer

- **Derivative:**

$$
\boxed{f'(x) = 3x^2 - 6x - 9 = 3(x + 1)(x - 3)}
$$

- **Solutions to $f'(x) = 0$:** $x = -1$ and $x = 3$.
- **Points on the graph with horizontal tangent lines:**

$$
\boxed{(-1, 10) \quad \text{and} \quad (3, -22)}
$$