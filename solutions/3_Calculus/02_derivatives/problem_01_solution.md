# Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line

## Given

Consider the polynomial function defined on $\mathbb{R}$ by

$$
f(x) = 3x^5 - 2x^3 + 7x - 4.
$$

## Problem statement

For

$$
f(x)=3x^5-2x^3+7x-4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

---

## Step 1: Mechanism — Linearity of Differentiation and the Power Rule

To differentiate any polynomial $P(x) = c_n x^n + c_{n-1} x^{n-1} + \cdots + c_1 x + c_0$, apply three foundational rules of differential calculus:

1. **Sum and Difference Rule:** The derivative of a finite sum or difference of differentiable functions is the sum or difference of their derivatives:

$$
\frac{d}{dx}[u(x) \pm v(x)] = u'(x) \pm v'(x).
$$

2. **Constant Multiple Rule:** Constant coefficients factor outside the derivative operator:

$$
\frac{d}{dx}[c \cdot u(x)] = c \cdot u'(x).
$$

3. **Power Rule and Constant Rule:** For any real exponent $n$, $\frac{d}{dx}(x^n) = n x^{n-1}$, and the derivative of any constant $c_0$ is $\frac{d}{dx}(c_0) = 0$.

Geometrically, for any point $(x_0, f(x_0))$ on the smooth curve $y = f(x)$, the value $f'(x_0)$ equals the **slope $m_{\text{tan}}$ of the tangent line** at $x = x_0$:
- If $f'(x_0) > 0$, the tangent line slopes upward from left to right and $f$ is locally increasing at $x_0$.
- If $f'(x_0) < 0$, the tangent line slopes downward from left to right and $f$ is locally decreasing at $x_0$.
- If $f'(x_0) = 0$, the tangent line is horizontal.

---

## Step 2: Find the Derivative $f'(x)$

Apply the sum, difference, and constant multiple rules term by term to $f(x) = 3x^5 - 2x^3 + 7x - 4$:

$$
f'(x) = \frac{d}{dx}(3x^5 - 2x^3 + 7x - 4)
$$

$$
f'(x) = 3\frac{d}{dx}(x^5) - 2\frac{d}{dx}(x^3) + 7\frac{d}{dx}(x^1) - \frac{d}{dx}(4)
$$

Now apply the power rule $\frac{d}{dx}(x^n) = n x^{n-1}$ to each term:
- $\frac{d}{dx}(x^5) = 5x^{5-1} = 5x^4$,
- $\frac{d}{dx}(x^3) = 3x^{3-1} = 3x^2$,
- $\frac{d}{dx}(x^1) = 1 \cdot x^{1-1} = x^0 = 1$,
- $\frac{d}{dx}(4) = 0$.

Substitute these derivatives back into $f'(x)$ and simplify:

$$
f'(x) = 3(5x^4) - 2(3x^2) + 7(1) - 0
$$

$$
\boxed{f'(x) = 15x^4 - 6x^2 + 7}
$$

---

## Step 3: Compute $f'(0)$ and $f'(1)$ and Determine Their Signs

### 1. At $x = 0$

Substitute $x = 0$ into $f'(x) = 15x^4 - 6x^2 + 7$:

$$
f'(0) = 15(0)^4 - 6(0)^2 + 7 = 0 - 0 + 7 = 7.
$$

- **Sign:** Since $7 > 0$, $f'(0)$ is **strictly positive** ($f'(0) > 0$).

### 2. At $x = 1$

Substitute $x = 1$ into $f'(x) = 15x^4 - 6x^2 + 7$:

$$
f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16.
$$

- **Sign:** Since $16 > 0$, $f'(1)$ is **strictly positive** ($f'(1) > 0$).

---

## Step 4: Geometric Interpretation — Tangent Line Slopes at $x = 0$ and $x = 1$

1. **At the point $(0, f(0)) = (0, -4)$:**
   - Because $f'(0) = 7 > 0$, the tangent line to the graph of $f$ at $(0, -4)$ has **positive slope** $m_{\text{tan}} = 7$ (its equation is $y = 7x - 4$).
   - Geometrically, the tangent line rises steeply from left to right ($7$ units up for every $1$ unit to the right), showing that the function $f(x)$ is increasing as its graph crosses the $y$-axis.
2. **At the point $(1, f(1)) = (1, 4)$:**
   - Because $f'(1) = 16 > 0$, the tangent line to the graph of $f$ at $(1, 4)$ also has **positive slope** $m_{\text{tan}} = 16$ (its equation is $y = 16x - 12$).
   - Geometrically, the tangent line at $x=1$ is more than twice as steep as the tangent line at $x=0$, since $16 > 2(7) = 14$. Both tangent slopes are positive, but the slope does not increase throughout the entire interval from $0$ to $1$.

*(Remark: Completing the square gives $f'(x) = 15\left(x^2 - \frac{1}{5}\right)^2 + \frac{32}{5} \ge 6.4 > 0$ for all $x \in \mathbb{R}$, so the graph of $f$ has a positive tangent slope everywhere.)*

---

## Step 5: Numerical Sanity Check via Difference Quotients

We can verify $f'(0) = 7$ and $f'(1) = 16$ using small forward increments $h = 0.001$ in $\frac{f(x_0 + h) - f(x_0)}{h}$:

- **Near $x_0 = 0$ ($f(0) = -4$):**

$$
\frac{f(0.001) - f(0)}{0.001}
= \frac{\left(3(0.001)^5 - 2(0.001)^3 + 7(0.001) - 4\right) - (-4)}{0.001}
= \frac{0.006999998000003}{0.001}
= 6.999998000003 \approx 7.
$$

- **Near $x_0 = 1$ ($f(1) = 4$):**

$$
f(1.001) = 3(1.001)^5 - 2(1.001)^3 + 7(1.001) - 4 = 4.016024028015003
$$

$$
\frac{f(1.001) - f(1)}{0.001}
= \frac{4.016024028015003 - 4}{0.001}
= \frac{0.016024028015003}{0.001}
\approx 16.024028015 \approx 16.
$$

---

## Summary Table

| Point $x_0$ | Point on Graph $(x_0, f(x_0))$ | Derivative Calculation | Value $f'(x_0)$ | Sign | Tangent Line Slope & Behavior |
|---|---|---|---|---|---|
| $x = 0$ | $(0, -4)$ | $15(0)^4 - 6(0)^2 + 7$ | $7$ | Positive ($> 0$) | Rises upward ($m = 7$); $f$ is increasing |
| $x = 1$ | $(1, 4)$ | $15(1)^4 - 6(1)^2 + 7$ | $16$ | Positive ($> 0$) | Rises more than twice as steeply ($m = 16 > 14$) |

---

## Final Answer

$$
\boxed{f'(x) = 15x^4 - 6x^2 + 7, \qquad f'(0) = 7, \qquad f'(1) = 16}
$$

- **Derivative:** $f'(x) = 15x^4 - 6x^2 + 7$.
- **Values and signs:** $f'(0) = 7 > 0$ (positive) and $f'(1) = 16 > 0$ (positive).
- **Geometric meaning:** At both $(0, -4)$ and $(1, 4)$, the tangent line slopes upward from left to right, indicating that $f$ is increasing at both points, with a tangent line at $x = 1$ ($m = 16$) more than twice as steep as at $x = 0$ ($m = 7$).