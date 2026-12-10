# Exercise 11. An n-th Root

## Given

Consider the sequence defined for $n \ge 1$ by

$$
a_n = \sqrt[n]{5^n + 2^n}.
$$

## Problem statement

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

---

## Step 1: Mechanism — Factoring Out the Dominant Exponential Term Inside an $n$-th Root

When evaluating $\lim_{n\to\infty} \sqrt[n]{A^n + B^n}$ with $A > B > 0$, both $A^n$ and $B^n$ grow exponentially as $n \to \infty$, while the root index $n$ also grows without bound, producing an $\infty^0$ indeterminate form.

To resolve this limit, factor out the **faster-growing exponential base** ($A^n$) inside the $n$-th root:

1. **Pull out the dominant exponential term:**

$$
\sqrt[n]{A^n + B^n}
= \sqrt[n]{A^n\left(1 + \left(\frac{B}{A}\right)^n\right)}
= A \sqrt[n]{1 + \left(\frac{B}{A}\right)^n}.
$$

2. **Observe exponential decay of the ratio:** Because $0 < \frac{B}{A} < 1$, the ratio $\left(\frac{B}{A}\right)^n$ decays exponentially to $0$ as $n \to \infty$ (as established in Exercise 4).
3. **Evaluate the $n$-th root of a quantity approaching $1$:** Since $1 < 1 + \left(\frac{B}{A}\right)^n < 2$ for all $n \ge 1$, taking $n$-th roots gives

$$
1 < \sqrt[n]{1 + \left(\frac{B}{A}\right)^n} < \sqrt[n]{2}.
$$

   Since $\lim_{n\to\infty} \sqrt[n]{2} = 1$, the **Squeeze Theorem** implies $\lim_{n\to\infty} \sqrt[n]{1 + \left(\frac{B}{A}\right)^n} = 1$, leaving $\lim_{n\to\infty} \sqrt[n]{A^n + B^n} = A$.

---

## Step 2: Compute the Limit Step-by-Step

Start with the given limit:

$$
L = \lim_{n\to\infty}\sqrt[n]{5^n + 2^n}.
$$

**1. Identify the dominant term inside the radical:**
Comparing the two exponential terms $5^n$ and $2^n$, since $5 > 2 > 0$, the term $5^n$ grows strictly faster than $2^n$ and is therefore the dominant term.

**2. Factor out $5^n$ inside the $n$-th root:**

$$
5^n + 2^n = 5^n\left(1 + \frac{2^n}{5^n}\right) = 5^n\left(1 + \left(\frac{2}{5}\right)^n\right).
$$

**3. Use the radical property $\sqrt[n]{u \cdot v} = \sqrt[n]{u}\,\sqrt[n]{v}$ for $u, v > 0$:**
Since $\sqrt[n]{5^n} = 5$ for every $n \ge 1$, we obtain:

$$
a_n = \sqrt[n]{5^n + 2^n}
= \sqrt[n]{5^n\left(1 + \left(\frac{2}{5}\right)^n\right)}
= 5\sqrt[n]{1 + \left(\frac{2}{5}\right)^n}.
$$

**4. Bound the remaining $n$-th root using the Squeeze Theorem:**
For every integer $n \ge 1$, we have $0 < \left(\frac{2}{5}\right)^n < 1$, so

$$
1 < 1 + \left(\frac{2}{5}\right)^n < 2.
$$

Because the function $t \mapsto \sqrt[n]{t}$ is strictly increasing on $(0, \infty)$, taking the $n$-th root throughout preserves the inequalities:

$$
1 < \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} < \sqrt[n]{2}.
$$

**5. Evaluate the limit as $n \to \infty$:**
Using the standard limit $\lim_{n\to\infty} \sqrt[n]{2} = \lim_{n\to\infty} 2^{1/n} = 2^0 = 1$, the Squeeze Theorem yields:

$$
\lim_{n\to\infty}\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 1.
$$

Multiplying by the constant factor $5$ gives:

$$
L = 5 \cdot \lim_{n\to\infty}\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 5 \cdot 1 = 5.
$$

Therefore:

$$
\boxed{\lim_{n\to\infty}\sqrt[n]{5^n + 2^n} = 5}
$$

---

## Step 3: Numerical Sanity Check for Increasing $n$

Evaluating $a_n = \sqrt[n]{5^n + 2^n}$ for increasing values of $n$ confirms rapid convergence to $5$:

- **For $n = 1$:**

$$
a_1 = \sqrt[1]{5^1 + 2^1} = 5 + 2 = 7.
$$

- **For $n = 2$:**

$$
a_2 = \sqrt{5^2 + 2^2} = \sqrt{25 + 4} = \sqrt{29} \approx 5.38516.
$$

- **For $n = 5$:**

$$
a_5 = \sqrt[5]{5^5 + 2^5} = \sqrt[5]{3\,125 + 32} = \sqrt[5]{3\,157} \approx 5.01018.
$$

