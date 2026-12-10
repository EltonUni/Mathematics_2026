# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Given

Consider the rational function

$$
f(x) = \frac{3x^2 - x + 1}{5x^2 + 4x - 2}.
$$

## Problem statement

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

---

## Step 1: Mechanism — Transferring Polynomial Dominance from Sequences to Functions

For a rational function

$$
f(x) = \frac{P(x)}{Q(x)} = \frac{a_d x^d + a_{d-1} x^{d-1} + \cdots + a_0}{b_d x^d + b_{d-1} x^{d-1} + \cdots + b_0}, \qquad a_d \neq 0,\quad b_d \neq 0,
$$

where both the numerator and denominator are polynomials of the **same degree** $d$, both grow without bound as $x \to \infty$, creating an $\frac{\infty}{\infty}$ indeterminate form.

The algebraic technique is identical to Exercise 1:

1. **Factor out or divide by the highest power $x^d$:** For all $x$ large enough that $x \neq 0$ and $Q(x) \neq 0$, divide both numerator and denominator by $x^d$ so that the leading terms become constants $a_d$ and $b_d$, while every lower-degree term becomes $\frac{c}{x^j}$ with $j \ge 1$.
2. **Apply basic power-decay limits at infinity:** Using $\lim_{x\to\infty} \frac{1}{x^j} = 0$ for every integer $j \ge 1$, every lower-degree fraction approaches $0$ as $x \to \infty$.
3. **Evaluate the quotient of limits:** Because the denominator approaches the nonzero constant $b_d$, the limit of the quotient equals the ratio of the leading coefficients $\frac{a_d}{b_d}$.

---

## Step 2: Compute the Limit Step-by-Step

Start with the given limit:

$$
L = \lim_{x\to\infty}\frac{3x^2 - x + 1}{5x^2 + 4x - 2}.
$$

**1. Check the domain for large $x$:**
The denominator $5x^2 + 4x - 2 = 0$ has roots

$$
x = \frac{-4 \pm \sqrt{16 - 4(5)(-2)}}{10} = \frac{-4 \pm \sqrt{56}}{10} = \frac{-2 \pm \sqrt{14}}{5}.
$$

Since $\frac{-2 + \sqrt{14}}{5} \approx 0.348$, the function $f(x)$ is well-defined and continuous for all $x > 1$ (and in particular for all sufficiently large $x$).

**2. Identify the common polynomial degree:**
Both the numerator $3x^2 - x + 1$ and the denominator $5x^2 + 4x - 2$ have degree $d = 2$, so the highest power of $x$ is $x^2$.

**3. Divide both the numerator and the denominator by $x^2$ (valid for all $x > 1$):**

$$
\frac{3x^2 - x + 1}{5x^2 + 4x - 2}
= \frac{\dfrac{3x^2 - x + 1}{x^2}}{\dfrac{5x^2 + 4x - 2}{x^2}}
= \frac{3 - \dfrac{1}{x} + \dfrac{1}{x^2}}{5 + \dfrac{4}{x} - \dfrac{2}{x^2}}.
$$

**4. Evaluate the limit of each individual term as $x \to \infty$:**
Since $\lim_{x\to\infty} \frac{1}{x} = 0$ and $\lim_{x\to\infty} \frac{1}{x^2} = 0$, we have:

$$
\lim_{x\to\infty} \frac{1}{x} = 0, \qquad
\lim_{x\to\infty} \frac{1}{x^2} = 0, \qquad
\lim_{x\to\infty} \frac{4}{x} = 0, \qquad
\lim_{x\to\infty} \frac{2}{x^2} = 0.
$$

**5. Apply the sum, difference, and quotient laws for function limits:**

$$
L = \frac{\lim_{x\to\infty}\left(3 - \dfrac{1}{x} + \dfrac{1}{x^2}\right)}{\lim_{x\to\infty}\left(5 + \dfrac{4}{x} - \dfrac{2}{x^2}\right)}
= \frac{3 - 0 + 0}{5 + 0 - 0}
= \frac{3}{5} = 0.6.
$$

Therefore:

$$
\boxed{\lim_{x\to\infty}\frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \frac{3}{5}}
$$

---

## Step 3: Numerical Sanity Check for Large $x$

Evaluating $f(x) = \frac{3x^2 - x + 1}{5x^2 + 4x - 2}$ at increasing (including non-integer) values of $x$ confirms the limit $\frac{3}{5} = 0.6$:

- **For $x = 10$:**

$$
f(10) = \frac{3(100) - 10 + 1}{5(100) + 4(10) - 2} = \frac{291}{538} \approx 0.5409.
$$

- **For $x = 100.5$:**

