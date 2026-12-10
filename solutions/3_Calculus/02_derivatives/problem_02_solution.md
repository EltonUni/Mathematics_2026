# Problem 2. Powers, Roots, and the Domain

## Given

Consider the function

$$
f(x) = 2\sqrt{x} - \frac{3}{x^2} + x^{3/2}.
$$

## Problem statement

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

---

## Step 1: Mechanism — Rewriting Radicals and Reciprocals as Fractional/Negative Powers

To apply the general **Power Rule**:

For $x > 0$ and any real exponent $n$, $\frac{d}{dx}(x^n) = n x^{n-1}$.

All terms involving roots and fractions with $x$ in the denominator must first be converted into standard power form $c \cdot x^n$:

1. **Roots as fractional exponents:** For $x \ge 0$, $\sqrt{x} = x^{1/2}$ (and more generally $\sqrt[q]{x^p} = x^{p/q}$).
2. **Reciprocals as negative exponents:** For $x \neq 0$, $\frac{1}{x^k} = x^{-k}$.
3. **Domain tracking during differentiation:**
   - The domain of the original function $f(x)$ is the intersection of the domains of all its constituent terms.
   - When differentiating a fractional power $x^{p/q}$ with $0 < \frac{p}{q} < 1$ (such as $x^{1/2}$), the new exponent $\frac{p}{q} - 1$ becomes **negative** ($-\frac{1}{2}$), which pushes $x$ into the denominator and **excludes $x = 0$** from the domain of $f'(x)$ even when $x = 0$ belonged to the domain of $f(x)$.

---

## Step 2: Part 1 — Rewrite the Function Using Powers

Convert each term of $f(x) = 2\sqrt{x} - \frac{3}{x^2} + x^{3/2}$ into the form $c x^n$:

- **First term:** Using $\sqrt{x} = x^{1/2}$, we have $2\sqrt{x} = 2x^{1/2}$.
- **Second term:** Using $\frac{1}{x^2} = x^{-2}$, we have $-\frac{3}{x^2} = -3x^{-2}$.
- **Third term:** $x^{3/2}$ is already written in power form.

Combining all three terms gives:

$$
\boxed{f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}}
$$

---

## Step 3: Part 2 — Determine the Domain of $f(x)$

Examine the domain restrictions of each individual term in the original expression $f(x) = 2\sqrt{x} - \frac{3}{x^2} + x^{3/2}$:

1. **$2\sqrt{x} = 2x^{1/2}$:** Requires $x \ge 0$ (even root in $\mathbb{R}$).
2. **$-\frac{3}{x^2} = -3x^{-2}$:** Requires $x \neq 0$ (division by zero is undefined).
3. **$x^{3/2} = (\sqrt{x})^3$:** Requires $x \ge 0$.

Taking the intersection of these conditions ($x \ge 0$ and $x \neq 0$) removes $x = 0$, leaving strictly positive real numbers:

$$
\boxed{D(f) = (0, +\infty)}
$$

---

## Step 4: Part 3 — Compute the Derivative $f'(x)$

Differentiate $f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}$ term by term for $x > 0$ using linearity and the Power Rule $\frac{d}{dx}(x^n) = n x^{n-1}$:

$$
f'(x) = 2\frac{d}{dx}\left(x^{1/2}\right) - 3\frac{d}{dx}\left(x^{-2}\right) + \frac{d}{dx}\left(x^{3/2}\right)
$$

Compute each power derivative:
- $\frac{d}{dx}\left(x^{1/2}\right) = \frac{1}{2} x^{\frac{1}{2} - 1} = \frac{1}{2} x^{-1/2}$,
- $\frac{d}{dx}\left(x^{-2}\right) = (-2) x^{-2 - 1} = -2x^{-3}$,
- $\frac{d}{dx}\left(x^{3/2}\right) = \frac{3}{2} x^{\frac{3}{2} - 1} = \frac{3}{2} x^{1/2}$.

