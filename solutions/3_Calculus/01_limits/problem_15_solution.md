# Exercise 15. Observation Versus Proof

## Given

We select one sequence and one function from this exercise set:

1. **Selected sequence (from Exercise 3):**

$$a_n = \sqrt{n^2 + 5n} - n, \qquad n \ge 1,$$

with target limit as $n \to \infty$.

2. **Selected function (from Exercise 8):**

$$f(x) = \frac{\sqrt{x} - 2}{x - 4}, \qquad x \ge 0,\; x \neq 4,$$

with target limit point $c = 4$.

## Problem statement

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

---

## Step 1: Numerical Investigation of the Selected Sequence $a_n = \sqrt{n^2 + 5n} - n$

Evaluate $a_n = \sqrt{n^2 + 5n} - n$ for progressively larger indices $n$:

| $n$ | Exact Expression $\sqrt{n^2 + 5n} - n$ | Decimal Approximation | Distance to $\frac{5}{2} = 2.5$ |
|---|---|---|---|
| $1$ | $\sqrt{6} - 1$ | $1.449490$ | $1.050510$ |
| $5$ | $\sqrt{50} - 5$ | $2.071068$ | $0.428932$ |
| $10$ | $\sqrt{150} - 10$ | $2.247449$ | $0.252551$ |
| $50$ | $\sqrt{2\,750} - 50$ | $2.440442$ | $0.059558$ |
| $100$ | $\sqrt{10\,500} - 100$ | $2.469508$ | $0.030492$ |
| $1\,000$ | $\sqrt{1\,005\,000} - 1\,000$ | $2.496883$ | $0.003117$ |
| $10\,000$ | $\sqrt{100\,050\,000} - 10\,000$ | $2.499688$ | $0.000312$ |

### Sketch of the Sequence Behavior ($a_n$ vs. $n$)

```text
  a_n
  2.6 |
  2.5 | - - - - - - - - - - - - - - - - - - - - - - - - - - -  (limit L = 2.5)
  2.4 |                               *       *       *
  2.3 |                       *
  2.2 |               *
  2.1 |           *
  2.0 |
      |
  1.5 |   *
  1.4 +---+---+-------+-------+-------+-------+-------+-------> n
          1   5      10      50      100    1000   10000
```

**Observed behavior:** The points $(n, a_n)$ rise steadily from below and flatten out against the horizontal dashed line $y = 2.5$, with the remaining gap shrinking roughly tenfold each time $n$ increases tenfold.

---

## Step 2: Numerical Investigation of the Selected Function $f(x) = \frac{\sqrt{x} - 2}{x - 4}$ Near $x = 4$

Prepare a table of values for $f(x)$ with $x$ approaching $4$ from the left ($x < 4$) and from the right ($x > 4$):

| Approach Direction | $x$ | $\sqrt{x} - 2$ | $x - 4$ | $f(x) = \frac{\sqrt{x} - 2}{x - 4}$ |
|---|---|---|---|---|
| Left ($x \to 4^-$) | $3.5$ | $-0.129171$ | $-0.5$ | $0.258343$ |
| Left ($x \to 4^-$) | $3.9$ | $-0.025158$ | $-0.1$ | $0.251582$ |
| Left ($x \to 4^-$) | $3.99$ | $-0.002502$ | $-0.01$ | $0.250156$ |
| Left ($x \to 4^-$) | $3.999$ | $-0.000250$ | $-0.001$ | $0.250016$ |
| **Limit point** | **$4$** | **$0$** | **$0$** | **Undefined ($\frac{0}{0}$)** |
| Right ($x \to 4^+$) | $4.001$ | $0.000250$ | $0.001$ | $0.249984$ |
| Right ($x \to 4^+$) | $4.01$ | $0.002498$ | $0.01$ | $0.249844$ |
| Right ($x \to 4^+$) | $4.1$ | $0.024846$ | $0.1$ | $0.248457$ |
| Right ($x \to 4^+$) | $4.5$ | $0.121320$ | $0.5$ | $0.242641$ |

### Sketch of the Function Behavior ($y = f(x)$ Near $x = 4$)

```text
    y
  0.30 |
       |
  0.26 |   * .
  0.25 | - - - - * - - - o - - - * - - - - -  (limit L = 0.25, open hole at (4, 0.25))
  0.24 |                   ' . *
       |
  0.20 +---------+-------+-------+---------> x
                3.5      4      4.5
```

**Observed behavior:** As $x \to 4^-$ (from the left), $f(x)$ decreases smoothly toward $0.25$; as $x \to 4^+$ (from the right), $f(x)$ increases smoothly toward $0.25$. At $x = 4$ itself, the graph has an open hole (removable discontinuity) at $(4, 0.25)$.

---

## Step 3: Compare Numerical Observations with Analytical Results

1. **Sequence comparison:**
   - **Analytical proof (Exercise 3):** Conjugating gives

$$
\lim_{n\to\infty}\left(\sqrt{n^2 + 5n} - n\right) = \lim_{n\to\infty}\frac{5}{\sqrt{1 + \frac{5}{n}} + 1} = \frac{5}{2} = 2.5.
$$

   - **Agreement:** The table ($1.4495 \to 2.2474 \to 2.4695 \to 2.4997$) and sketch both exhibit monotonic convergence toward $2.5$ from below, matching the exact limit $\frac{5}{2}$.