- **For $n = 10$:**

$$
a_{10} = \sqrt[10]{5^{10} + 2^{10}} = \sqrt[10]{9\,765\,625 + 1\,024} = \sqrt[10]{9\,766\,649} \approx 5.000052.
$$

Because $\left(\frac{2}{5}\right)^n = (0.4)^n$ shrinks exponentially fast, $a_n$ approaches $5$ from above much faster than polynomial sequences.

---

## Step 4: Explain Which Term Dominates and Why the Transformation Differs from Polynomials

### 1. Which Term Dominates

- **$5^n$ dominates $2^n$:** Even though both $5^n \to +\infty$ and $2^n \to +\infty$, their ratio

$$
\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n = (0.4)^n \to 0 \qquad \text{as } n \to \infty.
$$

  This shows that $2^n$ becomes negligible compared to $5^n$ as $n$ grows (for instance, at $n = 10$, $5^{10} = 9\,765\,625$ while $2^{10} = 1\,024$, which is roughly $0.01\%$ of $5^{10}$). Thus, inside the $n$-th root, $5^n + 2^n$ behaves asymptotically like $5^n$, so $\sqrt[n]{5^n + 2^n} \approx \sqrt[n]{5^n} = 5$.

### 2. Why the Transformation Looks Different from a Quotient of Polynomials

1. **No denominator to divide by (single radical expression vs. fraction):** In a quotient of polynomials $\frac{P(n)}{Q(n)}$ (Exercises 1 and 2), we divide both numerator and denominator by the highest power $n^d$ so that $n^d$ cancels between top and bottom. Here, there is no fraction—instead, the dominant growth $5^n$ is trapped inside an $n$-th root $\sqrt[n]{\;\cdot\;}$. We therefore **factor out** $5^n$ inside the radical and extract it outside as $\sqrt[n]{5^n} = 5$.
2. **Exponential growth vs. polynomial (power-law) growth:** In polynomials, dominance is determined by comparing **exponents** ($n^3$ vs. $n^2$), and factoring out $n^d$ leaves inverse-power remainders $\frac{1}{n^j}$ that decay algebraically. Here, the exponent $n$ is the same in both terms, so dominance is determined by comparing the **bases** ($5 > 2$), and factoring out $5^n$ leaves an exponential remainder $\left(\frac{2}{5}\right)^n$ that decays geometrically.
3. **Need for the Squeeze Theorem on the $n$-th root:** After factoring out $n^d$ in a polynomial quotient, we only apply sum and quotient rules to finitely many terms. After factoring out $5^n$ here, the remaining factor $\sqrt[n]{1 + (2/5)^n}$ has $n$ appearing in **both** the base $(2/5)^n$ and the root index $\sqrt[n]{\;\cdot\;}$, requiring the Squeeze Theorem bound $1 < \sqrt[n]{1 + (2/5)^n} < \sqrt[n]{2} \to 1$.

---

## Summary Table

| Step / Component | Expression / Method | Calculation | Result |
|---|---|---|---|
| Original limit | $\lim_{n\to\infty}\sqrt[n]{5^n + 2^n}$ | Base $\to \infty$, exponent $\frac{1}{n} \to 0$ | Indeterminate form $\infty^0$ |
| Dominant term | Compare bases $5 > 2$ | $\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n \to 0$ | $5^n$ dominates $2^n$ |
| Factor out $5^n$ | $\sqrt[n]{5^n\left(1 + \left(\frac{2}{5}\right)^n\right)}$ | $\sqrt[n]{5^n}\,\sqrt[n]{1 + \left(\frac{2}{5}\right)^n}$ | $5\sqrt[n]{1 + \left(\frac{2}{5}\right)^n}$ |
| Squeeze Theorem bound | $1 < 1 + \left(\frac{2}{5}\right)^n < 2$ ($n \ge 1$) | $1 < \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} < \sqrt[n]{2} \to 1$ | $\lim_{n\to\infty}\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 1$ |
| Final limit value | Multiply by $5$ | $5 \cdot 1 = 5$ | $5$ |

---

## Final Answer

$$
\boxed{\lim_{n\to\infty}\sqrt[n]{5^n + 2^n} = 5}
$$

- **Computed limit:** $5$.
- **Dominant term:** $5^n$ dominates $2^n$, because $5 > 2$ implies $\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n \to 0$ as $n \to \infty$.
- **Why the transformation differs from polynomial quotients:** Instead of dividing top and bottom of a fraction by a highest power $n^d$ to produce algebraic remainders $\frac{1}{n^j}$, we factor out the larger exponential base $5^n$ *inside* the $n$-th root so that $\sqrt[n]{5^n} = 5$ pulls outside, and then use the Squeeze Theorem ($1 < \sqrt[n]{1 + (2/5)^n} < \sqrt[n]{2} \to 1$) to handle the remaining $n$-th root[cite: 1].