# Exercise 4. Powers and Oscillation

## Given

Consider the four sequences defined for $n \ge 1$ by

$$
a_n = \left(\frac{2}{3}\right)^n, \qquad
b_n = \left(\frac{3}{2}\right)^n, \qquad
c_n = (-1)^n, \qquad
d_n = \frac{(-1)^n}{n}.
$$

## Problem statement

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

---

## Step 1: Mechanism — Geometric Growth, Decay, and Oscillation

To classify sequences built from $n$-th powers $q^n$ (with $q \in \mathbb{R}$) and alternating signs $(-1)^n$, examine how the magnitude $\lvert x_n \rvert$ and the sign of $x_n$ evolve as $n \to \infty$:

1. **Geometric sequences $q^n$:**
   - **If $\lvert q \rvert < 1$:** Multiplying by $q$ repeatedly shrinks the distance from $0$ by a constant factor $\lvert q \rvert < 1$ at every step, so $\lim_{n\to\infty} q^n = 0$ (exponential decay to $0$).
   - **If $q > 1$:** Multiplying by $q > 1$ repeatedly amplifies the term by a constant factor greater than $1$, so $\lim_{n\to\infty} q^n = +\infty$ (unbounded exponential growth).
   - **If $q = -1$:** The magnitude stays fixed at $\lvert (-1)^n \rvert = 1$ while the sign flips at every step, producing persistent bounded oscillation between $-1$ and $+1$ with no limit.
2. **Damped oscillation and the Squeeze Theorem:**
   - When an oscillating factor $(-1)^n$ is multiplied by a sequence $u_n \to 0$ (here $u_n = \frac{1}{n}$), we bound the terms between two sequences converging to $0$:

$$
-\lvert u_n \rvert \le (-1)^n u_n \le \lvert u_n \rvert.
$$

   - By the **Squeeze Theorem**, since both outer bounds converge to $0$, the oscillating sequence also converges to $0$.

---

## Step 2: Analyze Each Sequence

### 1. First Sequence: $a_n = \left(\frac{2}{3}\right)^n$

- **Type of behavior:** **Monotonically decreasing and convergent to $0$** (exponential decay).
- **First few terms:**

$$
a_1 = \frac{2}{3} \approx 0.6667, \quad
a_2 = \frac{4}{9} \approx 0.4444, \quad
a_3 = \frac{8}{27} \approx 0.2963, \quad
a_4 = \frac{16}{81} \approx 0.1975.
$$

- **Justification:**
  1. **Monotonicity and boundedness:** Every term is strictly positive ($a_n > 0$), and $a_{n+1} = \frac{2}{3} a_n < a_n$, so the sequence is strictly decreasing and bounded below by $0$.
  2. **Explicit limit:** Here $q = \frac{2}{3}$ satisfies $0 < q < 1$. Write $\frac{3}{2} = 1 + h$ with $h = \frac{1}{2} > 0$. By Bernoulli's inequality, for every $n \ge 1$,

$$
\left(\frac{3}{2}\right)^n = (1 + h)^n \ge 1 + nh = 1 + \frac{n}{2}.
$$

  Taking reciprocals gives

$$
0 < \left(\frac{2}{3}\right)^n \le \frac{1}{1 + \frac{n}{2}}.
$$

  Since $\lim_{n\to\infty} \frac{1}{1 + n/2} = 0$, the Squeeze Theorem implies

$$
\lim_{n\to\infty} \left(\frac{2}{3}\right)^n = 0.
$$

---

### 2. Second Sequence: $b_n = \left(\frac{3}{2}\right)^n$

- **Type of behavior:** **Monotonically increasing and divergent to $+\infty$** (unbounded exponential growth).
- **First few terms:**

$$
b_1 = \frac{3}{2} = 1.5, \quad
b_2 = \frac{9}{4} = 2.25, \quad
b_3 = \frac{27}{8} = 3.375, \quad
b_4 = \frac{81}{16} = 5.0625.
$$

- **Justification:**
  1. **Monotonicity:** Since $b_n > 0$ and $b_{n+1} = \frac{3}{2} b_n > b_n$, the sequence is strictly increasing.
  2. **Unboundedness:** Using Bernoulli's inequality with $\frac{3}{2} = 1 + \frac{1}{2}$, for every $n \ge 1$,

$$
\left(\frac{3}{2}\right)^n = \left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}.
$$

  For any arbitrarily large number $M > 0$, choosing $n > 2(M - 1)$ ensures $b_n \ge 1 + \frac{n}{2} > M$. Therefore, $b_n$ grows without bound and has no finite limit:

$$
\lim_{n\to\infty} \left(\frac{3}{2}\right)^n = +\infty.
$$

---

### 3. Third Sequence: $c_n = (-1)^n$

- **Type of behavior:** **Bounded, non-convergent (divergent by oscillation)**.
- **First few terms:**

$$
c_1 = -1, \quad
c_2 = 1, \quad
c_3 = -1, \quad
c_4 = 1, \quad
c_5 = -1, \quad
c_6 = 1.
$$