2. **Function comparison:**
   - **Analytical proof (Exercise 8):** Rationalizing the numerator gives

$$
\lim_{x\to 4}\frac{\sqrt{x} - 2}{x - 4} = \lim_{x\to 4}\frac{1}{\sqrt{x} + 2} = \frac{1}{4} = 0.25.
$$

   - **Agreement:** Both the left-hand table entries ($0.2583 \to 0.250016$) and right-hand table entries ($0.2426 \to 0.249984$) converge to $0.25$, matching the exact limit $\frac{1}{4}$.

---

## Step 4: Explain Why Finite Calculations or a Sketch Do Not Constitute a Proof

Although numerical tables and graphs provide valuable intuition and sanity checks, **they never prove that a limit exists or equals a specific value** for five fundamental reasons:

1. **Universal quantification over infinitely many points ($\varepsilon$-$N$ and $\varepsilon$-$\delta$ definitions):**
   - For a sequence, $\lim_{n\to\infty} a_n = L$ requires that for *every* $\varepsilon > 0$, $\lvert a_n - L \rvert < \varepsilon$ holds for **all** integers $n > N$. Evaluating seven terms ($n \le 10\,000$) says nothing deductive about the infinitely many terms $n > 10\,000$.
   - For a function, $\lim_{x\to 4} f(x) = L$ requires that $\lvert f(x) - L \rvert < \varepsilon$ holds for **all real numbers** $x$ in some punctured interval $0 < \lvert x - 4 \rvert < \delta$ (continuum many points, not just eight sample values).
2. **Finitely many samples can hide divergence or jump behavior:**
   - A modified sequence $\tilde{a}_n = \sqrt{n^2 + 5n} - n + \frac{n}{10^{15}}$ matches $a_n$ to $11$ decimal places at $n = 10\,000$, yet $\lim_{n\to\infty} \tilde{a}_n = +\infty$.
   - A modified function $\tilde{f}(x) = \frac{\sqrt{x} - 2}{x - 4} + \sin\left(\frac{1}{x - 4}\right)$ can agree with $f(x)$ at a finite list of chosen grid points (where $\sin\left(\frac{1}{x - 4}\right) = 0$) while oscillating endlessly between $-0.75$ and $1.25$ as $x \to 4$.
3. **Inability to distinguish exact limits from nearby values:**
   - From $a_{10000} \approx 2.499688$ and $f(3.999) \approx 0.250016$, numerical inspection alone cannot prove the limits are *exact* $\frac{5}{2}$ and $\frac{1}{4}$ rather than $2.5000001$ or $0.2499999$.
4. **Catastrophic cancellation and finite-precision rounding errors:**
   - For very large $n$ (say $n = 10^{12}$), subtracting nearly equal floating-point numbers $\sqrt{n^2 + 5n} - n$ loses significant digits and can falsely round to $0$, whereas the algebraic conjugate $\frac{5}{\sqrt{1 + 5/n} + 1}$ proves the true limit is $\frac{5}{2}$.
5. **Sketches interpolate visually without justification:**
   - Drawing a smooth curve through plotted dots assumes continuity and monotonicity between sampled points—precisely the properties that a rigorous proof must establish rather than assume.

---

## Summary Table

| Object | Analytical Limit | Numerical / Visual Observation | Why Observation $\neq$ Proof |
|---|---|---|---|
| Sequence $a_n = \sqrt{n^2 + 5n} - n$ ($n \to \infty$) | $\frac{5}{2} = 2.5$ (via conjugation) | Terms rise monotonically from $1.4495$ ($n=1$) to $2.4997$ ($n=10\,000$) | Only checks finitely many $n$; cannot verify infinitely many tail terms or eliminate rounding error |
| Function $f(x) = \frac{\sqrt{x} - 2}{x - 4}$ ($x \to 4$) | $\frac{1}{4} = 0.25$ (via rationalization) | Values approach $0.25$ from both left ($0.250016$) and right ($0.249984$), with hole at $x=4$ | Only checks isolated points; cannot rule out wild oscillation on uninspected real numbers near $4$ |

---

## Final Answer

- **Sequence observation vs. proof ($a_n = \sqrt{n^2 + 5n} - n$):** Computing values up to $n = 10\,000$ ($a_{10000} \approx 2.499688$) and sketching $(n, a_n)$ show a steady approach toward $2.5$ from below, matching the exact analytical limit $\frac{5}{2}$.
- **Function observation vs. proof ($f(x) = \frac{\sqrt{x} - 2}{x - 4}$):** Evaluating $f(x)$ from both sides of $x = 4$ ($f(3.999) \approx 0.250016$ and $f(4.001) \approx 0.249984$) and sketching the curve show both branches meeting at an open hole at $(4, 0.25)$, matching the exact analytical limit $\frac{1}{4}$.
- **Why finite calculations or a sketch are not a proof:** Limits govern **all** infinitely many tail indices $n > N$ or **all** continuum-many real inputs $0 < \lvert x - c \rvert < \delta$. Any finite table or hand-drawn sketch inspects only finitely many points, relies on finite decimal precision, and cannot rule out unseen oscillations, jumps, or divergence beyond the sampled points.