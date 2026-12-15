# Problem 12. Several Rules at Once

## Given

Consider the function defined on $\mathbb{R}$ by

$$
f(x) = (x^2 + 1)^3 e^x.
$$

## Problem statement

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

---

## Step 1: Differentiation Plan (Structure and Order of Decisions)

Before computing any derivatives, analyze the algebraic structure of $f(x) = (x^2 + 1)^3 e^x$ from the outside in:

1. **Top-level operation (rule for the whole expression) — Product Rule:**
   At the outermost level, $f(x)$ is a **product** of two differentiable functions:

$$
u(x) = (x^2 + 1)^3 \qquad \text{and} \qquad v(x) = e^x.
$$

   Therefore, the **Product Rule** applies first to the whole expression:

$$
f'(x) = u'(x)v(x) + u(x)v'(x).
$$

2. **Sub-problem for the first factor $u(x) = (x^2 + 1)^3$ — Chain Rule:**
   When computing $u'(x)$, observe that $u(x)$ is a **composite function** with outer layer $g(w) = w^3$ and inner layer $w(x) = x^2 + 1$. Therefore, the **Chain Rule** applies to differentiate $u(x)$:

$$
u'(x) = 3(x^2 + 1)^2 \cdot \frac{d}{dx}(x^2 + 1).
$$

3. **Sub-problem for the second factor $v(x) = e^x$ — Basic Exponential Rule:**
   The second factor differentiates directly via $\frac{d}{dx}(e^x) = e^x$.
4. **Post-differentiation organization — Factoring out greatest common factors:**
   After combining the pieces, both terms in $f'(x)$ share powers of $(x^2 + 1)$ and the exponential factor $e^x$. Extract the lowest power of $(x^2 + 1)$ present in both terms—namely $(x^2 + 1)^2$—together with $e^x$ to write $f'(x)$ in clean factored form.

---

## Step 2: Execute the Plan Step-by-Step

### 1. Differentiate Each Factor Separately

- **First factor $u(x) = (x^2 + 1)^3$ (via the Chain Rule):**

$$
u'(x) = \frac{d}{dx}\left[(x^2 + 1)^3\right] = 3(x^2 + 1)^2 \cdot (2x) = 6x(x^2 + 1)^2.
$$

- **Second factor $v(x) = e^x$ (via the Exponential Rule):**

$$
v'(x) = \frac{d}{dx}(e^x) = e^x.
$$

### 2. Combine via the Product Rule

Substitute $u(x)$, $u'(x)$, $v(x)$, and $v'(x)$ into $f'(x) = u'(x)v(x) + u(x)v'(x)$:

$$
f'(x) = \left[6x(x^2 + 1)^2\right] e^x + (x^2 + 1)^3 e^x.
$$

---

## Step 3: Organize the Result by Factoring Out Common Factors

Examine the two terms in the unfactored derivative:

$$
f'(x) = 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x.
$$

1. **Identify the common factors:**
   - Both terms contain $(x^2 + 1)^2$ (since $(x^2 + 1)^3 = (x^2 + 1)^2 \cdot (x^2 + 1)$).
   - Both terms contain $e^x$.
   - Thus, the greatest common algebraic/exponential factor is **$(x^2 + 1)^2 e^x$**.

2. **Factor out $(x^2 + 1)^2 e^x$:**

$$
f'(x) = (x^2 + 1)^2 e^x \left[6x + (x^2 + 1)\right]
$$

3. **Arrange the remaining polynomial factor in standard descending order:**

$$
\boxed{f'(x) = (x^2 + 6x + 1)(x^2 + 1)^2 e^x}
$$

*(Note: Since $(x^2 + 1)^2 \ge 1 > 0$ and $e^x > 0$ for all $x \in \mathbb{R}$, this factored form immediately reveals that the sign of $f'(x)$ is determined solely by the quadratic factor $x^2 + 6x + 1$, whose roots are $x = -3 \pm 2\sqrt{2}$.)*

---

## Step 4: Numerical Sanity Check at $x_0 = 1$

At $x_0 = 1$:

- **Exact derivative:**

$$
f'(1) = (1^2 + 6(1) + 1)(1^2 + 1)^2 e^1
= 8 \cdot 4 \cdot e
= 32e
\approx 86.9850185.
$$

- **Forward difference quotient with $h = 0.001$ ($f(1) = 8e \approx 21.7462546277$):**

$$
f(1.001) = (2.002001)^3 e^{1.001}
$$

$$
\approx 8.0240360320 \cdot 2.7210014699
\approx 21.8334138375
$$

$$
\frac{f(1.001) - f(1)}{0.001}
\approx \frac{21.8334138375 - 21.7462546277}{0.001}
\approx 87.1592098 \approx 86.9850.
$$

---

## Summary Table

| Stage | Expression / Component | Rule Applied | Result |
|---|---|---|---|
| Whole expression | $f(x) = u(x)v(x) = (x^2 + 1)^3 e^x$ | Product Rule: $u'v + uv'$ | Requires $u'(x)$ and $v'(x)$ |
| Factor 1 | $u(x) = (x^2 + 1)^3$ | Chain Rule: $3(x^2 + 1)^2 \cdot (2x)$ | $u'(x) = 6x(x^2 + 1)^2$ |
| Factor 2 | $v(x) = e^x$ | Basic exponential rule | $v'(x) = e^x$ |
| Unfactored derivative | $u'(x)v(x) + u(x)v'(x)$ | Combine terms | $6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x$ |
| Factored derivative | Extract common factor $(x^2 + 1)^2 e^x$ | $(x^2 + 1)^2 e^x [6x + (x^2 + 1)]$ | $f'(x) = (x^2 + 6x + 1)(x^2 + 1)^2 e^x$ |

---

## Final Answer

- **Differentiation plan:**
  1. Apply the **Product Rule** to the entire function $f(x) = u(x)v(x)$ with $u(x) = (x^2 + 1)^3$ and $v(x) = e^x$.
  2. Apply the **Chain Rule** to differentiate the first factor $u(x) = (x^2 + 1)^3$, obtaining $u'(x) = 6x(x^2 + 1)^2$, while differentiating $v(x) = e^x$ directly to get $v'(x) = e^x$.
  3. Combine the terms and factor out the common factor $(x^2 + 1)^2 e^x$.

- **Factored derivative:**

$$
\boxed{f'(x) = (x^2 + 6x + 1)(x^2 + 1)^2 e^x}
$$