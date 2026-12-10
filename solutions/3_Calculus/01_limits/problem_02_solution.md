# Exercise 2. Different Growth Rates

## Given

Consider the two rational sequences defined for $n \ge 1$ by

$$
a_n = \frac{3n + 1}{n^2 + 4}, \qquad b_n = \frac{2n^3 - n}{5n^2 + 1}.
$$

## Problem statement

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

---

## Step 1: Mechanism — Comparing Polynomial Growth Rates

When evaluating $\lim_{n\to\infty} \frac{P(n)}{Q(n)}$ for two polynomials

$$
P(n) = a_k n^k + a_{k-1} n^{k-1} + \cdots + a_0, \qquad Q(n) = b_m n^m + b_{m-1} n^{m-1} + \cdots + b_0,
$$

with $a_k \neq 0$ and $b_m \neq 0$, both the numerator and denominator grow without bound as $n \to \infty$ (for $k, m \ge 1$), producing an $\frac{\infty}{\infty}$ indeterminate form.

To reveal which polynomial grows faster, divide both the numerator and the denominator by the highest power of $n$ in the denominator, namely $n^m$:

$$
\frac{P(n)}{Q(n)} = \frac{a_k n^{k - m} + a_{k-1} n^{k - 1 - m} + \cdots + a_0 n^{-m}}{b_m + b_{m-1} n^{-1} + \cdots + b_0 n^{-m}}.
$$

As $n \to \infty$, the denominator approaches the nonzero constant $b_m$, while the behavior of the numerator depends entirely on the exponent difference $k - m$:

- **If $k < m$:** Every power $n^{k - m}, \dots, n^{-m}$ has a negative exponent, so the numerator approaches $0$ and the overall limit is $0$.
- **If $k > m$:** The leading term $a_k n^{k - m}$ has a positive exponent $k - m \ge 1$, so it grows without bound in magnitude and the sequence diverges to $+\infty$ (if $\frac{a_k}{b_m} > 0$) or $-\infty$ (if $\frac{a_k}{b_m} < 0$).

---

## Step 2: Compute the First Limit $\lim_{n\to\infty}\frac{3n+1}{n^2+4}$

Start with the first sequence $a_n = \frac{3n + 1}{n^2 + 4}$ (defined for all $n \ge 1$, since $n^2 + 4 \ge 5 > 0$).

**1. Compare the degrees:**
The numerator $3n + 1$ has degree $k = 1$, whereas the denominator $n^2 + 4$ has degree $m = 2$. Here $k < m$, so the highest power of $n$ in the denominator is $n^2$.

**2. Divide both the numerator and the denominator by $n^2$:**

$$
\frac{3n + 1}{n^2 + 4}
= \frac{\dfrac{3n + 1}{n^2}}{\dfrac{n^2 + 4}{n^2}}
= \frac{\dfrac{3}{n} + \dfrac{1}{n^2}}{1 + \dfrac{4}{n^2}}.
$$

**3. Evaluate the limits as $n \to \infty$:**
Using $\lim_{n\to\infty} \frac{1}{n} = 0$ and $\lim_{n\to\infty} \frac{1}{n^2} = 0$:

$$
\lim_{n\to\infty}\left(\frac{3}{n} + \frac{1}{n^2}\right) = 0 + 0 = 0, \qquad
\lim_{n\to\infty}\left(1 + \frac{4}{n^2}\right) = 1 + 0 = 1 \neq 0.
$$

**4. Apply the quotient rule for limits:**

$$
\lim_{n\to\infty}\frac{3n + 1}{n^2 + 4} = \frac{0}{1} = 0.
$$

Therefore:

$$
\boxed{\lim_{n\to\infty}\frac{3n + 1}{n^2 + 4} = 0}
$$

---

## Step 3: Compute the Second Limit $\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}$

Now consider the second sequence $b_n = \frac{2n^3 - n}{5n^2 + 1}$ (defined for all $n \ge 1$, since $5n^2 + 1 \ge 6 > 0$).

**1. Compare the degrees:**
The numerator $2n^3 - n$ has degree $k = 3$, whereas the denominator $5n^2 + 1$ has degree $m = 2$. Here $k > m$, so the highest power of $n$ in the denominator is $n^2$.

**2. Divide both the numerator and the denominator by $n^2$:**

$$
\frac{2n^3 - n}{5n^2 + 1}
= \frac{\dfrac{2n^3 - n}{n^2}}{\dfrac{5n^2 + 1}{n^2}}
= \frac{2n - \dfrac{1}{n}}{5 + \dfrac{1}{n^2}}.
$$

**3. Analyze the numerator and denominator as $n \to \infty$:**
- In the denominator, $\lim_{n\to\infty}\left(5 + \frac{1}{n^2}\right) = 5 + 0 = 5 > 0$.
- In the numerator, $2n \to +\infty$ while $-\frac{1}{n} \to 0$, so $2n - \frac{1}{n} \to +\infty$.

Dividing an expression that grows without bound toward $+\infty$ by an expression approaching the positive constant $5$ gives $+\infty$:

