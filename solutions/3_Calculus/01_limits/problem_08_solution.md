# Exercise 8. A Square Root in a Function Limit

## Given

Consider the function defined for $x \ge 0,\; x \neq 4$ by

$$
f(x) = \frac{\sqrt{x} - 2}{x - 4}.
$$

## Problem statement

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

---

## Step 1: Mechanism — Rationalizing the Numerator for $0/0$ Radical Limits

When evaluating $\lim_{x\to c} \frac{\sqrt{A(x)} - B(x)}{Q(x)}$ where both $\sqrt{A(c)} - B(c) = 0$ and $Q(c) = 0$, direct substitution produces the indeterminate form $\frac{0}{0}$, and the radical prevents immediate polynomial factoring.

To resolve the indeterminate form, multiply both the numerator and the denominator by the **conjugate of the numerator**, $\sqrt{A(x)} + B(x)$ (which is strictly positive near $x = c$ whenever $B(c) > 0$):

1. **Apply the difference of squares identity $(u - v)(u + v) = u^2 - v^2$:**

$$
\frac{\sqrt{A(x)} - B(x)}{Q(x)}
= \frac{\left(\sqrt{A(x)} - B(x)\right)\left(\sqrt{A(x)} + B(x)\right)}{Q(x)\left(\sqrt{A(x)} + B(x)\right)}
= \frac{A(x) - [B(x)]^2}{Q(x)\left(\sqrt{A(x)} + B(x)\right)}.
$$

2. **Cancel the zero-producing factor $(x - c)$:** Rationalizing turns the numerator into a polynomial expression $A(x) - [B(x)]^2$ that shares the factor $(x - c)$ with the denominator $Q(x)$, allowing cancellation on $x \neq c$.
3. **Evaluate by direct substitution:** Once $(x - c)$ cancels, the denominator no longer vanishes at $x = c$, so the limit can be evaluated directly.

---

## Step 2: Compute the Limit by Rationalizing the Numerator

Start with the given limit:

$$
L = \lim_{x\to4}\frac{\sqrt{x} - 2}{x - 4}.
$$

**1. Check direct substitution at $x = 4$:**
- Numerator at $x = 4$: $\sqrt{4} - 2 = 2 - 2 = 0$.
- Denominator at $x = 4$: $4 - 4 = 0$.

Direct substitution produces $\frac{0}{0}$.

**2. Multiply numerator and denominator by the conjugate $\sqrt{x} + 2$:**
For all $x \ge 0$ with $x \neq 4$, $\sqrt{x} + 2 \ge 2 > 0$, so multiplying top and bottom by $\sqrt{x} + 2$ does not change the value of the fraction:

$$
\frac{\sqrt{x} - 2}{x - 4}
= \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)}.
$$

**3. Expand the numerator using $(u - v)(u + v) = u^2 - v^2$:**

$$
\frac{(\sqrt{x})^2 - 2^2}{(x - 4)(\sqrt{x} + 2)}
= \frac{x - 4}{(x - 4)(\sqrt{x} + 2)}.
$$

**4. Cancel the common factor $(x - 4)$ for $x \neq 4$:**
Since $x \to 4$ considers values $x \neq 4$, we have $x - 4 \neq 0$, so:

$$
\frac{x - 4}{(x - 4)(\sqrt{x} + 2)} = \frac{1}{\sqrt{x} + 2} \qquad (\text{for } x \ge 0,\; x \neq 4).
$$

**5. Evaluate the limit as $x \to 4$:**
Because $\sqrt{x}$ is continuous at $x = 4$ and $\sqrt{4} + 2 = 4 \neq 0$, direct substitution gives:

$$
L = \lim_{x\to4}\frac{1}{\sqrt{x} + 2}
= \frac{1}{\sqrt{4} + 2}
= \frac{1}{2 + 2}
= \frac{1}{4} = 0.25.
$$

Therefore:

$$
\boxed{\lim_{x\to4}\frac{\sqrt{x} - 2}{x - 4} = \frac{1}{4}}
$$

---

## Step 3: Numerical Sanity Check Around $x = 4$

Evaluating $f(x) = \frac{\sqrt{x} - 2}{x - 4}$ at values approaching $4$ from both sides confirms the limit $\frac{1}{4} = 0.25$:

- **Approaching from the left ($x \to 4^-$):**
  - $f(3.9) = \frac{\sqrt{3.9} - 2}{3.9 - 4} \approx \frac{1.9748418 - 2}{-0.1} \approx 0.2516$.
  - $f(3.99) = \frac{\sqrt{3.99} - 2}{3.99 - 4} \approx \frac{1.9974984 - 2}{-0.01} \approx 0.2502$.
- **Approaching from the right ($x \to 4^+$):**
  - $f(4.1) = \frac{\sqrt{4.1} - 2}{4.1 - 4} \approx \frac{2.0248457 - 2}{0.1} \approx 0.2485$.
  - $f(4.01) = \frac{\sqrt{4.01} - 2}{4.01 - 4} \approx \frac{2.0024984 - 2}{0.01} \approx 0.2498$.

From both sides, $f(x)$ converges smoothly to $0.25 = \frac{1}{4}$.

---

## Step 4: Comparison with Exercise 3 (Sequence Limit)

Comparing Exercise 8 with Exercise 3 ($\lim_{n\to\infty} (\sqrt{n^2 + 5n} - n) = \frac{5}{2}$) shows how a single algebraic tool solves two seemingly different problems:

### What Is Identical (The Core Algebraic Idea)

1. **Same conjugation identity:** Both exercises replace a difference involving a square root, $u - v$, with $\frac{u^2 - v^2}{u + v}$ by multiplying and dividing by the conjugate $u + v$.
2. **Eliminating the radical where subtraction causes indeterminacy:** Squaring removes the square root in the numerator so that the terms causing the indeterminate cancellation ($n^2 - n^2$ in Exercise 3; $x - 4$ in Exercise 8) simplify algebraically.
3. **Moving the radical into a non-vanishing sum:** In both cases, the conjugate $u + v$ introduces a *sum* of two positive quantities ($\sqrt{n^2 + 5n} + n$ and $\sqrt{x} + 2$) that cannot cancel to zero.

### What Differs (Type of Indeterminate Form & Follow-Up Step)

1. **Type of indeterminate form:**
   - **Exercise 3 ($n \to \infty$):** Involves $\infty - \infty$ (subtracting two unbounded quantities).
   - **Exercise 8 ($x \to 4$):** Involves $\frac{0}{0}$ (dividing two quantities approaching zero at a finite point).
2. **Post-conjugation cleanup:**
   - **Exercise 3:** After conjugation gives $\frac{5n}{\sqrt{n^2 + 5n} + n}$ (form $\frac{\infty}{\infty}$), we **divide by the dominant power $n$** to evaluate the limit as $n \to \infty$.
   - **Exercise 8:** After conjugation gives $\frac{x - 4}{(x - 4)(\sqrt{x} + 2)}$ (form $\frac{0}{0}$), we **cancel the common zero factor $(x - 4)$** on $x \neq 4$ and substitute $x = 4$.

---

## Summary Table

| Step / Component | Expression / Method | Calculation | Result |
|---|---|---|---|
| Original limit | $\lim_{x\to4}\frac{\sqrt{x} - 2}{x - 4}$ | Substitute $x = 4$: $\frac{\sqrt{4} - 2}{4 - 4}$ | Indeterminate form $\frac{0}{0}$ |
| Rationalize numerator | Multiply top & bottom by $\sqrt{x} + 2$ | $\frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)}$ | $\frac{x - 4}{(x - 4)(\sqrt{x} + 2)}$ |
| Cancel common factor | Divide out $(x - 4)$ for $x \neq 4$ | $\frac{1}{\sqrt{x} + 2}$ | Valid for $x \ge 0,\; x \neq 4$ |
| Evaluate limit as $x \to 4$ | Substitute $x = 4$ into $\frac{1}{\sqrt{x} + 2}$ | $\frac{1}{\sqrt{4} + 2} = \frac{1}{4}$ | $\frac{1}{4}$ |

---

## Final Answer

$$
\boxed{\lim_{x\to4}\frac{\sqrt{x} - 2}{x - 4} = \frac{1}{4}}
$$

- **Computed limit:** $\frac{1}{4}$ (or $0.25$).
- **Comparison with Exercise 3:** Both exercises use the conjugate identity $u - v = \frac{u^2 - v^2}{u + v}$ to remove a square root and turn a problematic difference into a benign sum in the denominator. However, Exercise 3 removes an $\infty - \infty$ indeterminate form at infinity (followed by dividing by the dominant term $n$), whereas Exercise 8 removes a $\frac{0}{0}$ indeterminate form at $x = 4$ (followed by canceling the common factor $x - 4$).