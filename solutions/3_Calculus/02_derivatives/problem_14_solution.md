# Problem 14. Derivatives of Inverse Functions

## Given

Consider the strictly increasing function defined on $\mathbb{R}$ by

$$
f(x) = x^3 + x,
$$

and its inverse function $f^{-1}$. Notice that $f(1) = 1^3 + 1 = 2$, so $f^{-1}(2) = 1$.

## Problem statement

For

$$
f(x)=x^3+x
$$

compute $(f^{-1})'(2)$ using the formula for the derivative of an inverse function. Explain why you do not need an explicit formula for $f^{-1}(y)$ to compute this derivative.

---

## Step 1: Mechanism — The Inverse Function Derivative Theorem

If $f$ is a one-to-one (invertible) differentiable function on an interval, and $f'(x_0) \neq 0$ at a point $x_0$ where $y_0 = f(x_0)$, then its inverse function $f^{-1}$ is differentiable at $y_0$, and its derivative is given by:

$$
(f^{-1})'(y_0) = \frac{1}{f'\!\left(f^{-1}(y_0)\right)} = \frac{1}{f'(x_0)}.
$$

Key properties of this mechanism:
- **Geometric reciprocity of slopes:** Reflecting the graph $y = f(x)$ across the line $y = x$ produces the graph $y = f^{-1}(x)$ and swaps the coordinates of the point of tangency from $(x_0, y_0)$ to $(y_0, x_0)$. Because the tangent line also reflects across $y = x$ (swapping $\Delta x$ and $\Delta y$), its slope $\frac{\Delta y}{\Delta x} = f'(x_0)$ becomes $\frac{\Delta x}{\Delta y} = \frac{1}{f'(x_0)}$.
- **Algebraic origin (Chain Rule):** Differentiating the defining identity $f(f^{-1}(y)) = y$ with respect to $y$ gives $f'(f^{-1}(y)) \cdot (f^{-1})'(y) = 1$, which immediately solves to $(f^{-1})'(y) = \frac{1}{f'(f^{-1}(y))}$.

---

## Step 2: Verify Invertibility and Find $x_0 = f^{-1}(2)$

1. **Confirm that $f$ is strictly increasing and invertible on $\mathbb{R}$:**
   Compute the derivative of $f(x) = x^3 + x$:

$$
f'(x) = \frac{d}{dx}(x^3 + x) = 3x^2 + 1.
$$

   Since $x^2 \ge 0$ for all $x \in \mathbb{R}$, we have $f'(x) = 3x^2 + 1 \ge 1 > 0$ everywhere. Thus $f$ is strictly increasing on all of $\mathbb{R}$, hence one-to-one with non-vanishing derivative everywhere.

   Furthermore, since

$$
\lim_{x\to-\infty}(x^3+x)=-\infty
\qquad\text{and}\qquad
\lim_{x\to+\infty}(x^3+x)=+\infty,
$$

   and $f$ is continuous on $\mathbb{R}$, the Intermediate Value Theorem guarantees that its range is all of $\mathbb{R}$. Therefore, $f$ is both one-to-one and onto, so it is globally invertible from $\mathbb{R}$ to $\mathbb{R}$.

2. **Solve $f(x_0) = 2$ to find $x_0 = f^{-1}(2)$:**
   We seek the unique real number $x_0$ satisfying

$$
x_0^3 + x_0 = 2 \iff x_0^3 + x_0 - 2 = 0.
$$

   Testing $x_0 = 1$ gives $1^3 + 1 = 2$. Factoring confirms uniqueness:

$$
x_0^3 + x_0 - 2 = (x_0 - 1)(x_0^2 + x_0 + 2) = 0.
$$

   Since the quadratic factor $x_0^2 + x_0 + 2 = \left(x_0 + \frac{1}{2}\right)^2 + \frac{7}{4} > 0$ has no real roots, $x_0 = 1$ is the unique real solution. Therefore:

$$
f^{-1}(2) = 1.
$$

---

## Step 3: Compute $(f^{-1})'(2)$ Using the Inverse Function Derivative Formula

1. **Evaluate $f'(x)$ at $x_0 = f^{-1}(2) = 1$:**

$$
f'(1) = 3(1)^2 + 1 = 3 + 1 = 4.
$$

2. **Apply the inverse function derivative formula $(f^{-1})'(2) = \frac{1}{f'(f^{-1}(2))}$:**

$$
(f^{-1})'(2) = \frac{1}{f'(1)} = \frac{1}{4}.
$$

