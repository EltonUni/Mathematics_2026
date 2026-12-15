# Problem 10. The Tangent Line as an Application of the Derivative

## Given

Consider the quadratic function defined on $\mathbb{R}$ by

$$
f(x) = x^2 - 3x + 1,
$$

and the target point at $x_0 = 2$.

## Problem statement

For

$$
f(x)=x^2-3x+1
$$

find the equation of the tangent line at the point with $x=2$. Give the point of tangency, the value $f'(2)$, the equation of the line, and verify that the point lies on the obtained tangent line.

---

## Step 1: Mechanism — Point-Slope Form of the Tangent Line

If a function $f$ is differentiable at $x = x_0$, the tangent line to the graph $y = f(x)$ at $x_0$ is the unique straight line that passes through the **point of tangency** $(x_0, f(x_0))$ with **slope** $m = f'(x_0)$.

Using the point-slope form of a line, the tangent line equation is:

$$
y - f(x_0) = f'(x_0)(x - x_0),
$$

which can be rewritten in slope-intercept form ($y = mx + b$) as:

$$
y = f'(x_0)(x - x_0) + f(x_0).
$$

---

## Step 2: Find the Point of Tangency $(2, f(2))$

Evaluate the original function $f(x) = x^2 - 3x + 1$ at $x_0 = 2$:

$$
f(2) = 2^2 - 3(2) + 1 = 4 - 6 + 1 = -1.
$$

Therefore, the **point of tangency** is:

$$
\boxed{(2, -1)}
$$

---

## Step 3: Compute the Derivative $f'(x)$ and Evaluate $f'(2)$

Differentiate $f(x) = x^2 - 3x + 1$ term by term using linearity and the Power Rule:

$$
f'(x) = \frac{d}{dx}(x^2 - 3x + 1) = 2x - 3.
$$

Now evaluate $f'(x)$ at $x_0 = 2$ to find the slope of the tangent line:

$$
f'(2) = 2(2) - 3 = 4 - 3 = 1.
$$

Therefore, the slope of the tangent line at $x = 2$ is:

$$
\boxed{f'(2) = 1}
$$

---

## Step 4: Find the Equation of the Tangent Line

Substitute the point of tangency $(x_0, y_0) = (2, -1)$ and the slope $m = f'(2) = 1$ into the point-slope formula $y - y_0 = m(x - x_0)$:

$$
y - (-1) = 1 \cdot (x - 2)
$$

$$
y + 1 = x - 2
$$

Subtract $1$ from both sides to write the equation in slope-intercept form:

$$
\boxed{y = x - 3}
$$

*(In general form, this line can also be written as $x - y - 3 = 0$.)*

---

## Step 5: Verify That the Point of Tangency Lies on the Tangent Line

To confirm that the point of tangency $(2, -1)$ lies on the obtained line $y = x - 3$, substitute $x = 2$ into the right-hand side of the line's equation and compare with $y = -1$:

$$
y = 2 - 3 = -1.
$$

Since $y = -1 = f(2)$, the coordinates $(2, -1)$ satisfy the equation $y = x - 3$, verifying that the point of tangency lies on the tangent line.

---

## Step 6: Numerical and Algebraic Sanity Check Near $x_0 = 2$

1. **Difference quotient check ($h = 0.001$):**

$$
f(2.001) = (2.001)^2 - 3(2.001) + 1 = 4.004001 - 6.003 + 1 = -0.998999
$$

$$
\frac{f(2.001) - f(2)}{0.001} = \frac{-0.998999 - (-1)}{0.001} = \frac{0.001001}{0.001} = 1.001 \approx 1.
$$

2. **Tangency condition (unique intersection):** Setting $f(x) = x - 3$ gives $x^2 - 3x + 1 = x - 3 \iff x^2 - 4x + 4 = 0 \iff (x - 2)^2 = 0$, confirming that $y = x - 3$ meets the parabola $y = x^2 - 3x + 1$ with multiplicity $2$ at $(2, -1)$ and lies strictly below the parabola for all $x \neq 2$.

---

## Summary Table

| Component | Formula / Method | Calculation at $x = 2$ | Result |
|---|---|---|---|
| Point of tangency $(2, f(2))$ | Evaluate $f(x) = x^2 - 3x + 1$ at $x = 2$ | $f(2) = 2^2 - 3(2) + 1 = -1$ | $(2, -1)$ |
| Slope $f'(2)$ | Differentiate $f'(x) = 2x - 3$ and evaluate at $x = 2$ | $f'(2) = 2(2) - 3 = 1$ | $f'(2) = 1$ |
| Tangent line equation | Point-slope form $y - f(2) = f'(2)(x - 2)$ | $y - (-1) = 1(x - 2) \implies y = x - 3$ | $y = x - 3$ |
| Point-on-line verification | Substitute $(x, y) = (2, -1)$ into $y = x - 3$ | $-1 = 2 - 3 = -1$ (True) | Verified |

---

## Final Answer

- **Point of tangency:**

$$
\boxed{(2, -1)}
$$

- **Slope at $x = 2$:**

$$
\boxed{f'(2) = 1}
$$

- **Equation of the tangent line:**

$$
\boxed{y = x - 3}
$$

- **Verification:** Substituting $x = 2$ into $y = x - 3$ gives $y = 2 - 3 = -1 = f(2)$, confirming that $(2, -1)$ lies on the tangent line.