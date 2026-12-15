# Problem 11. Derivative from the Definition

## Given

Consider the quadratic function defined on $\mathbb{R}$ by

$$
f(x) = x^2,
$$

and the limit definition of the derivative:

$$
f'(x) = \lim_{h\to 0}\frac{f(x+h) - f(x)}{h}.
$$

## Problem statement

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

---

## Step 1: Mechanism — The Difference Quotient and Passing to the Limit

By definition, the derivative $f'(x)$ is the instantaneous rate of change of $f$ at $x$, obtained as the limit of the **average rate of change (difference quotient)** over a small interval $[x, x + h]$ as the step size $h \to 0$ (with $h \neq 0$):

1. **Form the difference quotient for $h \neq 0$:** Compute $\frac{f(x+h) - f(x)}{h}$, which initially produces the indeterminate form $\frac{0}{0}$ if $h = 0$ is substituted directly.
2. **Simplify algebraically before taking the limit:** Expand the numerator and factor out $h$ so that the factor $h$ in the denominator cancels on $h \neq 0$.
3. **Evaluate the limit as $h \to 0$:** Once the division by $h$ is removed, apply limit laws to pass from the secant slope to the tangent slope $f'(x)$.

---

## Step 2: Compute the Derivative of $f(x) = x^2$ Using Only the Limit Definition

Start with the definition of the derivative for an arbitrary fixed $x \in \mathbb{R}$:

$$
f'(x) = \lim_{h\to 0}\frac{f(x+h) - f(x)}{h}
$$

**1. Substitute $f(x+h) = (x+h)^2$ and $f(x) = x^2$ into the difference quotient:**

$$
f'(x) = \lim_{h\to 0}\frac{(x+h)^2 - x^2}{h}
$$

**2. Expand $(x+h)^2 = x^2 + 2xh + h^2$ in the numerator:**

$$
f'(x) = \lim_{h\to 0}\frac{x^2 + 2xh + h^2 - x^2}{h}
$$

**3. Cancel the opposite terms $x^2$ and $-x^2$:**

$$
f'(x) = \lim_{h\to 0}\frac{2xh + h^2}{h}
$$

**4. Factor $h$ out of the numerator and cancel $h$ (valid because $h \to 0$ considers $h \neq 0$):**

$$
f'(x) = \lim_{h\to 0}\frac{h(2x + h)}{h} = \lim_{h\to 0}(2x + h)
$$

**5. Evaluate the limit as $h \to 0$ (where the limit operation is actually performed):**
Holding $x$ fixed, $2x$ is independent of $h$ and $\lim_{h\to 0} h = 0$, so by the Sum Rule for limits:

$$
f'(x) = \lim_{h\to 0}(2x) + \lim_{h\to 0}(h) = 2x + 0 = 2x.
$$

Therefore:

$$
\boxed{f'(x) = 2x}
$$

---

## Step 3: Compare with the Power Rule and Indicate Where the Limit Is Used

### 1. Comparison with the Power Rule

- **Power Rule formula:** For $f(x) = x^n$ with $n = 2$, the Power Rule $\frac{d}{dx}(x^n) = n x^{n-1}$ gives

$$
\frac{d}{dx}(x^2) = 2x^{2-1} = 2x^1 = 2x.
$$

- **Exact agreement and origin of the rule:** The limit definition yields $f'(x) = 2x$, matching the Power Rule identically. Moreover, this derivation reveals *why* the Power Rule works: expanding $(x+h)^n = x^n + n x^{n-1} h + \binom{n}{2}x^{n-2}h^2 + \cdots + h^n$ cancels $x^n$, leaves $n x^{n-1}h$ as the only linear term in $h$, and makes every higher-order term ($h^2, h^3, \dots$) vanish when divided by $h$ as $h \to 0$.

### 2. Where the Limit Is Used in the Calculation

The limit plays two distinct, essential roles in Step 2:

1. **Before taking the limit (justification for canceling $h$):** In the step

$$
\lim_{h\to 0}\frac{h(2x + h)}{h} = \lim_{h\to 0}(2x + h),
$$

   the definition of $\lim_{h\to 0}$ restricts $h$ to values **strictly different from zero** ($h \neq 0$). Because $h \neq 0$ throughout the limiting process, dividing numerator and denominator by $h$ is legally valid (avoiding $\frac{0}{0}$).
2. **At the final evaluation step (eliminating the residual $h$ term):** In the final step

$$
\lim_{h\to 0}(2x + h) = 2x + 0 = 2x,
$$

   the limit is directly evaluated by letting $h \to 0$, which sends the remaining $+h$ term (the difference between the secant slope $2x + h$ and the tangent slope $2x$) to $0$.

---

## Step 4: Numerical Sanity Check at $x_0 = 3$

At $x_0 = 3$, the formula gives $f'(3) = 2(3) = 6$, while the simplified difference quotient is $\frac{f(3+h) - f(3)}{h} = 2(3) + h = 6 + h$:

- **For $h = 1$:** $\frac{(3+1)^2 - 3^2}{1} = \frac{16 - 9}{1} = 7 = 6 + 1$.
- **For $h = 0.1$:** $\frac{(3.1)^2 - 3^2}{0.1} = \frac{9.61 - 9}{0.1} = 6.1 = 6 + 0.1$.
- **For $h = 0.001$:** $\frac{(3.001)^2 - 3^2}{0.001} = \frac{9.006001 - 9}{0.001} = 6.001 = 6 + 0.001$.

As $h \to 0$, the secant slopes $6 + h$ converge directly to $f'(3) = 6$.

---

## Summary Table

| Step | Expression | Operation / Justification | Result |
|---|---|---|---|
| 1. Difference quotient | $\frac{(x+h)^2 - x^2}{h}$ | Substitute $f(x) = x^2$ into $\frac{f(x+h)-f(x)}{h}$ | Indeterminate form $\frac{0}{0}$ as $h \to 0$ |
| 2. Algebraic expansion | $\frac{x^2 + 2xh + h^2 - x^2}{h} = \frac{h(2x+h)}{h}$ | Expand $(x+h)^2$, cancel $x^2$, and factor out $h$ | $\frac{h(2x + h)}{h}$ |
| 3. Cancel $h$ ($h \neq 0$) | $\lim_{h\to 0}(2x + h)$ | Limit definition guarantees $h \neq 0$, allowing division by $h$ | Secant slope $2x + h$ |
| 4. Evaluate limit $h \to 0$ | $2x + \lim_{h\to 0} h = 2x + 0$ | Limit is applied to send the residual $+h$ term to $0$ | $f'(x) = 2x$ (matches Power Rule) |

---

## Final Answer

$$
\boxed{f'(x) = \lim_{h\to 0}\frac{(x+h)^2 - x^2}{h} = \lim_{h\to 0}(2x + h) = 2x}
$$

- **Derivative from the definition:** $f'(x) = 2x$.
- **Comparison with the Power Rule:** Applying $\frac{d}{dx}(x^n) = n x^{n-1}$ with $n = 2$ gives $2x^{2-1} = 2x$, agreeing completely with the limit definition.
- **Where the limit is used:** First, the limit condition $h \to 0$ guarantees $h \neq 0$, which permits canceling $h$ in $\frac{h(2x+h)}{h}$; second, taking $\lim_{h\to 0}(2x + h)$ sends the remaining $+h$ term to $0$ to yield $2x$.