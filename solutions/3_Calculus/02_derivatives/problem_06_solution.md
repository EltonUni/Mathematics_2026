# Problem 6. Product Rule and Trigonometry

## Given

Consider the function defined on $\mathbb{R}$ by

$$
f(x) = x\sin x + \cos x.
$$

## Problem statement

For

$$
f(x)=x\sin x+\cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

---

## Step 1: Mechanism — Combining the Sum Rule, Product Rule, and Trigonometric Derivatives

To differentiate $f(x) = x\sin x + \cos x$ (where $x$ is measured in radians), apply three standard differentiation rules:

1. **Sum Rule:** Differentiate the two additive terms $x\sin x$ and $\cos x$ separately:

$$
\frac{d}{dx}[x\sin x + \cos x] = \frac{d}{dx}(x\sin x) + \frac{d}{dx}(\cos x).
$$

2. **Product Rule (for $u(x)v(x) = x\sin x$):** Because both factors $x$ and $\sin x$ depend on $x$, apply

$$
\frac{d}{dx}[u(x)v(x)] = u'(x)v(x) + u(x)v'(x).
$$

3. **Basic Trigonometric Derivatives (in radians):**

$$
\frac{d}{dx}(\sin x) = \cos x, \qquad \frac{d}{dx}(\cos x) = -\sin x.
$$

---

## Step 2: Compute and Simplify the Derivative $f'(x)$

Apply the Sum Rule to $f(x) = x\sin x + \cos x$:

$$
f'(x) = \frac{d}{dx}(x\sin x) + \frac{d}{dx}(\cos x)
$$

For the first term $x\sin x$, set $u(x) = x$ (so $u'(x) = 1$) and $v(x) = \sin x$ (so $v'(x) = \cos x$). Applying the Product Rule gives:

$$
\frac{d}{dx}(x\sin x) = (1)\sin x + x(\cos x) = \sin x + x\cos x.
$$

For the second term $\cos x$, use $\frac{d}{dx}(\cos x) = -\sin x$.

Combine both results:

$$
f'(x) = (\sin x + x\cos x) + (-\sin x)
$$

Notice that $\sin x$ and $-\sin x$ cancel each other out identically for all $x \in \mathbb{R}$:

$$
\boxed{f'(x) = x\cos x}
$$

---

## Step 3: Compute $f'(0)$ and Interpret the Direction of the Tangent Line

### 1. Value of $f'(0)$

Substitute $x = 0$ into the simplified derivative $f'(x) = x\cos x$:

$$
f'(0) = 0 \cdot \cos(0) = 0 \cdot 1 = 0.
$$

Thus:

$$
\boxed{f'(0) = 0}
$$

### 2. Geometric Interpretation of the Tangent Line at $x = 0$

- **Point of tangency:** At $x = 0$, the function value is

$$
f(0) = 0 \cdot \sin(0) + \cos(0) = 0 + 1 = 1,
$$

  so the point on the graph is $(0, 1)$.
- **Direction and equation of the tangent line:** Because $f'(0) = 0$, the tangent line at $(0, 1)$ has **zero slope** ($m_{\text{tan}} = 0$). Geometrically, the tangent line is **horizontal** (parallel to the $x$-axis), with equation

$$
y = 1.
$$

- **Local behavior around $x = 0$:** For small $x \neq 0$, $\cos x > 0$, so $f'(x) = x\cos x < 0$ for $x \in (-\frac{\pi}{2}, 0)$ and $f'(x) > 0$ for $x \in (0, \frac{\pi}{2})$. Thus the graph flattens out horizontally at $(0, 1)$, where $f$ attains a local minimum.

---

## Step 4: Numerical Sanity Check Around $x_0 = 0$ (in Radians)

Using a small step $h = 0.001$ around $x_0 = 0$ (where $f(0) = 1$) confirms $f'(0) = 0$:

- **Forward difference quotient ($h = 0.001$):**

$$
f(0.001) = 0.001\sin(0.001) + \cos(0.001) \approx 0.000001000000 + 0.999999500000 = 1.000000500000
$$

$$
\frac{f(0.001) - f(0)}{0.001} \approx \frac{1.000000500000 - 1}{0.001} = 0.0005 \approx 0.
$$

- **Backward difference quotient ($h = -0.001$):** Since $f(-x) = (-x)\sin(-x) + \cos(-x) = x\sin x + \cos x = f(x)$ (an even function), $f(-0.001) = f(0.001)$, so

$$
\frac{f(-0.001) - f(0)}{-0.001} \approx \frac{0.000000500000}{-0.001} = -0.0005 \approx 0.
$$

Both one-sided difference quotients converge symmetrically to $0$.

---

## Summary Table

| Step / Quantity | Expression / Method | Calculation | Result |
|---|---|---|---|
| Derivative of $x\sin x$ | Product Rule: $(x)'\sin x + x(\sin x)'$ | $1 \cdot \sin x + x\cos x$ | $\sin x + x\cos x$ |
| Derivative of $\cos x$ | Basic trigonometric derivative | $-\sin x$ | $-\sin x$ |
| Simplified $f'(x)$ | $(\sin x + x\cos x) - \sin x$ | $\sin x$ cancels $-\sin x$ | $f'(x) = x\cos x$ |
| Derivative at $x = 0$ | Substitute $x = 0$ into $f'(x)$ | $0 \cdot \cos(0) = 0 \cdot 1$ | $f'(0) = 0$ |
| Tangent line at $(0, 1)$ | Slope $m = f'(0) = 0$ | $y - 1 = 0(x - 0)$ | Horizontal line $y = 1$ |

---

## Final Answer

$$
\boxed{f'(x) = x\cos x, \qquad f'(0) = 0}
$$

- **Simplified derivative:** $f'(x) = x\cos x$.
- **Value at $x = 0$:** $f'(0) = 0$.
- **Direction of the tangent line:** Since $f'(0) = 0$, the tangent line to the graph at $(0, 1)$ has slope $0$ and is **horizontal** (parallel to the $x$-axis, given by $y = 1$).