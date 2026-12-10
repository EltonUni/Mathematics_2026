# Exercise 12. Exponential Function Limit

## Given

Consider the function defined on a punctured neighborhood of $0$ (specifically for $x > -\frac{1}{3},\; x \neq 0$) by

$$
f(x) = (1 + 3x)^{1/x}[cite: 1].
$$

## Problem statement

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}[cite: 1].
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation[cite: 1].

---

## Step 1: Mechanism — Reducing $1^\infty$ Exponential Limits to the Standard $e$ Limit

When evaluating $\lim_{x\to 0} (1 + kx)^{1/x}$ (with $k \neq 0$), the base $1 + kx$ approaches $1$ while the exponent $\frac{1}{x}$ grows without bound in magnitude ($\pm\infty$), producing the indeterminate form **$1^\infty$**.

In Exercise 5, we established the discrete sequence limit

$$
\lim_{n\to\infty}\left(1 + \frac{1}{n}\right)^n = e[cite: 1].
$$

Its continuous real-variable counterpart (obtained via the substitution $t = \frac{1}{u}$, where $u \to 0 \iff \lvert t \rvert \to \infty$) is:

$$
\lim_{u\to 0}(1 + u)^{1/u} = e.
$$

To evaluate $\lim_{x\to 0}(1 + kx)^{1/x}$:

1. **Match the exponent to the reciprocal of the excess term $u = kx$:** Rewrite $\frac{1}{x}$ as $k \cdot \frac{1}{kx}$ so that the base $1 + kx$ is paired with the exact reciprocal exponent $\frac{1}{kx}$:

$$
(1 + kx)^{1/x} = \left[(1 + kx)^{\frac{1}{kx}}\right]^k.
$$

2. **Apply the substitution $u = kx$:** As $x \to 0$ with $x \neq 0$, the new variable $u = kx$ satisfies $u \to 0$ with $u \neq 0$, so the inner expression $(1 + u)^{1/u}$ converges to $e$.
3. **Use continuity of the power function $y \mapsto y^k$ at $y = e$:** Raising the inner limit $e$ to the constant outer power $k$ gives $e^k$.

---

## Step 2: Compute the Limit Using the Transformation to Exercise 5

Start with the given limit:

$$
L = \lim_{x\to 0}(1 + 3x)^{1/x}[cite: 1].
$$

**1. Check the domain near $x = 0$:**
For $0 < \lvert x \rvert < \frac{1}{3}$, we have $1 + 3x > 0$, so $(1 + 3x)^{1/x}$ is well-defined and strictly positive on both sides of $0$.

**2. Transform the exponent to match the reciprocal of $3x$:**
Write $\frac{1}{x} = \frac{3}{3x} = 3 \cdot \frac{1}{3x}$ and apply the exponent rule $a^{p \cdot q} = (a^p)^q$ (valid for $a = 1 + 3x > 0$):

$$
(1 + 3x)^{1/x}
= (1 + 3x)^{\frac{3}{3x}}
= \left[(1 + 3x)^{\frac{1}{3x}}\right]^3.
$$

**3. Introduce the substitution $u = 3x$:**
Let $u = 3x$. As $x \to 0$ ($x \neq 0$), we have $u \to 0$ ($u \neq 0$), so the expression inside the brackets becomes

$$
(1 + u)^{1/u}.
$$

**4. Connect with Exercise 5 and evaluate the inner limit:**
From Exercise 5, $\lim_{n\to\infty}\left(1 + \frac{1}{n}\right)^n = e$[cite: 1]. Extending this result to a continuous variable $t = \frac{1}{u}$ approaching $+\infty$ (as $u \to 0^+$) and $-\infty$ (as $u \to 0^-$) gives the fundamental continuous limit:

$$
\lim_{u\to 0}(1 + u)^{1/u} = e.
$$

(Equivalently, taking natural logarithms gives $\ln\left((1 + u)^{1/u}\right) = \frac{\ln(1 + u) - \ln 1}{u} \to \left.\frac{d}{du}\ln(1 + u)\right|_{u=0} = 1$, so $(1 + u)^{1/u} = \exp\left(\frac{\ln(1+u)}{u}\right) \to e^1 = e$.)

**5. Apply continuity of $g(y) = y^3$ at $y = e$:**
Because the cubic function $g(y) = y^3$ is continuous everywhere, we can pass the limit inside the outer power:

