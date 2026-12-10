# Exercise 5. The Classical Limit Leading to the Number $e$

## Given

Consider the sequence defined for $n \ge 1$ by

$$
a_n = \left(1 + \frac{1}{n}\right)^n.
$$

## Problem statement

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

---

## Step 1: Mechanism — The $1^\infty$ Indeterminate Form and Euler's Number $e$

When evaluating $\lim_{n\to\infty} \left(1 + \frac{1}{n}\right)^n$, two competing effects act simultaneously as $n \to \infty$:

1. **The base approaches $1$:** Because $\lim_{n\to\infty} \frac{1}{n} = 0$, the base $1 + \frac{1}{n}$ gets arbitrarily close to $1$. If the exponent were fixed, any base approaching $1$ would yield a limit of $1$.
2. **The exponent grows without bound:** Simultaneously, the exponent $n \to +\infty$, which amplifies even a tiny excess $\frac{1}{n} > 0$ above $1$.

This competition produces the indeterminate form **$1^\infty$** — its limit is neither automatically $1$ nor automatically $+\infty$, and cannot be found by plugging $n = \infty$ into the base and exponent separately.

In mathematical analysis, the sequence $a_n = \left(1 + \frac{1}{n}\right)^n$ is shown to be **strictly increasing** and **bounded above** (specifically $2 \le a_n < 3$ for all $n \ge 1$). By the **Monotone Convergence Theorem**, the sequence converges to a finite real number, which defines Euler's number $e$:

$$
\lim_{n\to\infty}\left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828459\ldots
$$

---

## Step 2: State the Limit and Show Monotonicity & Boundedness

### 1. Value of the Limit

By the standard definition of Euler's number $e$:

$$
\boxed{\lim_{n\to\infty}\left(1 + \frac{1}{n}\right)^n = e \approx 2.71828}
$$

### 2. Why the Limit Exists (Monotone Convergence Outline)

Expanding $a_n = \left(1 + \frac{1}{n}\right)^n$ via the Binomial Theorem gives:

$$
\begin{aligned}
a_n &= \sum_{k=0}^{n} \binom{n}{k} \frac{1}{n^k} \\
    &= 1 + n \cdot \frac{1}{n} + \frac{n(n-1)}{2!} \cdot \frac{1}{n^2} + \frac{n(n-1)(n-2)}{3!} \cdot \frac{1}{n^3} + \cdots + \frac{n(n-1)\cdots 1}{n!} \cdot \frac{1}{n^n} \\
    &= 1 + 1 + \frac{1}{2!}\left(1 - \frac{1}{n}\right) + \frac{1}{3!}\left(1 - \frac{1}{n}\right)\left(1 - \frac{2}{n}\right) + \cdots + \frac{1}{n!}\left(1 - \frac{1}{n}\right)\cdots\left(1 - \frac{n-1}{n}\right).
\end{aligned}
$$

From this expansion:
- **Strictly increasing ($a_n < a_{n+1}$):** Passing from $n$ to $n+1$ replaces every factor $\left(1 - \frac{j}{n}\right)$ with the strictly larger factor $\left(1 - \frac{j}{n+1}\right)$ and adds one more positive term at the end, so $a_1 < a_2 < a_3 < \cdots$.
- **Bounded above ($a_n < 3$):** Since $1 - \frac{j}{n} < 1$ and $k! \ge 2^{k-1}$ for all $k \ge 1$,

$$
a_n < 1 + 1 + \frac{1}{2} + \frac{1}{4} + \cdots + \frac{1}{2^{n-1}} = 1 + \frac{1 - (1/2)^n}{1 - 1/2} < 1 + 2 = 3.
$$

Because $(a_n)$ is increasing and bounded above by $3$, it must converge to a finite limit $e \in (2, 3)$.

---

## Step 3: Calculate Several Values for Increasing $n$ and Compare with $e$

Compute $a_n = \left(1 + \frac{1}{n}\right)^n$ for progressively larger values of $n$ and compare each term with $e \approx 2.7182818$:

- **For $n = 1$:**

$$
a_1 = \left(1 + \frac{1}{1}\right)^1 = 2^1 = 2.0000000.
$$

- **For $n = 2$:**

$$
a_2 = \left(1 + \frac{1}{2}\right)^2 = \left(\frac{3}{2}\right)^2 = \frac{9}{4} = 2.2500000.
$$

- **For $n = 10$:**

$$
a_{10} = \left(1 + \frac{1}{10}\right)^{10} = (1.1)^{10} \approx 2.5937425.
$$

- **For $n = 100$:**

$$
a_{100} = \left(1 + \frac{1}{100}\right)^{100} = (1.01)^{100} \approx 2.7048138.
$$

- **For $n = 1\,000$:**

$$
a_{1000} = \left(1 + \frac{1}{1\,000}\right)^{1\,000} = (1.001)^{1\,000} \approx 2.7169239.
$$

