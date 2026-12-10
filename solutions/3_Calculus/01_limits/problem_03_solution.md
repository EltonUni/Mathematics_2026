# Exercise 3. A Square Root and Removing an Indeterminate Form

## Given

Consider the sequence defined for $n \ge 1$ by

$$
a_n = \sqrt{n^2 + 5n} - n.
$$

## Problem statement

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

---

## Step 1: Mechanism — Conjugation for $\infty - \infty$ Indeterminate Forms

When evaluating $\lim_{n\to\infty} (\sqrt{A_n} - B_n)$ where both $\sqrt{A_n} \to +\infty$ and $B_n \to +\infty$, the expression takes the indeterminate form $\infty - \infty$. Because two unbounded quantities are subtracted, we cannot directly apply the difference rule for limits.

To resolve this indeterminate form, multiply and divide by the **conjugate expression** $\sqrt{A_n} + B_n$ (which is strictly positive whenever $A_n \ge 0$ and $B_n > 0$):

1. **Apply the difference of squares identity:**

$$
\sqrt{A_n} - B_n
= \frac{(\sqrt{A_n} - B_n)(\sqrt{A_n} + B_n)}{\sqrt{A_n} + B_n}
= \frac{A_n - B_n^2}{\sqrt{A_n} + B_n}.
$$

2. **Cancel the leading terms in the numerator:** Squaring removes the square root in the numerator, allowing the highest-degree terms inside $A_n$ and $B_n^2$ to cancel algebraically.
3. **Convert $\infty - \infty$ into $\frac{\infty}{\infty}$:** The denominator $\sqrt{A_n} + B_n$ is now a *sum* of positive unbounded terms rather than a difference, so we can divide numerator and denominator by the dominant power of $n$ (just as in Exercises 1 and 2).

---

## Step 2: Compute the Limit Using the Conjugate Expression

Start with the given limit:

$$
L = \lim_{n\to\infty}\left(\sqrt{n^2 + 5n} - n\right).
$$

**1. Identify the conjugate expression:**
For $a_n = \sqrt{n^2 + 5n} - n$, the conjugate is $\sqrt{n^2 + 5n} + n$ (strictly positive for all $n \ge 1$).

**2. Multiply and divide by $\sqrt{n^2 + 5n} + n$:**

$$
\sqrt{n^2 + 5n} - n
= \frac{\left(\sqrt{n^2 + 5n} - n\right)\left(\sqrt{n^2 + 5n} + n\right)}{\sqrt{n^2 + 5n} + n}.
$$

**3. Expand the numerator using $(u - v)(u + v) = u^2 - v^2$:**

$$
\frac{\left(\sqrt{n^2 + 5n}\right)^2 - n^2}{\sqrt{n^2 + 5n} + n}
= \frac{(n^2 + 5n) - n^2}{\sqrt{n^2 + 5n} + n}
= \frac{5n}{\sqrt{n^2 + 5n} + n}.
$$

**4. Factor out $n$ from the square root in the denominator (for $n \ge 1$, $\sqrt{n^2} = n$):**

$$
\sqrt{n^2 + 5n} = \sqrt{n^2\left(1 + \frac{5}{n}\right)} = n\sqrt{1 + \frac{5}{n}}.
$$

Substitute this back into the fraction and divide numerator and denominator by $n$:

$$
\frac{5n}{\sqrt{n^2 + 5n} + n}
= \frac{5n}{n\sqrt{1 + \dfrac{5}{n}} + n}
= \frac{5n}{n\left(\sqrt{1 + \dfrac{5}{n}} + 1\right)}
= \frac{5}{\sqrt{1 + \dfrac{5}{n}} + 1}.
$$

**5. Evaluate the limit as $n \to \infty$:**
Since $\lim_{n\to\infty} \frac{5}{n} = 0$ and the square root function is continuous at $1$:

$$
\lim_{n\to\infty} \sqrt{1 + \frac{5}{n}} = \sqrt{1 + 0} = 1.
$$

Applying the quotient rule for limits gives:

$$
L = \lim_{n\to\infty}\frac{5}{\sqrt{1 + \dfrac{5}{n}} + 1}
= \frac{5}{1 + 1}
= \frac{5}{2}.
$$

Therefore:

$$
\boxed{\lim_{n\to\infty}\left(\sqrt{n^2 + 5n} - n\right) = \frac{5}{2}}
$$