$$
f(100.5) = \frac{3(10\,100.25) - 100.5 + 1}{5(10\,100.25) + 4(100.5) - 2} = \frac{30\,201.25}{50\,901.25} \approx 0.5933.
$$

- **For $x = 1\,000$:**

$$
f(1\,000) = \frac{3(1\,000\,000) - 1\,000 + 1}{5(1\,000\,000) + 4(1\,000) - 2} = \frac{2\,999\,001}{5\,003\,998} \approx 0.5993.
$$

As $x$ grows large, $f(x)$ approaches $\frac{3}{5} = 0.6$ steadily from below.

---

## Step 4: Comparison with Exercise 1 — What Changes and What Stays the Same

### What Stays the Same

1. **The algebraic manipulation:** In both Exercise 1 and Exercise 6, we have a quotient of two quadratic polynomials ($d = 2$), and we divide the numerator and denominator by the highest power of the variable ($n^2$ in Exercise 1; $x^2$ in Exercise 6).
2. **Dominance of the highest-degree terms:** Lower-degree terms ($\frac{1}{x}, \frac{1}{x^2}, \frac{4}{x}, \frac{2}{x^2}$) vanish at infinity just as $\frac{3}{n}, \frac{1}{n^2}, \frac{5}{n}, \frac{7}{n^2}$ did for sequences.
3. **The limit laws and final formula:** The sum, difference, and quotient rules for limits apply identically, reducing the limit to the ratio of the leading coefficients ($\frac{4}{2} = 2$ in Exercise 1; $\frac{3}{5}$ in Exercise 6).
4. **Heine's connection:** Evaluating $f(x)$ along integer inputs $x = n$ produces the sequence $f(n) = \frac{3n^2 - n + 1}{5n^2 + 4n - 2}$, which shares the exact same limit $\frac{3}{5}$.

### What Changes When Moving from $n$ to $x$

1. **Discrete vs. continuous domain:** In Exercise 1, the index $n \in \mathbb{N}$ increases in discrete integer steps ($n = 2, 3, 4, \dots$). In Exercise 6, $x \in \mathbb{R}$ varies continuously across *all* sufficiently large real numbers, not just integers.
2. **Formal definition ($\varepsilon$-$N$ vs. $\varepsilon$-$M$):** For a sequence, convergence to $L$ means $\lvert a_n - L \rvert < \varepsilon$ for all integers $n > N$. For a function as $x \to \infty$, convergence to $L$ means $\lvert f(x) - L \rvert < \varepsilon$ for **all real numbers** $x > M$.
3. **Direction of infinity and geometric interpretation:** For sequences, $n \to \infty$ always means $n \to +\infty$ along the natural numbers. For a real variable $x$, one can consider both $x \to +\infty$ and $x \to -\infty$ (here $x \to \infty$ denotes $x \to +\infty$, though for this rational function $x \to -\infty$ also gives $\frac{3}{5}$), and the result defines a **horizontal asymptote** $y = \frac{3}{5}$ of the continuous graph $y = f(x)$.

---

## Summary Table

| Aspect | Exercise 1 (Sequence $a_n$) | Exercise 6 (Function $f(x)$) |
|---|---|---|
| Expression | $\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$ | $\frac{3x^2 - x + 1}{5x^2 + 4x - 2}$ |
| Variable & domain | Discrete integer $n \in \mathbb{N}$ ($n \ge 2$) | Continuous real $x \in \mathbb{R}$ ($x > \frac{-2+\sqrt{14}}{5}$) |
| Algebraic step | Divide numerator and denominator by $n^2$ | Divide numerator and denominator by $x^2$ |
| Reduced form | $\frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}$ | $\frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}$ |
| Limit value | $\frac{4}{2} = 2$ | $\frac{3}{5}$ |
| Geometric meaning | Tail values $a_n$ cluster around $2$ | Graph $y = f(x)$ has horizontal asymptote $y = \frac{3}{5}$ |

---

## Final Answer

$$
\boxed{\lim_{x\to\infty}\frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \frac{3}{5}}
$$

- **Computed limit:** $\frac{3}{5}$ (or $0.6$).
- **Comparison with Exercise 1:**
  - **What stays the same:** The algebraic method is identical—both numerator and denominator have degree $2$, so dividing by the highest power ($x^2$ instead of $n^2$) causes all lower-degree terms to vanish as the variable grows without bound, leaving the ratio of the leading coefficients $\frac{3}{5}$.
  - **What changes:** The variable changes from a discrete natural number $n \in \mathbb{N}$ advancing in integer steps to a continuous real variable $x \in \mathbb{R}$ taking all real values beyond some threshold $M$, which geometrically describes the horizontal asymptote $y = \frac{3}{5}$ of the function's graph.