Substitute these back and simplify:

$$
f'(x) = 2\left(\frac{1}{2}x^{-1/2}\right) - 3\left(-2x^{-3}\right) + \frac{3}{2}x^{1/2}
$$

$$
f'(x) = x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2}
$$

Rewriting back in radical and fraction notation for clarity:

$$
\boxed{f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}}
$$

---

## Step 5: Part 4 — Compare the Domain of $f(x)$ with the Domain of $f'(x)$

Examine the domain restrictions of each term in $f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}$:

1. **$\frac{1}{\sqrt{x}} = x^{-1/2}$:** Requires $x > 0$ (both $\sqrt{x}$ defined and $\sqrt{x} \neq 0$).
2. **$\frac{6}{x^3} = 6x^{-3}$:** Requires $x \neq 0$.
3. **$\frac{3}{2}\sqrt{x} = \frac{3}{2}x^{1/2}$:** Requires $x \ge 0$.

The intersection of these conditions is again $x > 0$, so the domain of the derivative is:

$$
\boxed{D(f') = (0, +\infty)}
$$

### Comparison of $D(f)$ and $D(f')$

- **Identical domains ($D(f) = D(f') = (0, +\infty)$):** Here, the domain of the derivative is **the exact same** as the domain of the original function.
- **Why the domains match in this problem:** The isolated term $2\sqrt{x}$ has domain $[0, +\infty)$, but its derivative $1/\sqrt{x}$ is defined only for $x > 0$. The graph of this isolated term has a vertical tangent at the origin. However, the term $-3/x^2$ already excludes $x = 0$ from the domain of the complete function $f$. Therefore, differentiation introduces no additional restriction on its original domain.

---

## Step 6: Numerical Sanity Check at $x_0 = 1$

At $x_0 = 1 \in (0, +\infty)$:
- **Exact derivative:**

$$
f'(1) = \frac{1}{\sqrt{1}} + \frac{6}{1^3} + \frac{3}{2}\sqrt{1} = 1 + 6 + 1.5 = 8.5.
$$

- **Forward difference quotient with $h = 0.001$ ($f(1) = 2 - 3 + 1 = 0$):**

$$
f(1.001) = 2\sqrt{1.001} - \frac{3}{(1.001)^2} + (1.001)^{3/2} \approx 2.00099975 - 2.99400899 + 1.00150037 = 0.00849113
$$

$$
\frac{f(1.001) - f(1)}{0.001} \approx \frac{0.00849113 - 0}{0.001} \approx 8.4911 \approx 8.5.
$$

---

## Summary Table

| Task | Expression / Condition | Result |
|---|---|---|
| 1. Power form of $f(x)$ | Convert $\sqrt{x} = x^{1/2}$ and $\frac{1}{x^2} = x^{-2}$ | $f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}$ |
| 2. Domain of $f(x)$ | $x \ge 0$ (from $\sqrt{x}, x^{3/2}$) and $x \neq 0$ (from $\frac{3}{x^2}$) | $D(f) = (0, +\infty)$ |
| 3. Derivative $f'(x)$ | Differentiate term by term via Power Rule | $f'(x) = x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}$ |
| 4. Domain comparison | $x > 0$ (from $\frac{1}{\sqrt{x}}$), $x \neq 0$ (from $\frac{6}{x^3}$), $x \ge 0$ (from $\sqrt{x}$) | $D(f') = (0, +\infty) = D(f)$ (identical) |

---

## Final Answer

1. **Power form:**

$$
\boxed{f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}}
$$

2. **Domain of $f$:**

$$
\boxed{D(f) = (0, +\infty)}
$$

3. **Derivative:**

$$
\boxed{f'(x) = x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}}
$$

4. **Domain comparison:** Both the function and its derivative have the exact same domain, $D(f) = D(f') = (0, +\infty)$, because $x = 0$ was already excluded from $D(f)$ by the $-\frac{3}{x^2}$ term before differentiating $2\sqrt{x}$.