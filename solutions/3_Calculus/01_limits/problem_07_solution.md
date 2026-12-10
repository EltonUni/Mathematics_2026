# Exercise 7. Limit at a Point and Canceling a Factor

## Given

Consider the rational function

$$
f(x) = \frac{x^2 - 4x + 3}{x - 3}, \qquad x \neq 3.
$$

## Problem statement

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

---

## Step 1: Mechanism — Removing a $0/0$ Indeterminate Form by Factoring

When evaluating $\lim_{x\to c} \frac{P(x)}{Q(x)}$ for two polynomials $P(x)$ and $Q(x)$ where both $P(c) = 0$ and $Q(c) = 0$, direct substitution produces the indeterminate form $\frac{0}{0}$.

By the **Factor Theorem**, because $c$ is a root of both polynomials, $(x - c)$ is a common factor of $P(x)$ and $Q(x)$:

$$
P(x) = (x - c)P_1(x), \qquad Q(x) = (x - c)Q_1(x).
$$

To compute the limit:

1. **Factor the numerator and denominator** to expose the common factor $(x - c)$.
2. **Cancel $(x - c)$ on the punctured neighborhood $x \neq c$:** Since the limit as $x \to c$ only examines values of $x$ strictly different from $c$ ($0 < \lvert x - c \rvert < \delta$), we have $x - c \neq 0$, so

$$
\frac{(x - c)P_1(x)}{(x - c)Q_1(x)} = \frac{P_1(x)}{Q_1(x)} \qquad \text{for all } x \neq c.
$$

3. **Evaluate the simplified limit by direct substitution:** If $Q_1(c) \neq 0$, the reduced rational function is continuous at $x = c$, so $\lim_{x\to c} \frac{P_1(x)}{Q_1(x)} = \frac{P_1(c)}{Q_1(c)}$.

---

## Step 2: Compute the Limit Step-by-Step

Start with the given limit:

$$
L = \lim_{x\to3}\frac{x^2 - 4x + 3}{x - 3}.
$$

**1. Check direct substitution at $x = 3$:**
- Numerator at $x = 3$: $3^2 - 4(3) + 3 = 9 - 12 + 3 = 0$.
- Denominator at $x = 3$: $3 - 3 = 0$.

Direct substitution yields $\frac{0}{0}$, confirming that $(x - 3)$ is a factor of the numerator.

**2. Factor the quadratic numerator $x^2 - 4x + 3$:**
Find two numbers whose product is $3$ and whose sum is $-4$, namely $-3$ and $-1$:

$$
x^2 - 4x + 3 = (x - 3)(x - 1).
$$

**3. Cancel the common factor $(x - 3)$ for all $x \neq 3$:**
Because $x \to 3$ considers values $x \neq 3$, the factor $x - 3$ is nonzero and cancels:

$$
\frac{x^2 - 4x + 3}{x - 3}
= \frac{(x - 3)(x - 1)}{x - 3}
= x - 1 \qquad (\text{for } x \neq 3).
$$

**4. Evaluate the limit of the simplified expression as $x \to 3$:**
Since $g(x) = x - 1$ is a polynomial (and therefore continuous everywhere, including at $x = 3$), we substitute $x = 3$:

$$
L = \lim_{x\to3} (x - 1) = 3 - 1 = 2.
$$

Therefore:

$$
\boxed{\lim_{x\to3}\frac{x^2 - 4x + 3}{x - 3} = 2}
$$

---

## Step 3: Numerical Sanity Check Around $x = 3$

Evaluating $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ at points approaching $3$ from both the left ($x < 3$) and the right ($x > 3$) confirms the limit $2$:

- **Approaching from the left ($x \to 3^-$):**
  - $f(2.9) = \frac{(2.9)^2 - 4(2.9) + 3}{2.9 - 3} = \frac{-0.19}{-0.1} = 1.9$.
  - $f(2.99) = \frac{(2.99)^2 - 4(2.99) + 3}{2.99 - 3} = \frac{-0.0199}{-0.01} = 1.99$.
  - $f(2.999) = 1.999$.
- **Approaching from the right ($x \to 3^+$):**
  - $f(3.1) = \frac{(3.1)^2 - 4(3.1) + 3}{3.1 - 3} = \frac{0.21}{0.1} = 2.1$.
  - $f(3.01) = \frac{(3.01)^2 - 4(3.01) + 3}{3.01 - 3} = \frac{0.0201}{0.01} = 2.01$.
  - $f(3.001) = 2.001$.

From both sides, $f(x)$ approaches $2$ smoothly, even though $f(3)$ itself does not exist.

---

## Step 4: Explain Why $f(3)$ Is Not Needed to Compute the Limit

1. **Definition of a limit on a punctured neighborhood:** By the $\varepsilon$-$\delta$ definition, $\lim_{x\to 3} f(x) = L$ means that for every $\varepsilon > 0$, there exists $\delta > 0$ such that

$$
0 < \lvert x - 3 \rvert < \delta \implies \lvert f(x) - L \rvert < \varepsilon.
$$

   The strict inequality $0 < \lvert x - 3 \rvert$ explicitly **excludes** the point $x = 3$. A limit describes the trend of $f(x)$ for inputs arbitrarily close to $3$, never at $x = 3$ itself.
2. **Agreement of functions away from $x = 3$:** On the punctured domain $\mathbb{R} \setminus \{3\}$, $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ is identically equal to the linear function $g(x) = x - 1$. Geometrically, the graph of $f$ is the line $y = x - 1$ with a single removable hole at $(3, 2)$. Since $f(x) = g(x)$ for every $x \neq 3$, they must have the exact same limit as $x \to 3$, regardless of whether $f(3)$ is undefined or assigned any arbitrary value.

---

## Summary Table

| Step / Component | Expression / Method | Calculation | Result |
|---|---|---|---|
| Original limit | $\lim_{x\to3}\frac{x^2 - 4x + 3}{x - 3}$ | Substitute $x = 3$: $\frac{9 - 12 + 3}{3 - 3}$ | Indeterminate form $\frac{0}{0}$ |
| Factor numerator | Factor quadratic $x^2 - 4x + 3$ | $(x - 3)(x - 1)$ | Common factor $(x - 3)$ exposed |
| Algebraic cancellation | Cancel $(x - 3)$ for $x \neq 3$ | $\frac{(x - 3)(x - 1)}{x - 3} = x - 1$ | Valid on $\mathbb{R} \setminus \{3\}$ |
| Evaluate simplified limit | Substitute $x = 3$ into $x - 1$ | $3 - 1 = 2$ | $2$ |
| Role of $f(3)$ | $f(3)$ is undefined ($\frac{0}{0}$) | Limit uses only $0 < \lvert x - 3 \rvert < \delta$ | $f(3)$ is not required |

---

## Final Answer

$$
\boxed{\lim_{x\to3}\frac{x^2 - 4x + 3}{x - 3} = 2}
$$

- **Computed limit:** $2$.
- **Why the value at $x = 3$ is not needed:** The definition of $\lim_{x\to 3} f(x)$ depends solely on values of $x$ in a punctured neighborhood $0 < \lvert x - 3 \rvert < \delta$ where $x \neq 3$. For all $x \neq 3$, $f(x)$ equals $x - 1$, whose values approach $2$ as $x \to 3$ even though $f(3)$ is undefined (a removable discontinuity at $(3, 2)$).