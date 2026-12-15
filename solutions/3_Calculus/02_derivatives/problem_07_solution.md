# Problem 7. A Trigonometric Composition

## Given

Consider the composite trigonometric function defined on $\mathbb{R}$ by

$$
f(x) = \sin(x^2 + 1).
$$

## Problem statement

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

---

## Step 1: Mechanism — The Chain Rule for a Trigonometric Composition

When differentiating a composite function $f(x) = g(u(x))$ where the outer layer is a trigonometric function $g(u) = \sin u$ (with $u$ in radians) and the inner layer is a differentiable function $u = u(x)$, apply the **Chain Rule**:

$$
\frac{d}{dx}[g(u(x))] = g'(u(x)) \cdot u'(x).
$$

Using the standard derivative $\frac{d}{du}(\sin u) = \cos u$, this specializes to:

$$
\frac{d}{dx}[\sin(u(x))] = \cos(u(x)) \cdot u'(x).
$$

- The outer derivative $\cos(u(x))$ keeps the original argument $u(x)$ unchanged inside the cosine function.
- Multiplying by $u'(x)$ accounts for the rate at which the inner argument $u(x)$ varies with $x$.

---

## Step 2: Explicitly Identify the Outer Function, Inner Function, and Inner Derivative

Decompose $f(x) = \sin(x^2 + 1)$ into two sequential layers:

$$
x \longmapsto u = x^2 + 1 \longmapsto y = \sin u.
$$

1. **Outer function:**

$$
g(u) = \sin u
$$

   with derivative $g'(u) = \cos u$, so $g'(u(x)) = \cos(x^2 + 1)$.

2. **Inner function:**

$$
u(x) = x^2 + 1
$$

3. **Derivative of the inner function:** Differentiating $u(x) = x^2 + 1$ term by term via the Power Rule gives

$$
u'(x) = \frac{d}{dx}(x^2 + 1) = 2x + 0 = 2x.
$$

---

## Step 3: Compute the Derivative $f'(x)$

Combine the outer derivative and the inner derivative according to the Chain Rule $f'(x) = g'(u(x)) \cdot u'(x)$:

$$
f'(x) = \cos(x^2 + 1) \cdot (2x)
$$

Writing the algebraic factor $2x$ in front of the trigonometric function for standard mathematical clarity:

$$
\boxed{f'(x) = 2x\cos(x^2 + 1)}
$$

---

## Step 4: Determine the Sign of $f'(0)$

Substitute $x = 0$ into $f'(x) = 2x\cos(x^2 + 1)$:

$$
f'(0) = 2(0)\cos(0^2 + 1) = 0 \cdot \cos(1) = 0.
$$

- **Sign of $f'(0)$:** Since $f'(0) = 0$, the value is **zero (neither positive nor negative)**.
- **Geometric and local sign interpretation:**
  - At $x = 0$, the tangent line to the graph of $f$ at $(0, \sin 1)$ is **horizontal** ($m_{\text{tan}} = 0$).
  - Because $1\text{ rad} \approx 57.3^\circ \in (0, \frac{\pi}{2})$, we have $\cos(1) \approx 0.5403 > 0$, and by continuity $\cos(x^2 + 1) > 0$ for all $x$ sufficiently close to $0$ (specifically for $\lvert x \rvert < \sqrt{\frac{\pi}{2} - 1} \approx 0.7555$).
  - Consequently, near $x = 0$, the sign of $f'(x) = 2x\cos(x^2 + 1)$ matches the sign of $2x$: $f'(x) < 0$ for $x < 0$ and $f'(x) > 0$ for $x > 0$, so $f$ attains a local minimum at $x = 0$.

---

## Step 5: Numerical Sanity Check Around $x_0 = 0$ (in Radians)

Using a small step $h = 0.001$ around $x_0 = 0$ (where $f(0) = \sin(1) \approx 0.8414709848$) confirms $f'(0) = 0$:

- **Forward difference quotient ($h = 0.001$):**

$$
f(0.001) = \sin\left((0.001)^2 + 1\right) = \sin(1.000001) \approx 0.8414715251
$$

$$
\frac{f(0.001) - f(0)}{0.001} \approx \frac{0.8414715251 - 0.8414709848}{0.001} = 0.0005403 \approx 0.
$$

- **Backward difference quotient ($h = -0.001$):** Since $f(-x) = \sin((-x)^2 + 1) = \sin(x^2 + 1) = f(x)$ (an even function), $f(-0.001) = f(0.001)$, giving

$$
\frac{f(-0.001) - f(0)}{-0.001} \approx -0.0005403 \approx 0.
$$

---

## Summary Table

| Component / Quantity | Expression / Calculation | Result |
|---|---|---|
| Outer function $g(u)$ | $\sin u$ | Derivative: $g'(u) = \cos u \implies g'(u(x)) = \cos(x^2 + 1)$ |
| Inner function $u(x)$ | $x^2 + 1$ | Derivative: $u'(x) = 2x$ |
| Composite derivative $f'(x)$ | $g'(u(x)) \cdot u'(x) = \cos(x^2 + 1) \cdot 2x$ | $f'(x) = 2x\cos(x^2 + 1)$ |
| Derivative at $x = 0$ | $2(0)\cos(0^2 + 1) = 0 \cdot \cos(1)$ | $f'(0) = 0$ |
| Sign of $f'(0)$ | $0$ is neither $> 0$ nor $< 0$ | Zero (horizontal tangent at $(0, \sin 1)$) |

---

## Final Answer

$$
\boxed{f'(x) = 2x\cos(x^2 + 1), \qquad f'(0) = 0}
$$

- **Outer function:** $g(u) = \sin u$ (with $g'(u) = \cos u$).
- **Inner function:** $u(x) = x^2 + 1$.
- **Derivative of the inner function:** $u'(x) = 2x$.
- **Derivative of $f(x)$:** $f'(x) = 2x\cos(x^2 + 1)$.
- **Sign of $f'(0)$:** $f'(0) = 0$, so it is **zero (neither positive nor negative)**, indicating a horizontal tangent line at $x = 0$.