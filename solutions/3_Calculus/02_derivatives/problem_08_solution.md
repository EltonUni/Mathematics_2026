# Problem 8. Two Exponential Functions

## Given

Consider the sum of two exponential functions defined on $\mathbb{R}$ by

$$
f(x) = e^{2x - 3} + 5^x.
$$

## Problem statement

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln 5$ appears in the second.

---

## Step 1: Mechanism — Two Distinct Mechanisms for Exponential Derivatives

Although both $e^{2x - 3}$ and $5^x$ are exponential expressions, they require two distinct differentiation mechanisms:

1. **Natural exponential with an inner linear function ($e^{u(x)}$) — Chain Rule:**
   The natural base $e$ is defined by the fundamental property $\frac{d}{du}(e^u) = e^u$. When the exponent is a composite function $u(x)$ rather than $x$, the Chain Rule gives

$$
\frac{d}{dx}\left(e^{u(x)}\right) = e^{u(x)} \cdot u'(x).
$$

2. **General exponential with a constant base $a > 0$ ($a^x$) — Base Conversion to $e$:**
   Using the identity $a = e^{\ln a}$ (valid for every $a > 0$), rewrite $a^x$ as a natural exponential $e^{(\ln a)x}$ and apply the Chain Rule:

$$
\frac{d}{dx}\left(a^x\right) = \frac{d}{dx}\left(e^{(\ln a)x}\right) = e^{(\ln a)x} \cdot \ln a = a^x \ln a.
$$

---

## Step 2: Compute the Derivative $f'(x)$

Apply the Sum Rule to differentiate $f(x) = e^{2x - 3} + 5^x$ term by term:

$$
f'(x) = \frac{d}{dx}\left(e^{2x - 3}\right) + \frac{d}{dx}\left(5^x\right)
$$

### 1. Differentiate the First Term $e^{2x - 3}$

Let $u(x) = 2x - 3$ be the inner function, with derivative $u'(x) = 2$, and let $g(u) = e^u$ be the outer function, with derivative $g'(u) = e^u$. Applying the Chain Rule gives:

$$
\frac{d}{dx}\left(e^{2x - 3}\right) = e^{2x - 3} \cdot \frac{d}{dx}(2x - 3) = e^{2x - 3} \cdot 2 = 2e^{2x - 3}.
$$

### 2. Differentiate the Second Term $5^x$

