# Exercise 1. Dominant Terms in a Sequence

## Given

Consider the rational sequence defined for $n \ge 2$ by

$$
a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}.
$$

*(Note: At $n = 1$, the denominator equals $2(1)^2 + 5(1) - 7 = 0$, so the sequence is defined starting from $n \ge 2$; excluding a single initial term does not affect the limit as $n \to \infty$.)*

## Problem statement

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

---

## Step 1: Mechanism — Dominant Terms and Dividing by the Highest Power

For a quotient of two polynomials of the **same degree** $d$,

$$
P(n) = a_d n^d + a_{d-1} n^{d-1} + \cdots + a_0, \qquad Q(n) = b_d n^d + b_{d-1} n^{d-1} + \cdots + b_0,
$$

where $a_d \neq 0$ and $b_d \neq 0$, both the numerator and denominator grow without bound as $n \to \infty$, forming an $\frac{\infty}{\infty}$ indeterminate expression.

To evaluate the limit rigorously, divide both the numerator and the denominator by $n^d$:

1. **Isolate the leading coefficients:** Dividing every term by $n^d$ turns the leading terms $a_d n^d$ and $b_d n^d$ into constants $a_d$ and $b_d$, while every lower-degree term becomes a fraction $\frac{c}{n^j}$ with $j \ge 1$.
2. **Apply null-sequence limits:** As $n \to \infty$, every lower-degree term divided by $n^d$ approaches zero ($\lim_{n\to\infty} \frac{1}{n^j} = 0$ for $j \ge 1$). The denominator therefore approaches the nonzero leading coefficient $b_d$.
3. **Evaluate the quotient of limits:** Consequently,

$$
\lim_{n\to\infty}\frac{P(n)}{Q(n)} = \frac{a_d}{b_d}.
$$

In this exercise, both polynomials have degree $d = 2$, so the limit is the ratio of their leading coefficients.

---

## Step 2: Compute the Limit Step-by-Step

Start with the given limit:

$$
L = \lim_{n\to\infty}\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}.
$$

**1. Identify the common polynomial degree:**
Both the numerator $4n^2 - 3n + 1$ and the denominator $2n^2 + 5n - 7$ have degree $d = 2$, so the highest power of $n$ is $n^2$.

**2. Divide both the numerator and the denominator by $n^2$ (valid for all $n \ge 2$):**

$$
\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}
= \frac{\dfrac{4n^2 - 3n + 1}{n^2}}{\dfrac{2n^2 + 5n - 7}{n^2}}
= \frac{4 - \dfrac{3}{n} + \dfrac{1}{n^2}}{2 + \dfrac{5}{n} - \dfrac{7}{n^2}}.
$$

**3. Evaluate the limit of each individual term as $n \to \infty$:**
Since $\lim_{n\to\infty} \frac{1}{n} = 0$ and $\lim_{n\to\infty} \frac{1}{n^2} = 0$, we have:

$$
\lim_{n\to\infty} \frac{3}{n} = 0, \qquad
\lim_{n\to\infty} \frac{1}{n^2} = 0, \qquad
\lim_{n\to\infty} \frac{5}{n} = 0, \qquad
\lim_{n\to\infty} \frac{7}{n^2} = 0.
$$

**4. Apply the sum, difference, and quotient rules for convergent sequences:**

$$
L = \frac{\lim_{n\to\infty}\left(4 - \dfrac{3}{n} + \dfrac{1}{n^2}\right)}{\lim_{n\to\infty}\left(2 + \dfrac{5}{n} - \dfrac{7}{n^2}\right)}
= \frac{4 - 0 + 0}{2 + 0 - 0}
= \frac{4}{2}
= 2.
$$

Therefore:

$$
\boxed{\lim_{n\to\infty}\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = 2}
$$

---

## Step 3: Numerical Sanity Check for Large $n$

To confirm the analytical result, evaluate $a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$ for increasing values of $n$:

- **For $n = 10$:**

$$
a_{10} = \frac{4(100) - 3(10) + 1}{2(100) + 5(10) - 7} = \frac{371}{243} \approx 1.5267.
$$

- **For $n = 100$:**

$$
a_{100} = \frac{4(10\,000) - 3(100) + 1}{2(10\,000) + 5(100) - 7} = \frac{39\,701}{20\,493} \approx 1.9373.
$$

- **For $n = 1\,000$:**

$$
a_{1000} = \frac{4(1\,000\,000) - 3(1\,000) + 1}{2(1\,000\,000) + 5(1\,000) - 7} = \frac{3\,997\,001}{2\,004\,993} \approx 1.9935.
$$

As $n$ grows larger, $a_n$ approaches $2$ steadily from below.

---

## Step 4: Explain Why the Highest-Degree Terms Determine the Result

Factoring out $n^2$ directly from the numerator and denominator shows the relative weight of each term for $n \ge 2$:

$$
\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}
= \frac{n^2\left(4 - \dfrac{3}{n} + \dfrac{1}{n^2}\right)}{n^2\left(2 + \dfrac{5}{n} - \dfrac{7}{n^2}\right)}.
$$

1. **Growth-rate hierarchy:** As $n \to \infty$, $n^2$ grows strictly faster than $n$, and $n$ grows strictly faster than the constant $1$. Consequently, the relative contributions $\frac{-3n}{n^2} = -\frac{3}{n}$ and $\frac{1}{n^2}$ shrink toward $0$, so for large $n$ the numerator behaves like $4n^2$ and the denominator behaves like $2n^2$.
2. **Exact cancellation of the common scale $n^2$:** Because the numerator and denominator share the same highest power $n^2$, the common factor $n^2$ cancels completely for all $n \ge 2$, leaving only the ratio of their leading coefficients $\frac{4}{2} = 2$ in the limit.

---

## Summary Table

| Step / Component | Expression / Method | Calculation | Result |
|---|---|---|---|
| Original limit | $\lim_{n\to\infty}\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$ ($n \ge 2$) | Form $\frac{\infty}{\infty}$ | Indeterminate form |
| Dominant terms | Equal degree $d = 2$ in numerator & denominator | $4n^2$ and $2n^2$ | Degree $2$ in both |
| Algebraic reduction | Divide numerator and denominator by $n^2$ ($n \ge 2$) | $\frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}$ | Equivalent expression for $n \ge 2$ |
| Vanishing lower-order terms | Apply $\lim_{n\to\infty}\frac{1}{n} = \lim_{n\to\infty}\frac{1}{n^2} = 0$ | $\frac{4 - 0 + 0}{2 + 0 - 0}$ | $\frac{4}{2}$ |
| Final limit value | Simplify ratio of leading coefficients | $\frac{4}{2} = 2$ | $2$ |

---

## Final Answer

$$
\boxed{\lim_{n\to\infty}\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = 2}
$$

- **Computed limit:** $2$.
- **Why the highest-degree terms determine the result:** Both polynomials have equal degree $2$; dividing numerator and denominator by $n^2$ (for $n \ge 2$) isolates the leading coefficients $4$ and $2$ while all lower-degree terms ($-\frac{3}{n}$, $\frac{1}{n^2}$, $\frac{5}{n}$, $-\frac{7}{n^2}$) approach $0$ as $n \to \infty$, reducing the limit to $\frac{4}{2} = 2$.