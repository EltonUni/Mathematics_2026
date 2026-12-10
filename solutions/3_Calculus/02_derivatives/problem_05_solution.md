# Problem 5. The Chain Rule as Working Through Layers

## Given

Consider the composite polynomial function defined on $\mathbb{R}$ by

$$
f(x) = (3x^2 - 2x + 1)^5.
$$

## Problem statement

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

---

## Step 1: Mechanism — The Chain Rule and Rates of Change Across Layers

When a function is formed as a composition $f(x) = g(u(x))$—meaning the input $x$ first passes through an **inner function** $u = u(x)$ and the resulting value $u$ then passes through an **outer function** $y = g(u)$—its derivative is given by the **Chain Rule**:

$$
\frac{d}{dx}[g(u(x))] = g'(u(x)) \cdot u'(x), \qquad \text{or in Leibniz notation:} \qquad \frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}.
$$

Key principles of this mechanism:

1. **Differentiate the outer layer first, evaluated at the inner function:** Treat the inner expression $u(x)$ as a single variable $u$ when differentiating $g(u)$, keeping $u(x)$ intact inside $g'(u(x))$.
2. **Multiply by the derivative of the inner layer:** Because $u$ itself varies with $x$ at rate $u'(x) = \frac{du}{dx}$, a small change $\Delta x$ produces $\Delta u \approx u'(x)\,\Delta x$, which in turn produces $\Delta y \approx g'(u)\,\Delta u \approx g'(u(x)) \cdot u'(x)\,\Delta x$.

---

## Step 2: Identify the Inner and Outer Functions and Compute Their Derivatives

Decompose $f(x) = (3x^2 - 2x + 1)^5$ into two sequential layers:

$$
x \longmapsto u = 3x^2 - 2x + 1 \longmapsto y = u^5.
$$

### 1. Inner Function $u(x)$ and Its Derivative

- **Inner function:**

$$
u(x) = 3x^2 - 2x + 1
$$

- **Derivative of the inner function:** Differentiating term by term using the Power Rule gives

$$
u'(x) = \frac{d}{dx}(3x^2 - 2x + 1) = 6x - 2 = 2(3x - 1).
$$

### 2. Outer Function $g(u)$ and Its Derivative

- **Outer function:**

$$
g(u) = u^5
$$

- **Derivative of the outer function:** Differentiating with respect to $u$ using the Power Rule gives

$$
g'(u) = \frac{d}{du}(u^5) = 5u^4.
$$

Evaluating $g'(u)$ at $u = u(x) = 3x^2 - 2x + 1$ gives:

$$
g'(u(x)) = 5(3x^2 - 2x + 1)^4.
$$

---

## Step 3: Combine the Derivatives Using the Chain Rule

Apply the Chain Rule $f'(x) = g'(u(x)) \cdot u'(x)$:

$$
f'(x) = 5(3x^2 - 2x + 1)^4 \cdot (6x - 2)
$$

Factor out $2$ from $(6x - 2) = 2(3x - 1)$ and combine the numerical coefficients ($5 \cdot 2 = 10$):

$$
\boxed{f'(x) = 10(3x - 1)(3x^2 - 2x + 1)^4}
$$

---

## Step 4: Explain the Origin of the Additional Factor $(6x - 2)$

1. **Why the Power Rule alone is incomplete:** If the base were simply $x$, differentiating $x^5$ would give $5x^4$ because $x$ changes at unit rate $\frac{dx}{dx} = 1$. In $(3x^2 - 2x + 1)^5$, however, the quantity being raised to the fifth power is $u(x) = 3x^2 - 2x + 1$, which does **not** change at the same rate as $x$.
2. **How the inner rate of change scales the outer rate of change:**
   - The outer factor $g'(u(x)) = 5(3x^2 - 2x + 1)^4$ measures how fast $y = u^5$ changes **per unit change in $u$** ($\frac{dy}{du}$).
   - The additional factor $u'(x) = 6x - 2$ measures how fast $u = 3x^2 - 2x + 1$ changes **per unit change in $x$** ($\frac{du}{dx}$).
   - Multiplying these two rates together ($\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$) converts the rate of change with respect to the intermediate variable $u$ into the true rate of change with respect to the input variable $x$. (For example, at $x = \frac{1}{3}$, the inner function has zero instantaneous rate of change $u'(\frac{1}{3}) = 0$, which forces $f'(\frac{1}{3}) = 0$ even though $5(u(\frac{1}{3}))^4 \neq 0$.)

---

## Step 5: Numerical Sanity Check at $x_0 = 1$

At $x_0 = 1$:
- **Exact derivative:** Since $u(1) = 3(1)^2 - 2(1) + 1 = 2$ and $u'(1) = 6(1) - 2 = 4$,

$$
f'(1) = 10(3(1) - 1)(2)^4 = 10(2)(16) = 320.
$$

- **Forward difference quotient with $h = 0.001$ ($f(1) = 2^5 = 32$):**

$$
u(1.001) = 3(1.001)^2 - 2(1.001) + 1 = 2.004003
$$

$$
f(1.001) = (2.004003)^5 \approx 32.321524489
$$

$$
\frac{f(1.001) - f(1)}{0.001}
\approx \frac{32.321524489 - 32}{0.001}
\approx 321.524489 \approx 320.
$$

---

## Summary Table

| Layer / Component | Expression | Derivative | Role in Chain Rule |
|---|---|---|---|
| Inner function $u(x)$ | $3x^2 - 2x + 1$ | $u'(x) = 6x - 2 = 2(3x - 1)$ | Rate of change $\frac{du}{dx}$ (the additional factor) |
| Outer function $g(u)$ | $u^5$ | $g'(u) = 5u^4$ | Rate of change $\frac{dy}{du}$ of the outer power |
| Outer derivative at $u(x)$ | $g'(u(x))$ | $5(3x^2 - 2x + 1)^4$ | Outer layer differentiated with inner layer kept intact |
| Combined derivative $f'(x)$ | $g'(u(x)) \cdot u'(x)$ | $10(3x - 1)(3x^2 - 2x + 1)^4$ | Product of rates $\frac{dy}{du} \cdot \frac{du}{dx}$ |

---

## Final Answer

$$
\boxed{f'(x) = 5(3x^2 - 2x + 1)^4 (6x - 2) = 10(3x - 1)(3x^2 - 2x + 1)^4}
$$

- **Inner function and derivative:** $u(x) = 3x^2 - 2x + 1$, with $u'(x) = 6x - 2$.
- **Outer function and derivative:** $g(u) = u^5$, with $g'(u) = 5u^4$, giving $g'(u(x)) = 5(3x^2 - 2x + 1)^4$.
- **Combined derivative:** $f'(x) = 10(3x - 1)(3x^2 - 2x + 1)^4$.
- **Origin of the additional factor:** The factor $5(3x^2 - 2x + 1)^4$ gives the rate of change $\frac{dy}{du}$ with respect to the intermediate expression $u$, while the additional factor $u'(x) = 6x - 2 = \frac{du}{dx}$ accounts for how fast $u(x)$ itself changes as $x$ varies.