Rewrite $5^x$ with base $e$ using $5 = e^{\ln 5}$, so $5^x = \left(e^{\ln 5}\right)^x = e^{(\ln 5)x}$. Applying the Chain Rule with inner function $v(x) = (\ln 5)x$ (whose derivative is $v'(x) = \ln 5$) gives:

$$
\frac{d}{dx}\left(5^x\right) = \frac{d}{dx}\left(e^{(\ln 5)x}\right) = e^{(\ln 5)x} \cdot \ln 5 = 5^x \ln 5.
$$

### 3. Combine Both Terms

Adding the two derivatives yields:

$$
\boxed{f'(x) = 2e^{2x - 3} + 5^x \ln 5}
$$

---

## Step 3: Explain Why the Factors $2$ and $\ln 5$ Appear

### 1. Why the Factor $2$ Appears in the First Term ($2e^{2x - 3}$)

- **Origin (Chain Rule — inner exponent scaling):** The base is already the natural base $e$, so differentiating the outer exponential layer introduces no base-conversion factor ($\ln e = 1$). However, the exponent is $u(x) = 2x - 3$, which increases **twice as fast** as $x$ ($\frac{du}{dx} = 2$).
- By the Chain Rule $\frac{d}{dx}(e^{u(x)}) = e^{u(x)} \cdot u'(x)$, multiplying by $u'(x) = 2$ accounts for the rate at which the exponent $2x - 3$ changes with respect to $x$. (The constant shift $-3$ has derivative $0$, so it affects the vertical scaling $e^{-3}$ but contributes nothing to the multiplier $2$.)

### 2. Why the Factor $\ln 5$ Appears in the Second Term ($5^x \ln 5$)

- **Origin (Change of base from $5$ to $e$):** Unlike $e^x$, the function $5^x$ does **not** equal its own derivative because $5 \neq e$. To differentiate $5^x$ using the natural exponential rule $\frac{d}{du}(e^u) = e^u$, we express $5^x$ as $e^{(\ln 5)x}$.
- Because $5 > e$ ($\ln 5 \approx 1.6094 > 1$), $5^x$ grows proportionally faster than $e^x$. Differentiating $e^{(\ln 5)x}$ brings down the constant coefficient $\ln 5$ of $x$ in the exponent, producing $5^x \ln 5$.
- Equivalently, from the limit definition of the derivative:

$$
\frac{d}{dx}(5^x) = \lim_{h\to 0}\frac{5^{x+h} - 5^x}{h} = 5^x \lim_{h\to 0}\frac{5^h - 1}{h} = 5^x \ln 5,
$$

  where $\ln 5 = \lim_{h\to 0}\frac{5^h - 1}{h}$ is precisely the slope of $y = 5^x$ at $x = 0$.

---

## Step 4: Numerical Sanity Check at $x_0 = 1$

At $x_0 = 1$:
- **Exact derivative:** Using $e^{-1} \approx 0.3678794412$ and $\ln 5 \approx 1.6094379124$,

$$
f'(1) = 2e^{2(1) - 3} + 5^1 \ln 5 = 2e^{-1} + 5\ln 5 \approx 2(0.3678794412) + 5(1.6094379124) \approx 0.7357588823 + 8.0471895622 = 8.7829484445.
$$

- **Forward difference quotient with $h = 0.001$ ($f(1) = e^{-1} + 5 \approx 5.3678794412$):**

$$
f(1.001) = e^{-0.998} + 5^{1.001}
\approx 0.3686159363 + 5.0080536688
= 5.3766696051
$$

$$
\frac{f(1.001) - f(1)}{0.001}
\approx \frac{5.3766696051 - 5.3678794412}{0.001}
\approx 8.7901639 \approx 8.7829.
$$

---

## Summary Table

| Term | Function Form | Mechanism Used | Derivative | Origin of Additional Factor |
|---|---|---|---|---|
| First term | $e^{2x - 3}$ | Chain Rule on $e^{u(x)}$ with $u(x) = 2x - 3$ | $2e^{2x - 3}$ | $u'(x) = 2$ is the rate of change of the inner exponent $2x - 3$ |
| Second term | $5^x = e^{(\ln 5)x}$ | Base conversion $5 = e^{\ln 5}$ + Chain Rule | $5^x \ln 5$ | $\ln 5$ converts base $5$ to base $e$ (and equals $\left.\frac{d}{dx}(5^x)\right|_{x=0}$) |
| Combined $f(x)$ | $e^{2x - 3} + 5^x$ | Sum Rule | $2e^{2x - 3} + 5^x \ln 5$ | Combines both exponential differentiation mechanisms |

---

## Final Answer

$$
\boxed{f'(x) = 2e^{2x - 3} + 5^x \ln 5}
$$

- **Derivative:** $f'(x) = 2e^{2x - 3} + 5^x \ln 5$.
- **Why $2$ appears in the first term:** By the Chain Rule, differentiating $e^{u(x)}$ multiplies $e^{u(x)}$ by the derivative of the inner exponent $u(x) = 2x - 3$, which is $u'(x) = 2$.
- **Why $\ln 5$ appears in the second term:** Rewriting $5^x$ in natural base $e$ as $e^{(\ln 5)x}$ introduces the constant factor $\ln 5$ in the exponent, which comes down upon differentiation (reflecting that $5 > e$ and $\left.\frac{d}{dx}(5^x)\right|_{x=0} = \ln 5$).