$$
L = \lim_{x\to 0}\left[(1 + 3x)^{\frac{1}{3x}}\right]^3
= \left[\lim_{u\to 0}(1 + u)^{1/u}\right]^3
= e^3.
$$

Therefore:

$$
\boxed{\lim_{x\to 0}(1 + 3x)^{1/x} = e^3 \approx 20.0855}
$$

---

## Step 3: Numerical Sanity Check Around $x = 0$

Evaluating $f(x) = (1 + 3x)^{1/x}$ for small nonzero values of $x$ on both sides of $0$ confirms convergence to $e^3 \approx 20.0855369$:

- **Approaching from the right ($x \to 0^+$):**
  - $f(0.1) = (1.3)^{10} \approx 13.7858492$.
  - $f(0.01) = (1.03)^{100} \approx 19.2186320$.
  - $f(0.001) = (1.003)^{1000} \approx 19.9958115$.
  - $f(0.0001) = (1.0003)^{10000} \approx 20.0765024$.
- **Approaching from the left ($x \to 0^-$):**
  - $f(-0.01) = (0.97)^{-100} \approx 21.0205737$.
  - $f(-0.001) = (0.997)^{-1000} \approx 20.1761522$.
  - $f(-0.0001) = (0.9997)^{-10000} \approx 20.0945792$.

From the right, $f(x)$ increases toward $e^3$; from the left, $f(x)$ decreases toward $e^3$. Both one-sided limits equal $e^3 \approx 20.0855$.

---

## Step 4: Connection with Exercise 5

1. **Same $1^\infty$ competition:** In Exercise 5, $\left(1 + \frac{1}{n}\right)^n$ balances a base approaching $1$ against an exponent tending to $+\infty$, yielding $e$[cite: 1]. Here, $(1 + 3x)^{1/x}$ balances a base $1 + 3x \to 1$ against an exponent $\frac{1}{x} \to \pm\infty$, except that the perturbation $3x$ from $1$ is **three times larger** than $\frac{1}{n}$ at the corresponding scale $n = \frac{1}{x}$.
2. **How the factor of $3$ changes the limit from $e$ to $e^3$:** Writing $(1 + 3x)^{1/x} = \left[(1 + 3x)^{\frac{1}{3x}}\right]^3$ shows that the inner expression $(1 + 3x)^{\frac{1}{3x}}$ behaves identically to $\left(1 + \frac{1}{n}\right)^n$ (with $n = \frac{1}{3x}$) and therefore converges to $e$, while the extra outer exponent $3$ cubes that limit to produce $e^3$.

---

## Summary Table

| Step / Component | Expression / Method | Calculation | Result |
|---|---|---|---|
| Original limit | $\lim_{x\to 0}(1 + 3x)^{1/x}$[cite: 1] | Base $1 + 3x \to 1$, exponent $\frac{1}{x} \to \pm\infty$ | Indeterminate form $1^\infty$ |
| Rewrite exponent | Match reciprocal of $3x$ | $(1 + 3x)^{\frac{3}{3x}} = \left[(1 + 3x)^{\frac{1}{3x}}\right]^3$ | Nested power expression |
| Substitute $u = 3x$ | $x \to 0 \implies u = 3x \to 0$ | $\left[\lim_{u\to 0}(1 + u)^{1/u}\right]^3$ | Uses Exercise 5 ($e$ limit)[cite: 1] |
| Final limit value | Apply $\lim_{u\to 0}(1 + u)^{1/u} = e$ | $e^3$ | $e^3 \approx 20.0855$ |

---

## Final Answer

$$
\boxed{\lim_{x\to 0}(1 + 3x)^{1/x} = e^3}
$$

- **Computed limit:** $e^3$ (approximately $20.0855$).
- **Connection to Exercise 5 and transformation:** Rewriting the exponent as $\frac{1}{x} = 3 \cdot \frac{1}{3x}$ transforms $(1 + 3x)^{1/x}$ into $\left[(1 + 3x)^{\frac{1}{3x}}\right]^3$. Substituting $u = 3x \to 0$ reduces the inner base to the continuous form of Exercise 5's limit, $\lim_{u\to 0}(1 + u)^{1/u} = e$[cite: 1], and raising it to the outer power $3$ yields $e^3$.