---

## Step 3: Numerical Sanity Check for Large $n$

To verify that $a_n = \sqrt{n^2 + 5n} - n$ approaches $\frac{5}{2} = 2.5$, evaluate the sequence for increasing values of $n$:

- **For $n = 10$:**

$$
a_{10} = \sqrt{100 + 50} - 10 = \sqrt{150} - 10 \approx 12.2474 - 10 = 2.2474.
$$

- **For $n = 100$:**

$$
a_{100} = \sqrt{10\,000 + 500} - 100 = \sqrt{10\,500} - 100 \approx 102.4695 - 100 = 2.4695.
$$

- **For $n = 1\,000$:**

$$
a_{1000} = \sqrt{1\,000\,000 + 5\,000} - 1\,000 = \sqrt{1\,005\,000} - 1\,000 \approx 1\,002.4969 - 1\,000 = 2.4969.
$$

As $n$ increases, $a_n$ approaches $2.5 = \frac{5}{2}$ steadily from below.

---

## Step 4: Explain Why Conjugation Removes the Difficulty

1. **Why the original form is problematic:** In $\sqrt{n^2 + 5n} - n$, both $\sqrt{n^2 + 5n}$ and $n$ grow linearly like $n$ as $n \to \infty$. Because we are subtracting two expressions that both tend to $+\infty$, their leading behaviors ($n - n$) cancel out, hiding the smaller subleading difference $\frac{5}{2}$ inside an $\infty - \infty$ indeterminate form.
2. **How the conjugate resolves it:**
   - **Eliminating the radical and canceling $n^2$ in the numerator:** Multiplying by $\sqrt{n^2 + 5n} + n$ turns the numerator into $(n^2 + 5n) - n^2 = 5n$, explicitly isolating the exact linear remainder $5n$ after the quadratic terms cancel.
   - **Replacing subtraction with addition in the denominator:** The new denominator $\sqrt{n^2 + 5n} + n$ adds two positive terms of order $n$ instead of subtracting them, producing an expression of order $2n$ with no cancellation. Dividing numerator and denominator by $n$ then reduces the expression to $\frac{5}{\sqrt{1 + 5/n} + 1}$, where every limit is finite and nonzero.

---

## Summary Table

| Step / Component | Expression / Method | Calculation | Result |
|---|---|---|---|
| Original limit | $\lim_{n\to\infty}(\sqrt{n^2 + 5n} - n)$ | Both $\sqrt{n^2 + 5n} \to \infty$ and $n \to \infty$ | Indeterminate form $\infty - \infty$ |
| Multiply by conjugate | $\frac{(\sqrt{n^2 + 5n} - n)(\sqrt{n^2 + 5n} + n)}{\sqrt{n^2 + 5n} + n}$ | $\frac{(n^2 + 5n) - n^2}{\sqrt{n^2 + 5n} + n}$ | $\frac{5n}{\sqrt{n^2 + 5n} + n}$ |
| Factor $n$ & simplify ($n \ge 1$) | $\sqrt{n^2 + 5n} = n\sqrt{1 + \frac{5}{n}}$ | $\frac{5n}{n(\sqrt{1 + \frac{5}{n}} + 1)}$ | $\frac{5}{\sqrt{1 + \frac{5}{n}} + 1}$ |
| Evaluate limit as $n \to \infty$ | Use $\lim_{n\to\infty}\frac{5}{n} = 0$ | $\frac{5}{\sqrt{1 + 0} + 1} = \frac{5}{2}$ | $\frac{5}{2}$ |

---

## Final Answer

$$
\boxed{\lim_{n\to\infty}\left(\sqrt{n^2 + 5n} - n\right) = \frac{5}{2}}
$$

- **Computed limit:** $\frac{5}{2}$ (or $2.5$).
- **Why conjugation removes the difficulty:** Multiplying and dividing by $\sqrt{n^2 + 5n} + n$ eliminates the square root in the numerator so that $n^2$ cancels out to leave $5n$, while turning the denominator into a *sum* of two positive terms of order $n$ ($\sqrt{n^2 + 5n} + n \sim 2n$), converting the $\infty - \infty$ indeterminate form into a standard $\frac{\infty}{\infty}$ quotient whose limit is $\frac{5}{2}$.