Thus:

$$
\boxed{(f^{-1})'(2) = \frac{1}{4} = 0.25}
$$

---

## Step 4: Explain Why an Explicit Formula for $f^{-1}(y)$ Is Not Needed

1. **Pointwise evaluation requires only a single corresponding input $x_0$:**
   To compute $(f^{-1})'(y_0)$ at one specific output $y_0 = 2$, the formula $(f^{-1})'(y_0) = \frac{1}{f'(x_0)}$ needs only two local pieces of data:
   - the single preimage $x_0 = f^{-1}(2) = 1$ (found simply by solving $x^3 + x = 2$), and
   - the derivative $f'(x)$ of the *original* function $f$ evaluated at $x_0 = 1$.
2. **Global inversion is unnecessary for local slope:**
   Finding an explicit global formula $x = f^{-1}(y)$ for $y = x^3 + x$ requires solving a general depressed cubic $x^3 + x - y = 0$ via Cardano's formula:

$$
f^{-1}(y) = \sqrt[3]{\frac{y}{2} + \sqrt{\frac{y^2}{4} + \frac{1}{27}}} + \sqrt[3]{\frac{y}{2} - \sqrt{\frac{y^2}{4} + \frac{1}{27}}},
$$

   which is cumbersome to derive and even harder to differentiate directly (and for many invertible functions, such as $f(x) = x + e^x$, no elementary closed-form formula for $f^{-1}(y)$ exists at all). Because the tangent slope of $f^{-1}$ at $(2, 1)$ is strictly the reciprocal of the tangent slope of $f$ at $(1, 2)$, the Inverse Function Derivative Theorem completely bypasses symbolic inversion.

---

## Step 5: Numerical Sanity Check Around $y_0 = 2$

Near $x_0 = 1$, a small perturbation $\Delta x = 0.001$ maps forward under $f(x) = x^3 + x$ to:

$$
f(1.001) = (1.001)^3 + 1.001 = 1.003003001 + 1.001 = 2.004003001.
$$

Because $f^{-1}(2) = 1$ and $f^{-1}(2.004003001) = 1.001$, the difference quotient for $f^{-1}$ over $\Delta y = 2.004003001 - 2 = 0.004003001$ is:

$$
\frac{f^{-1}(2.004003001) - f^{-1}(2)}{2.004003001 - 2}
= \frac{1.001 - 1}{0.004003001}
= \frac{0.001}{0.004003001}
\approx 0.24981258 \approx 0.25.
$$

This confirms $(f^{-1})'(2) = \frac{1}{4} = 0.25$.

---

## Summary Table

| Step | Quantity / Equation | Calculation | Result |
|---|---|---|---|
| 1. Derivative of $f$ | $f'(x) = \frac{d}{dx}(x^3 + x)$ | $3x^2 + 1 \ge 1 > 0$ on $\mathbb{R}$, range $\mathbb{R}$ | $f'(x) = 3x^2 + 1$ ($f$ is globally invertible) |
| 2. Preimage of $y_0 = 2$ | Solve $f(x_0) = x_0^3 + x_0 = 2$ | $1^3 + 1 = 2$ (unique real root) | $x_0 = f^{-1}(2) = 1$ |
| 3. Slope of $f$ at $x_0 = 1$ | Evaluate $f'(1)$ | $3(1)^2 + 1 = 4$ | $f'(1) = 4$ |
| 4. Slope of $f^{-1}$ at $y_0 = 2$ | $(f^{-1})'(2) = \frac{1}{f'(f^{-1}(2))}$ | $\frac{1}{f'(1)} = \frac{1}{4}$ | $(f^{-1})'(2) = \frac{1}{4} = 0.25$ |

---

## Final Answer

$$
\boxed{(f^{-1})'(2) = \frac{1}{4}}
$$

- **Value of $(f^{-1})'(2)$:** Since $f(1) = 2 \iff f^{-1}(2) = 1$ and $f'(x) = 3x^2 + 1$ gives $f'(1) = 4$, the inverse derivative formula yields $(f^{-1})'(2) = \frac{1}{f'(1)} = \frac{1}{4}$.
- **Why an explicit formula for $f^{-1}(y)$ is unnecessary:** The derivative of $f^{-1}$ at $y_0 = 2$ depends only on the single corresponding point $x_0 = f^{-1}(2) = 1$ and the reciprocal of the tangent slope $f'(1)$ of the original function at $(1, 2)$, eliminating any need to solve $y = x^3 + x$ globally for $x$ in terms of $y$.