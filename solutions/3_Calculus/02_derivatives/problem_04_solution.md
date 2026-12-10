# Problem 4. A Quotient and Domain Control

## Given

Consider the rational function

$$
f(x) = \frac{x^2 + 1}{x - 1}.
$$

## Problem statement

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

---

## Step 1: Mechanism — The Quotient Rule and Domain Preservation

When differentiating a quotient of two differentiable functions $f(x) = \frac{u(x)}{v(x)}$ at points where $v(x) \neq 0$, apply the **Quotient Rule**:

$$
\frac{d}{dx}\left[\frac{u(x)}{v(x)}\right] = \frac{u'(x)v(x) - u(x)v'(x)}{[v(x)]^2}.
$$

Key structural properties of the Quotient Rule:

1. **Order of subtraction matters:** The minus sign follows from differentiating the reciprocal of the denominator. The Quotient Rule can be derived by writing $u(x)/v(x) = u(x)v(x)^{-1}$ and applying the Product Rule and Chain Rule. This produces $u'(x)v(x) - u(x)v'(x)$ in the numerator.
2. **Squaring the denominator:** The denominator $[v(x)]^2$ vanishes at the exact same points where $v(x) = 0$.
3. **Domain control:** A function cannot be differentiable at a point where it is not even defined. Therefore, any point $x = c$ excluded from the domain of $f$ due to division by zero must also be excluded from the domain of $f'$, even if algebraic simplification or formal substitution might otherwise seem possible.

---

## Step 2: Determine the Domain of $f(x)$

For the rational function $f(x) = \frac{x^2 + 1}{x - 1}$:
- The numerator $x^2 + 1$ is a polynomial defined for all $x \in \mathbb{R}$.
- The denominator $x - 1$ is defined for all $x \in \mathbb{R}$, but division requires $x - 1 \neq 0$, which means

$$
x \neq 1.
$$

Thus, the domain of $f$ is all real numbers except $1$:

$$
\boxed{D(f) = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, +\infty)}
$$

---

## Step 3: Compute and Simplify the Derivative $f'(x)$

Identify the numerator and denominator of $f(x) = \frac{x^2 + 1}{x - 1}$:

- **Numerator:** $u(x) = x^2 + 1$, with derivative $u'(x) = 2x$.
- **Denominator:** $v(x) = x - 1$, with derivative $v'(x) = 1$.

For all $x \neq 1$, apply the Quotient Rule $f'(x) = \frac{u'(x)v(x) - u(x)v'(x)}{[v(x)]^2}$:

$$
f'(x) = \frac{\frac{d}{dx}(x^2 + 1) \cdot (x - 1) - (x^2 + 1) \cdot \frac{d}{dx}(x - 1)}{(x - 1)^2}
$$

$$
f'(x) = \frac{2x(x - 1) - (x^2 + 1)(1)}{(x - 1)^2}
$$

Expand the terms in the numerator carefully:

$$
f'(x) = \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2}
$$

Combine like terms in the numerator ($2x^2 - x^2 = x^2$):

$$
\boxed{f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}, \qquad x \neq 1}
$$

*(Note: The quadratic numerator $x^2 - 2x - 1$ has discriminant $\Delta = (-2)^2 - 4(1)(-1) = 8 > 0$ and roots $x = 1 \pm \sqrt{2}$, neither of which equals $1$, so no factor $(x - 1)$ cancels between the numerator and denominator.)*

---

## Step 4: Explain Why the Restriction $x \neq 1$ Remains Important

1. **Undefined original function and derivative at $x = 1$:** At $x = 1$, both the original function $f(x) = \frac{x^2 + 1}{x - 1}$ (which evaluates to $\frac{2}{0}$) and the derivative $f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}$ (which evaluates to $\frac{-2}{0}$) involve division by zero. A function cannot have a tangent line or a derivative at a point outside its domain.
2. **Vertical asymptote at $x = 1$:** As $x \to 1^-$, $f(x) \to -\infty$, and as $x \to 1^+$, $f(x) \to +\infty$, so the line $x = 1$ is a vertical asymptote splitting the graph into two separate branches. Simultaneously, as $x \to 1$ from either side, $f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2} \to -\infty$, reflecting that the curve becomes infinitely steep near the asymptote.
3. **Interval-by-interval sign analysis:** Because $x = 1$ is excluded and $(x - 1)^2 > 0$ for all $x \neq 1$, the sign of $f'(x)$ is determined by $x^2 - 2x - 1 = (x - (1 - \sqrt{2}))(x - (1 + \sqrt{2}))$:
   - $f'(x) > 0$ on $(-\infty, 1 - \sqrt{2})$ and $(1 + \sqrt{2}, +\infty)$,
   - $f'(x) < 0$ on $(1 - \sqrt{2}, 1)$ and $(1, 1 + \sqrt{2})$.
   Keeping $x \neq 1$ explicit prevents treating $(1 - \sqrt{2}, 1 + \sqrt{2})$ as a single unbroken decreasing interval—in fact, the function tends to $-\infty$ from the left and $+\infty$ from the right of the vertical asymptote.

---

## Step 5: Numerical Sanity Check at $x_0 = 2$

At $x_0 = 2 \neq 1$:
- **Exact derivative:**

$$
f'(2) = \frac{2^2 - 2(2) - 1}{(2 - 1)^2} = \frac{4 - 4 - 1}{1^2} = -1.
$$

- **Forward difference quotient with $h = 0.001$ ($f(2) = \frac{2^2 + 1}{2 - 1} = 5$):**

$$
f(2.001) = \frac{(2.001)^2 + 1}{2.001 - 1} = \frac{5.004001}{1.001} \approx 4.999001998
$$

$$
\frac{f(2.001) - f(2)}{0.001} \approx \frac{4.999001998 - 5}{0.001} = -0.998002 \approx -1.
$$

---

## Summary Table

| Feature / Step | Expression / Calculation | Result |
|---|---|---|
| Domain of $f(x)$ | Denominator $x - 1 \neq 0$ | $D(f) = \mathbb{R} \setminus \{1\}$ |
| Quotient Rule setup | $\frac{(2x)(x - 1) - (x^2 + 1)(1)}{(x - 1)^2}$ | Unsimplified derivative for $x \neq 1$ |
| Simplified derivative $f'(x)$ | $\frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2}$ | $f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}$ |
| Domain of $f'(x)$ | Denominator $(x - 1)^2 \neq 0$ | $D(f') = \mathbb{R} \setminus \{1\} = D(f)$ |
| Role of $x \neq 1$ | Vertical asymptote at $x = 1$ | Prevents division by zero and splits $(1 - \sqrt{2}, 1 + \sqrt{2})$ into two separate branches |

---

## Final Answer

$$
\boxed{D(f) = \mathbb{R} \setminus \{1\}, \qquad f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2} \quad (x \neq 1)}
$$

- **Domain:** $D(f) = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, +\infty)$.
- **Simplified derivative:** $f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}$.
- **Why $x \neq 1$ remains important:** Neither $f(x)$ nor $f'(x)$ is defined at $x = 1$ (division by zero at a vertical asymptote), and keeping $x \neq 1$ explicit ensures that monotonicity and sign conclusions are applied separately on $(-\infty, 1)$ and $(1, +\infty)$ rather than across the discontinuity.