$$
\lim_{n\to\infty}\frac{2n^3 - n}{5n^2 + 1} = \lim_{n\to\infty}\frac{2n - \dfrac{1}{n}}{5 + \dfrac{1}{n^2}} = +\infty.
$$

*(Note: In the sense of finite real limits, the sequence diverges, specifically diverging to $+\infty$.)*

Therefore:

$$
\boxed{\lim_{n\to\infty}\frac{2n^3 - n}{5n^2 + 1} = +\infty}
$$

---

## Step 4: Numerical Sanity Check for Large $n$

Evaluating both sequences at $n = 10$, $n = 100$, and $n = 1\,000$ illustrates their opposite behaviors:

- **For $n = 10$:**
  - $a_{10} = \frac{3(10) + 1}{10^2 + 4} = \frac{31}{104} \approx 0.2981$.
  - $b_{10} = \frac{2(10^3) - 10}{5(10^2) + 1} = \frac{1\,990}{501} \approx 3.9721$.
- **For $n = 100$:**
  - $a_{100} = \frac{3(100) + 1}{100^2 + 4} = \frac{301}{10\,004} \approx 0.0301$.
  - $b_{100} = \frac{2(100^3) - 100}{5(100^2) + 1} = \frac{1\,999\,900}{50\,001} \approx 39.9972$.
- **For $n = 1\,000$:**
  - $a_{1000} = \frac{3(1\,000) + 1}{1\,000^2 + 4} = \frac{3\,001}{1\,000\,004} \approx 0.0030$.
  - $b_{1000} = \frac{2(1\,000^3) - 1\,000}{5(1\,000^2) + 1} = \frac{1\,999\,999\,000}{5\,000\,001} \approx 399.9997$.

Notice that $a_n \approx \frac{3}{n}$ shrinks toward $0$, whereas $b_n \approx \frac{2}{5}n$ grows linearly without bound.

---

## Step 5: Comparison and General Observation on Polynomial Degrees

### Comparison of the Two Cases

1. **First sequence ($\frac{3n + 1}{n^2 + 4}$):** The denominator has strictly higher degree than the numerator ($2 > 1$). Quadratic growth ($n^2$) completely overwhelms linear growth ($3n$), pulling the ratio down to $0$.
2. **Second sequence ($\frac{2n^3 - n}{5n^2 + 1}$):** The numerator has strictly higher degree than the denominator ($3 > 2$). Cubic growth ($2n^3$) completely overwhelms quadratic growth ($5n^2$), leaving an uncanceled factor of $\frac{2}{5}n$ that grows without bound toward $+\infty$.

### General Observation

For any rational sequence $\frac{P(n)}{Q(n)}$ where $P(n)$ has degree $k$ with leading coefficient $a_k \neq 0$ and $Q(n)$ has degree $m$ with leading coefficient $b_m \neq 0$, the asymptotic behavior as $n \to \infty$ is governed entirely by comparing $k$ and $m$:

1. **$\deg P < \deg Q$ ($k < m$):** The denominator grows faster than the numerator, so $\lim_{n\to\infty} \frac{P(n)}{Q(n)} = 0$.
2. **$\deg P = \deg Q$ ($k = m$):** The numerator and denominator grow at the same rate, so $\lim_{n\to\infty} \frac{P(n)}{Q(n)} = \frac{a_k}{b_m}$ (as seen in Exercise 1).
3. **$\deg P > \deg Q$ ($k > m$):** The numerator grows faster than the denominator, so the sequence diverges to $+\infty$ if $\frac{a_k}{b_m} > 0$, or to $-\infty$ if $\frac{a_k}{b_m} < 0$.

---

## Summary Table

| Sequence | Numerator Degree $k$ | Denominator Degree $m$ | Degree Comparison | Division by $n^2$ | Limit as $n \to \infty$ | Qualitative Behavior |
|---|---|---|---|---|---|---|
| $a_n = \frac{3n + 1}{n^2 + 4}$ | $1$ | $2$ | $k < m$ | $\frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}$ | $0$ | Denominator dominates; converges to $0$ |
| $b_n = \frac{2n^3 - n}{5n^2 + 1}$ | $3$ | $2$ | $k > m$ | $\frac{2n - \frac{1}{n}}{5 + \frac{1}{n^2}}$ | $+\infty$ | Numerator dominates; diverges to $+\infty$ |

---

## Final Answer

$$
\boxed{\lim_{n\to\infty}\frac{3n + 1}{n^2 + 4} = 0, \qquad \lim_{n\to\infty}\frac{2n^3 - n}{5n^2 + 1} = +\infty}
$$

- **First limit:** $0$, because the denominator has degree $2$ while the numerator has degree $1$.
- **Second limit:** $+\infty$ (the sequence diverges to $+\infty$), because the numerator has degree $3$ while the denominator has degree $2$, and the ratio of their leading coefficients $\frac{2}{5}$ is positive.
- **General rule:** For $\frac{P(n)}{Q(n)}$ with $\deg P = k$ and $\deg Q = m$, the limit is $0$ when $k < m$, equals the ratio of leading coefficients $\frac{a_k}{b_m}$ when $k = m$, and diverges to $+\infty$ or $-\infty$ (according to the sign of $\frac{a_k}{b_m}$) when $k > m$.