- **Justification:**
  1. **Boundedness:** Every term satisfies $\lvert c_n \rvert = 1$, so $-1 \le c_n \le 1$ for all $n \ge 1$.
  2. **Proof of divergence via subsequences:** Consider the subsequence of even-indexed terms and the subsequence of odd-indexed terms:

$$
c_{2k} = (-1)^{2k} = 1 \implies \lim_{k\to\infty} c_{2k} = 1, \qquad
c_{2k-1} = (-1)^{2k-1} = -1 \implies \lim_{k\to\infty} c_{2k-1} = -1.
$$

  Because every subsequence of a convergent sequence must converge to the same limit, and here two subsequences approach different values ($1 \neq -1$), the sequence $(-1)^n$ does not approach any single number and therefore diverges.

---

### 4. Fourth Sequence: $d_n = \frac{(-1)^n}{n}$

- **Type of behavior:** **Damped oscillation; convergent to $0$**.
- **First few terms:**

$$
d_1 = -1, \quad
d_2 = \frac{1}{2} = 0.5, \quad
d_3 = -\frac{1}{3} \approx -0.3333, \quad
d_4 = \frac{1}{4} = 0.25, \quad
d_5 = -\frac{1}{5} = -0.2.
$$

- **Justification:**
  1. **Alternating signs:** Odd-indexed terms $d_{2k-1} = -\frac{1}{2k-1}$ are negative, while even-indexed terms $d_{2k} = \frac{1}{2k}$ are positive, so the sequence alternates across $0$ at every step.
  2. **Proof of convergence via the Squeeze Theorem:** Since $-1 \le (-1)^n \le 1$ and $n > 0$ for all $n \ge 1$, dividing through by $n$ gives

$$
-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}.
$$

  Both bounding sequences converge to $0$:

$$
\lim_{n\to\infty} \left(-\frac{1}{n}\right) = 0 \qquad \text{and} \qquad \lim_{n\to\infty} \frac{1}{n} = 0.
$$

  By the Squeeze Theorem, the sandwiched sequence converges to $0$ as well:

$$
\lim_{n\to\infty} \frac{(-1)^n}{n} = 0.
$$

---

## Step 3: Key Takeaway Comparing $c_n$ and $d_n$

Comparing $(-1)^n$ and $\frac{(-1)^n}{n}$ highlights an essential principle: **oscillation alone does not prevent convergence.**

- In $c_n = (-1)^n$, the amplitude of oscillation remains constant at $1$, keeping the even and odd terms separated by distance $2$ forever.
- In $d_n = \frac{(-1)^n}{n}$, the factor $\frac{1}{n}$ damps the amplitude toward $0$, pulling both the positive and negative terms arbitrarily close to $0$ as $n \to \infty$.

---

## Summary Table

| Sequence | Sample Terms ($n=1,2,3,4$) | Bounded? | Monotonic? | Behavior Type | Limit as $n \to \infty$ |
|---|---|---|---|---|---|
| $a_n = \left(\frac{2}{3}\right)^n$ | $\frac{2}{3}, \frac{4}{9}, \frac{8}{27}, \frac{16}{81}$ | Yes ($0 < a_n \le \frac{2}{3}$) | Strictly decreasing | Convergent (exponential decay) | $0$ |
| $b_n = \left(\frac{3}{2}\right)^n$ | $\frac{3}{2}, \frac{9}{4}, \frac{27}{8}, \frac{81}{16}$ | No (unbounded above) | Strictly increasing | Divergent to $+\infty$ (exponential growth) | $+\infty$ |
| $c_n = (-1)^n$ | $-1, 1, -1, 1$ | Yes ($\lvert c_n \rvert = 1$) | No (alternates) | Divergent (undamped oscillation) | Does not exist |
| $d_n = \frac{(-1)^n}{n}$ | $-1, \frac{1}{2}, -\frac{1}{3}, \frac{1}{4}$ | Yes ($\lvert d_n \rvert \le 1$) | No (alternates) | Convergent (damped oscillation) | $0$ |

---

## Final Answer

$$
\boxed{
\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0, \quad
\lim_{n\to\infty}\left(\frac{3}{2}\right)^n = +\infty, \quad
\lim_{n\to\infty}(-1)^n \text{ does not exist}, \quad
\lim_{n\to\infty}\frac{(-1)^n}{n} = 0
}
$$

- **$\left(\frac{2}{3}\right)^n$:** Monotonically decreasing and **converges to $0$**, because the base $\frac{2}{3}$ satisfies $0 < \frac{2}{3} < 1$.
- **$\left(\frac{3}{2}\right)^n$:** Monotonically increasing and **diverges to $+\infty$**, because the base $\frac{3}{2} > 1$ causes unbounded exponential growth.
- **$(-1)^n$:** Bounded and **diverges by oscillation**, because its even subsequence converges to $1$ while its odd subsequence converges to $-1$.
- **$\frac{(-1)^n}{n}$:** **Converges to $0$** despite alternating signs, because $-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}$ and $\pm\frac{1}{n} \to 0$ (Squeeze Theorem).[cite: 2]