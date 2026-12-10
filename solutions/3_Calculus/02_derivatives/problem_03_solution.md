# Problem 3. The Product Rule — Why Is It Needed?

## Given

Consider the function defined on $\mathbb{R}$ by

$$
f(x) = (x^2 + 1)e^x.
$$

## Problem statement

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

---

## Step 1: Mechanism — The Product Rule and Why $(u \cdot v)' \neq u' \cdot v'$

When differentiating a product of two differentiable functions $f(x) = u(x)v(x)$, both factors vary simultaneously as $x$ changes by a small increment $h$. Expanding the total change in the product gives:

$$
u(x+h)v(x+h) - u(x)v(x)
= [u(x+h) - u(x)]v(x+h) + u(x)[v(x+h) - v(x)].
$$

Dividing by $h$ and taking the limit as $h \to 0$ yields the **Product Rule**:

$$
\frac{d}{dx}[u(x)v(x)] = u'(x)v(x) + u(x)v'(x).
$$

- **First term $u'(x)v(x)$:** Measures the rate of change coming from the variation of the first factor $u(x)$ while holding $v(x)$ fixed.
- **Second term $u(x)v'(x)$:** Measures the rate of change coming from the variation of the second factor $v(x)$ while holding $u(x)$ fixed.

Differentiating each factor separately and multiplying ($u'(x)v'(x)$) fails because it ignores how each factor scales the rate of change of the other.

---

## Step 2: Compute the Derivative $f'(x)$

Identify the two factors in $f(x) = (x^2 + 1)e^x$:

- **First factor:** $u(x) = x^2 + 1$, with derivative $u'(x) = 2x$.
- **Second factor:** $v(x) = e^x$, with derivative $v'(x) = e^x$.

Apply the Product Rule $f'(x) = u'(x)v(x) + u(x)v'(x)$:

$$
f'(x) = \frac{d}{dx}(x^2 + 1) \cdot e^x + (x^2 + 1) \cdot \frac{d}{dx}(e^x)
$$

$$
f'(x) = (2x)e^x + (x^2 + 1)e^x
$$

Factor out the common exponential term $e^x$ to write the derivative in clean factored form:

$$
\boxed{f'(x) = (x^2 + 2x + 1)e^x = (x + 1)^2 e^x}
$$

---

## Step 3: Compare with the Incorrect Formula and Identify the Missing Term

The incorrect candidate formula is:

$$
f_{\text{wrong}}'(x) = (2x)e^x.
$$

### Comparison

$$
f'(x) - f_{\text{wrong}}'(x)
= \left[(2x)e^x + (x^2 + 1)e^x\right] - (2x)e^x
= (x^2 + 1)e^x.
$$

- **Which term is missing:** The missing term is **$(x^2 + 1)e^x$** (which corresponds to $u(x)v'(x)$).
- **Why the mistake happens:** The incorrect formula computed $u'(x) = 2x$ and $v'(x) = e^x$ and simply multiplied them together ($u'(x)v'(x) = 2x \cdot e^x$). Because $\frac{d}{dx}(e^x) = e^x$ looks identical to the original factor $v(x) = e^x$, the single term $(2x)e^x$ represents $u'(x)v(x)$ (or $u'(x)v'(x)$), completely omitting the second product-rule contribution $u(x)v'(x) = (x^2 + 1)e^x$ that arises because $e^x$ itself grows as $x$ increases.

---

## Step 4: Numerical Sanity Check at $x_0 = 0$ and $x_0 = 1$

Evaluating the true derivative $f'(x) = (x + 1)^2 e^x$, the incorrect expression $(2x)e^x$, and the difference quotient $\frac{f(x_0 + h) - f(x_0)}{h}$ with $h = 0.001$ confirms the missing term:

- **At $x_0 = 0$ ($f(0) = 1 \cdot e^0 = 1$):**
  - **True derivative:** $f'(0) = (0 + 1)^2 e^0 = 1$.
  - **Incorrect formula:** $(2 \cdot 0)e^0 = 0$ (off by the missing term $(0^2 + 1)e^0 = 1$).
  - **Difference quotient ($h = 0.001$):**

$$
\frac{f(0.001) - f(0)}{0.001}
= \frac{(1.000001)e^{0.001} - 1}{0.001}
\approx \frac{1.001001501 - 1}{0.001}
\approx 1.0015 \approx 1.
$$

- **At $x_0 = 1$ ($f(1) = 2e$):**
  - **True derivative:** $f'(1) = (1 + 1)^2 e^1 = 4e \approx 10.8731$.
  - **Incorrect formula:** $(2 \cdot 1)e^1 = 2e \approx 5.4366$ (off by the missing term $(1^2 + 1)e^1 = 2e$).

---

## Summary Table

| Quantity / Expression | Formula | Value at $x = 0$ | Value at $x = 1$ | Role in Differentiation |
|---|---|---|---|---|
| Original function $f(x)$ | $(x^2 + 1)e^x$ | $1$ | $2e$ | Product $u(x)v(x)$ |
| First product-rule term $u'(x)v(x)$ | $2x e^x$ | $0$ | $2e$ | Captured by the incorrect formula |
| Second product-rule term $u(x)v'(x)$ | $(x^2 + 1)e^x$ | $1$ | $2e$ | **Missing term** in the incorrect formula |
| Correct derivative $f'(x)$ | $(x^2 + 2x + 1)e^x = (x + 1)^2 e^x$ | $1$ | $4e$ | Complete rate of change of the product |

---

## Final Answer

$$
\boxed{f'(x) = (2x)e^x + (x^2 + 1)e^x = (x + 1)^2 e^x}
$$

- **Correct derivative:** $f'(x) = (x + 1)^2 e^x$.
- **Comparison and missing term:** The incorrect expression $(2x)e^x$ comes from multiplying the separate derivatives $u'(x) = 2x$ and $v'(x) = e^x$. It accounts only for the $u'(x)v(x) = 2x e^x$ part of the Product Rule and is missing the second term **$(x^2 + 1)e^x$** ($u(x)v'(x)$), which captures the rate of change due to the $e^x$ factor.