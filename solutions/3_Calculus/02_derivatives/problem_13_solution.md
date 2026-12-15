# Problem 13. A Multi-Layer Composition

## Given

Consider the three-layer composite function defined on $\mathbb{R}$ by

$$
f(x) = e^{\sin(x^2)}.
$$

## Problem statement

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

---

## Step 1: Write Out the Layers of the Composition

The function $f(x) = e^{\sin(x^2)}$ is constructed by feeding the input $x$ through three sequential transformations:

$$
x \longrightarrow u = x^2 \longrightarrow v = \sin(x^2) \longrightarrow y = e^{\sin(x^2)}.
$$

Explicitly naming each intermediate variable and function:
1. **Innermost layer ($u$ as a function of $x$):** $u(x) = x^2$.
2. **Middle layer ($v$ as a function of $u$):** $v(u) = \sin u = \sin(x^2)$.
3. **Outermost layer ($y$ as a function of $v$):** $y(v) = e^v = e^{\sin(x^2)}$.

---

## Step 2: Explain Why Differentiation Moves Through the Layers in Reverse Order

In the forward direction (evaluation), $x$ is processed from **inside to outside**:

$$
x \longrightarrow u = x^2 \longrightarrow v = \sin(u) \longrightarrow y = e^v.
$$

When computing the derivative $\frac{dy}{dx}$, we apply the **Chain Rule** iteratively from **outside to inside**—the exact reverse order:

$$
\frac{dy}{dx} = \frac{dy}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx} = y'(v(u(x))) \cdot v'(u(x)) \cdot u'(x).
$$

There are two complementary reasons why differentiation reverses the evaluation order:

1. **Structural (outside-in peeling of functions):** At the top level, $f(x)$ is an exponential expression $e^{v(x)}$. First, differentiate the outer function with respect to $v$:

$$
\frac{dy}{dv} = e^v.
$$

   Then apply the Chain Rule to differentiate with respect to $x$:

$$
\frac{dy}{dx} = \frac{dy}{dv}\cdot\frac{dv}{dx}
= e^{v(x)}\cdot\frac{dv}{dx}.
$$

   That leaves $\frac{d}{dx}[\sin(x^2)]$ as a sub-problem, whose outermost operation is the sine function, and finally leaves $\frac{d}{dx}(x^2)$ as the innermost sub-problem.
2. **Causal propagation of small changes (Leibniz rate-of-change chain):** A small change $\Delta x$ first causes a change $\Delta u \approx \frac{du}{dx}\Delta x$, which then causes $\Delta v \approx \frac{dv}{du}\Delta u$, which finally produces the output change $\Delta y \approx \frac{dy}{dv}\Delta v$. Substituting backward from the final output $y$ down to the original input $x$ multiplies the sensitivity factors in reverse order:

$$
\Delta y \approx \frac{dy}{dv}\Delta v \approx \frac{dy}{dv}\left(\frac{dv}{du}\Delta u\right) \approx \frac{dy}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}\,\Delta x.
$$

---

## Step 3: Compute the Derivative $f'(x)$ Step-by-Step

Differentiate each layer with respect to its own input variable:

1. **Outermost layer ($y = e^v$ with $v = \sin(x^2)$):**

$$
\frac{dy}{dv} = e^v = e^{\sin(x^2)}.
$$

2. **Middle layer ($v = \sin u$ with $u = x^2$):**

$$
\frac{dv}{du} = \cos u = \cos(x^2).
$$

3. **Innermost layer ($u = x^2$):**

$$
\frac{du}{dx} = 2x.
$$

Now multiply the three derivatives together according to the multi-layer Chain Rule:

$$
f'(x) = \frac{dy}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx} = e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x
$$

Arrange the factors in standard mathematical order (algebraic factor, trigonometric factor, exponential factor):

$$
\boxed{f'(x) = 2x\cos(x^2)e^{\sin(x^2)}}
$$

---

## Step 4: Numerical Sanity Check at $x_0 = 1$ (in Radians)

At $x_0 = 1$:

- **Exact derivative:** Using $\sin(1) \approx 0.8414709848$, $\cos(1) \approx 0.5403023059$, and $e^{\sin(1)} \approx 2.3197768247$:

$$
f'(1) = 2(1)\cos(1^2)e^{\sin(1^2)}
$$

$$
\approx 2(0.5403023059)(2.3197768247)
\approx 2.5067615350.
$$

- **Forward difference quotient with $h = 0.001$ ($f(1) = e^{\sin(1)} \approx 2.3197768247$):**

$$
f(1.001) = e^{\sin((1.001)^2)}
= e^{\sin(1.002001)}
$$

$$
\approx e^{0.8425504444}
\approx 2.3222822820
$$

$$
\frac{f(1.001) - f(1)}{0.001}
\approx \frac{2.3222822820 - 2.3197768247}{0.001}
\approx 2.5054573.
$$

The forward difference quotient is close to the exact derivative. The remaining difference is expected because $h = 0.001$ is small but not zero.

---

## Summary Table

| Order in Evaluation | Order in Differentiation | Layer Mapping | Layer Derivative | Evaluated at $x$ |
|---|---|---|---|---|
| 1st (innermost) | 3rd (last) | $u(x) = x^2$ | $\frac{du}{dx} = 2x$ | $2x$ |
| 2nd (middle) | 2nd (middle) | $v(u) = \sin u$ | $\frac{dv}{du} = \cos u$ | $\cos(x^2)$ |
| 3rd (outermost) | 1st (first) | $y(v) = e^v$ | $\frac{dy}{dv} = e^v$ | $e^{\sin(x^2)}$ |
| **Combined result** | **Product $\frac{dy}{dv}\cdot\frac{dv}{du}\cdot\frac{du}{dx}$** | $f(x) = e^{\sin(x^2)}$ | — | $2x\cos(x^2)e^{\sin(x^2)}$ |

---

## Final Answer

- **Composition layers (forward order):**

$$
x \longrightarrow x^2 \longrightarrow \sin(x^2) \longrightarrow e^{\sin(x^2)}
$$

- **Why differentiation moves in reverse order:** Differentiation works from the outside in ($y \to v \to u \to x$) because the outermost operation ($e^{(\cdot)}$) governs the entire expression first, peeling away one layer at a time via $\frac{dy}{dx} = \frac{dy}{dv}\cdot\frac{dv}{du}\cdot\frac{du}{dx}$ as changes propagate back from the output $y$ to the input $x$.

- **Derivative:**

$$
\boxed{f'(x) = 2x\cos(x^2)e^{\sin(x^2)}}
$$