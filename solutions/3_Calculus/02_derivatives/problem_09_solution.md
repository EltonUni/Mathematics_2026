# Problem 9. A Logarithm and the Chain Rule

## Given

Consider the composite logarithmic function

$$
f(x) = \ln(x^2 + 1).
$$

Because $x^2 + 1 \ge 1 > 0$ for every real number $x$, the function $f(x)$ is defined and differentiable on all of $\mathbb{R}$.

## Problem statement

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

---

## Step 1: Mechanism — Differentiating $\ln(u(x))$ via the Chain Rule

When differentiating a composite natural logarithm $f(x) = \ln(u(x))$ on the domain where $u(x) > 0$, combine the standard derivative $\frac{d}{du}(\ln u) = \frac{1}{u}$ with the **Chain Rule**:

$$
\frac{d}{dx}[\ln(u(x))] = \frac{1}{u(x)} \cdot u'(x) = \frac{u'(x)}{u(x)}.
$$

Key properties for sign and monotonicity analysis:
- Because $u(x) > 0$ on the entire domain of $\ln(u(x))$, the denominator $u(x)$ is **strictly positive**.
- Consequently, the sign of the derivative $\frac{u'(x)}{u(x)}$ is determined solely by the sign of the numerator $u'(x)$:
  - $f'(x) < 0 \iff u'(x) < 0$ ($f$ is decreasing),
  - $f'(x) = 0 \iff u'(x) = 0$ (horizontal tangent / critical point),
  - $f'(x) > 0 \iff u'(x) > 0$ ($f$ is increasing).

---

## Step 2: Compute the Derivative $f'(x)$

Decompose $f(x) = \ln(x^2 + 1)$ into its outer and inner layers:
- **Outer function:** $g(u) = \ln u$, with derivative $g'(u) = \frac{1}{u}$.
- **Inner function:** $u(x) = x^2 + 1$, with derivative $u'(x) = 2x$.

Apply the Chain Rule $f'(x) = g'(u(x)) \cdot u'(x)$:

$$
f'(x) = \frac{1}{x^2 + 1} \cdot \frac{d}{dx}(x^2 + 1)
$$

$$
f'(x) = \frac{1}{x^2 + 1} \cdot (2x)
$$

Simplify into a single fraction:

$$
\boxed{f'(x) = \frac{2x}{x^2 + 1}}
$$

---

## Step 3: Determine the Sign of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$

Observe the denominator of $f'(x) = \frac{2x}{x^2 + 1}$:
- For every $x \in \mathbb{R}$, $x^2 \ge 0$, which implies $x^2 + 1 \ge 1 > 0$.
- Since the denominator $x^2 + 1$ is strictly positive everywhere, the sign of $f'(x)$ is identical to the sign of the numerator $2x$:

1. **For $x < 0$:**
   - The numerator satisfies $2x < 0$, while $x^2 + 1 > 0$.
   - Therefore, $f'(x) = \frac{2x}{x^2 + 1} < 0$ (**strictly negative**).
2. **For $x = 0$:**
   - Substituting $x = 0$ gives $f'(0) = \frac{2(0)}{0^2 + 1} = \frac{0}{1} = 0$.
   - Therefore, $f'(0) = 0$ (**zero**, neither positive nor negative).
3. **For $x > 0$:**
   - The numerator satisfies $2x > 0$, while $x^2 + 1 > 0$.
   - Therefore, $f'(x) = \frac{2x}{x^2 + 1} > 0$ (**strictly positive**).

---

## Step 4: Qualitative Behavior of $f(x) = \ln(x^2 + 1)$ Around Zero

Combining the derivative sign analysis with the properties of $f(x) = \ln(x^2 + 1)$ gives a complete picture of the graph near $x = 0$:

1. **Global and local minimum at $(0, 0)$:**
   - At $x = 0$, $f(0) = \ln(0^2 + 1) = \ln(1) = 0$, and $f'(0) = 0$, so the graph passes through the origin $(0, 0)$ with a **horizontal tangent line** ($y = 0$).
   - Because $f'(x) < 0$ for all $x < 0$, the function is **strictly decreasing** as $x$ approaches $0$ from the left.
   - Because $f'(x) > 0$ for all $x > 0$, the function is **strictly increasing** as $x$ moves away from $0$ to the right.
   - By the First Derivative Test (and because $x^2 + 1 \ge 1 \implies \ln(x^2 + 1) \ge 0$ for all $x \in \mathbb{R}$), $f$ attains its **strict global minimum** $f(0) = 0$ at $x = 0$.
2. **Smooth U-shaped bowl (parabolic approximation near zero):**
   - For small $\lvert x \rvert$, $\ln(x^2 + 1) \approx x^2$, so the graph is smooth, symmetric about the $y$-axis ($f(-x) = \ln((-x)^2 + 1) = f(x)$, an even function), and opens upward like a gentle U-shaped bowl around $(0, 0)$ before bending concave down further out (at the inflection points $x = \pm 1$).

---

## Step 5: Numerical Sanity Check Around $x_0 = 0$

Evaluating $f'(x) = \frac{2x}{x^2 + 1}$ and forward difference quotients $\frac{f(x_0 + h) - f(x_0)}{h}$ ($h = 0.001$) at $x_0 = -1, 0, 1$ confirms the sign pattern:

- **At $x_0 = -1$ ($f(-1) = \ln 2 \approx 0.6931471806$):**
  - Exact derivative: $f'(-1) = \frac{2(-1)}{(-1)^2 + 1} = \frac{-2}{2} = -1 < 0$.
  - Forward difference quotient ($h = 0.001$):

$$
\frac{f(-0.999) - f(-1)}{0.001}
= \frac{\ln(1.998001) - \ln(2)}{0.001}
\approx \frac{0.6921471807 - 0.6931471806}{0.001}
\approx -0.9999998332 \approx -1.
$$

- **At $x_0 = 0$ ($f(0) = 0$):**
  - Exact derivative: $f'(0) = 0$.
  - Forward difference quotient ($h = 0.001$):

$$
\frac{f(0.001) - f(0)}{0.001}
= \frac{\ln(1.000001)}{0.001}
\approx \frac{0.0000009999995}{0.001}
\approx 0.0009999995 \approx 0.
$$

- **At $x_0 = 1$ ($f(1) = \ln 2 \approx 0.6931471806$):**
  - Exact derivative: $f'(1) = \frac{2(1)}{1^2 + 1} = \frac{2}{2} = 1 > 0$.
  - Forward difference quotient ($h = 0.001$):

$$
\frac{f(1.001) - f(1)}{0.001}
= \frac{\ln(2.002001) - \ln(2)}{0.001}
\approx \frac{0.6941471804 - 0.6931471806}{0.001}
\approx 0.9999998335 \approx 1.
$$

---

## Summary Table

| Region / Point | Sign of Numerator $2x$ | Sign of Denominator $x^2 + 1$ | Sign of $f'(x) = \frac{2x}{x^2 + 1}$ | Qualitative Behavior of $f(x) = \ln(x^2 + 1)$ |
|---|---|---|---|---|
| $x < 0$ | Negative ($< 0$) | Positive ($\ge 1 > 0$) | Negative ($f'(x) < 0$) | Strictly decreasing toward $(0, 0)$ |
| $x = 0$ | Zero ($= 0$) | Positive ($= 1 > 0$) | Zero ($f'(0) = 0$) | Horizontal tangent at $(0, 0)$; strict global minimum |
| $x > 0$ | Positive ($> 0$) | Positive ($\ge 1 > 0$) | Positive ($f'(x) > 0$) | Strictly increasing away from $(0, 0)$ |

---

## Final Answer

$$
\boxed{f'(x) = \frac{2x}{x^2 + 1}}
$$

- **Derivative:** $f'(x) = \frac{2x}{x^2 + 1}$.
- **Sign of $f'(x)$:**
  - $f'(x) < 0$ (negative) for $x < 0$,
  - $f'(0) = 0$ (zero) at $x = 0$,
  - $f'(x) > 0$ (positive) for $x > 0$.
- **Qualitative behavior around zero:** The graph is symmetric about the $y$-axis ($f(-x) = f(x)$), decreases smoothly as $x \to 0^-$, flattens to a horizontal tangent at the origin $(0, 0)$ where it attains a strict global minimum, and increases smoothly for $x > 0$.