- **For $n = 10\,000$:**

$$
a_{10000} = \left(1 + \frac{1}{10\,000}\right)^{10\,000} = (1.0001)^{10\,000} \approx 2.7181459.
$$

- **For $n = 100\,000$:**

$$
a_{100000} = \left(1 + \frac{1}{100\,000}\right)^{100\,000} = (1.00001)^{100\,000} \approx 2.7182682.
$$

### Comparison with the Limit $e \approx 2.7182818$

1. **Monotone approach from below:** Every computed value is strictly less than $e$ and increases steadily toward $e$ as $n$ grows ($2 < 2.25 < 2.5937 < 2.7048 < 2.7169 < 2.7181 < 2.71827 < e$).
2. **Slow rate of convergence:** Unlike rational sequences such as $\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$, the error $e - a_n \approx \frac{e}{2n}$ shrinks proportionally to $\frac{1}{n}$. Multiplying $n$ by $10$ gains roughly one additional accurate decimal digit of $e$.

---

## Step 4: Explain Why a Few Values Do Not Constitute a Proof

Computing $a_n$ for a finite list of integers (such as $n = 1, 2, 10, \dots, 100\,000$) illustrates the trend, but **never proves** that $\lim_{n\to\infty} a_n = e$ for four fundamental reasons:

1. **Limits describe infinitely many tail terms:** By definition, $\lim_{n\to\infty} a_n = L$ requires that for *every* $\varepsilon > 0$, there exists an index $N$ such that $\lvert a_n - L \rvert < \varepsilon$ for **all** $n > N$. Checking finitely many indices leaves infinitely many indices $n > 100\,000$ completely unverified.
2. **Finitely many terms can deceive:** Two sequences can agree on their first million terms and still have totally different limits—or one can diverge later. For instance, $b_n = \left(1 + \frac{1}{n}\right)^n + \frac{n}{10^{20}}$ looks identical to $a_n$ for $n \le 10^{12}$, yet $\lim_{n\to\infty} b_n = +\infty$.
3. **Numerical values cannot distinguish close limits:** From $a_{100000} \approx 2.7182682$ alone, computation cannot rule out that the sequence stabilizes at $2.7182800$ or $2.7182900$ instead of $e = 2.718281828\ldots$, nor can it rule out slow unbounded growth (like $\ln n$, which grows very slowly yet diverges to $+\infty$).
4. **Finite floating-point precision:** Direct decimal evaluation of $\left(1 + \frac{1}{n}\right)^n$ for huge $n$ suffers from rounding error in $1 + \frac{1}{n}$, whereas a deductive proof (such as proving monotonicity and boundedness via the Binomial Theorem) establishes convergence with certainty for all $n \in \mathbb{N}$ simultaneously.

---

## Summary Table

| $n$ | Expression $\left(1 + \frac{1}{n}\right)^n$ | Decimal Approximation | Difference $e - a_n$ ($e \approx 2.7182818$) | Observation |
|---|---|---|---|---|
| $1$ | $(1 + 1)^1$ | $2.0000000$ | $0.7182818$ | Starting value ($a_1 = 2$) |
| $2$ | $(1.5)^2$ | $2.2500000$ | $0.4682818$ | Increases toward $e$ |
| $10$ | $(1.1)^{10}$ | $2.5937425$ | $0.1245393$ | Approaches $2.6$ |
| $100$ | $(1.01)^{100}$ | $2.7048138$ | $0.0134680$ | Matches $e$ to $2.7$ |
| $1\,000$ | $(1.001)^{1000}$ | $2.7169239$ | $0.0013579$ | Matches $e$ to $2.71$ |
| $10\,000$ | $(1.0001)^{10000}$ | $2.7181459$ | $0.0001359$ | Matches $e$ to $2.718$ |
| $100\,000$ | $(1.00001)^{100000}$ | $2.7182682$ | $0.0000136$ | Matches $e$ to $2.7182$ |

---

## Final Answer

$$
\boxed{\lim_{n\to\infty}\left(1 + \frac{1}{n}\right)^n = e \approx 2.71828}
$$

- **Computed limit:** $e$ (Euler's number, approximately $2.718281828\ldots$).
- **Comparison with numerical values:** As $n$ increases ($1, 2, 10, 100, 1\,000, 10\,000, 100\,000$), the terms $a_n$ increase monotonically from $2$ toward $e$ from below ($2 \to 2.25 \to 2.5937 \to 2.7048 \to 2.7169 \to 2.7181 \to 2.71827$), gaining roughly one decimal digit of accuracy each time $n$ is multiplied by $10$.
- **Why a few values are not a proof:** A limit is an asymptotic property of *all* sufficiently large $n$; inspecting finitely many terms leaves infinitely many tail terms unchecked, cannot distinguish $e$ from nearby numbers or slowly diverging sequences, and relies on approximate decimal arithmetic rather than a deductive argument for every $n \in \mathbb{N}$.[cite: 2]