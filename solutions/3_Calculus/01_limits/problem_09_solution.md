# Exercise 9. One-Sided Limits and an Asymptote

## Given

Consider the rational function

$$f(x) = \frac{1}{x - 2}, \qquad x \neq 2.$$

## Problem statement

Analyze the left-hand and right-hand limits of

$$f(x)=\frac1{x-2}$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

---

## Step 1: Mechanism — Infinite One-Sided Limits and Vertical Asymptotes

When evaluating $\lim_{x\to c} \frac{N(x)}{D(x)}$ where $N(c) \neq 0$ and $D(c) = 0$, the denominator approaches $0$ while the numerator approaches a nonzero constant, causing the magnitude $\left\lvert \frac{N(x)}{D(x)} \right\rvert$ to grow without bound.

To determine the exact behavior as $x \to c$:

1. **Check the sign of the denominator on each side of $c$:**
   - **Left-hand limit ($x \to c^-$):** Consider $x < c$ arbitrarily close to $c$, and determine whether $D(x) \to 0^+$ (approaching $0$ through positive values) or $D(x) \to 0^-$ (approaching $0$ through negative values).
   - **Right-hand limit ($x \to c^+$):** Consider $x > c$ arbitrarily close to $c$, and determine the sign of $D(x)$ as it approaches $0$.
2. **Determine the sign of the infinite limit:** Dividing a positive constant by $0^+$ yields $+\infty$, whereas dividing a positive constant by $0^-$ yields $-\infty$.
3. **Two-sided limit criterion & vertical asymptote:** A finite two-sided limit $\lim_{x\to c} f(x) = L$ exists **if and only if** both one-sided limits exist as finite real numbers and are equal ($\lim_{x\to c^-} f(x) = \lim_{x\to c^+} f(x) = L$). Whenever at least one of the one-sided limits is $+\infty$ or $-\infty$, the line $x = c$ is a **vertical asymptote** of the graph $y = f(x)$.

---

## Step 2: Analyze the Left-Hand and Right-Hand Limits as $x \to 2$

### 1. Left-Hand Limit ($x \to 2^-$)

When $x$ approaches $2$ from the left, we have $x < 2$, which implies

$$x - 2 < 0.$$

As $x \to 2^-$, the denominator $x - 2$ approaches $0$ through **negative** values ($x - 2 \to 0^-$), while the numerator remains constant at $1 > 0$:

- The ratio $\frac{1}{x - 2}$ is strictly negative for all $x < 2$.
- For any arbitrarily large negative threshold $-M$ (with $M > 0$), choosing $2 - \frac{1}{M} < x < 2$ gives $-\frac{1}{M} < x - 2 < 0$, so

$$\frac{1}{x - 2} < -M.$$

Therefore, $f(x)$ decreases without bound:

$$\boxed{\lim_{x\to 2^-} \frac{1}{x - 2} = -\infty}$$

### 2. Right-Hand Limit ($x \to 2^+$)

When $x$ approaches $2$ from the right, we have $x > 2$, which implies

$$x - 2 > 0.$$

As $x \to 2^+$, the denominator $x - 2$ approaches $0$ through **positive** values ($x - 2 \to 0^+$), while the numerator remains constant at $1 > 0$:

- The ratio $\frac{1}{x - 2}$ is strictly positive for all $x > 2$.
- For any arbitrarily large positive threshold $M > 0$, choosing $2 < x < 2 + \frac{1}{M}$ gives $0 < x - 2 < \frac{1}{M}$, so

$$\frac{1}{x - 2} > M.$$

Therefore, $f(x)$ increases without bound:

$$\boxed{\lim_{x\to 2^+} \frac{1}{x - 2} = +\infty}$$

### 3. Does the Two-Sided Limit Exist?

**No — the two-sided limit $\lim_{x\to 2} \frac{1}{x - 2}$ does not exist**, for two reinforcing reasons:

1. **Unbounded divergence (not a finite real number):** Neither one-sided limit approaches a finite real number; the function grows without bound in magnitude near $x = 2$.
2. **Opposite directions on the two sides:** Even in the extended real number system, the left-hand limit is $-\infty$ while the right-hand limit is $+\infty$ ($-\infty \neq +\infty$), so the two branches separate in opposite vertical directions.

---

## Step 3: Numerical Sanity Check Around $x = 2$

Evaluating $f(x) = \frac{1}{x - 2}$ at points close to $2$ on both sides illustrates the opposite unbounded behavior:

- **Approaching from the left ($x \to 2^-$):**
  - $f(1.9) = \frac{1}{1.9 - 2} = \frac{1}{-0.1} = -10$.
  - $f(1.99) = \frac{1}{1.99 - 2} = \frac{1}{-0.01} = -100$.
  - $f(1.999) = \frac{1}{1.999 - 2} = \frac{1}{-0.001} = -1\,000$.
- **Approaching from the right ($x \to 2^+$):**
  - $f(2.1) = \frac{1}{2.1 - 2} = \frac{1}{0.1} = +10$.
  - $f(2.01) = \frac{1}{2.01 - 2} = \frac{1}{0.01} = +100$.
  - $f(2.001) = \frac{1}{2.001 - 2} = \frac{1}{0.001} = +1\,000$.

---

## Step 4: Graph Sketch and Geometric Interpretation

### Identifying the Vertical Asymptote

Because $\lim_{x\to 2^-} f(x) = -\infty$ and $\lim_{x\to 2^+} f(x) = +\infty$, the vertical line

$$\boxed{x = 2}$$

is the **vertical asymptote** of $f(x) = \frac{1}{x - 2}$. (In addition, $\lim_{x\to\pm\infty} \frac{1}{x - 2} = 0$, so $y = 0$ is its horizontal asymptote.)

### Qualitative Sketch of $f(x) = \frac{1}{x - 2}$

The graph is the standard rectangular hyperbola $y = \frac{1}{x}$ shifted $2$ units to the right:

```text
                       y
                       ^
                       |   :
                       |   : |  <-- right branch rises to +infinity as x -> 2+
                       |   : |
                       |   : |
                       |   :  \
                       |   :   '.
                       |   :     ' - . _
         --------------+---+------------ ' - . _ -------> x
                    0  |  x=2                    ' - . _  (horizontal asymptote y = 0)
            _ . - '    |   :
        _ . '          |   :
      .'               |   :
     /                 |   :
    |                  |   :
    |                  |   :  <-- left branch drops to -infinity as x -> 2-
    |                  |   :
                       |   :
                   vertical asymptote
                        x = 2
```

### Geometric Interpretation

- **To the left of $x = 2$ ($x < 2$):** The curve lies entirely below the $x$-axis ($y < 0$). As $x$ moves closer to $2$ from the left, the curve plunges steeply downward, getting arbitrarily close to the dashed vertical line $x = 2$ without ever touching or crossing it ($\lim_{x\to 2^-} f(x) = -\infty$).
- **To the right of $x = 2$ ($x > 2$):** The curve lies entirely above the $x$-axis ($y > 0$). As $x$ approaches $2$ from the right, the curve shoots steeply upward along the right side of the line $x = 2$ ($\lim_{x\to 2^+} f(x) = +\infty$).
- **At $x = 2$:** The function is undefined, and the vertical line $x = 2$ splits the graph into two disconnected branches heading in opposite vertical directions.

---

## Summary Table

| Quantity / Feature | Expression / Condition | Behavior as $x \to 2$ | Result |
|---|---|---|---|
| Left-hand limit | $\lim_{x\to 2^-} \frac{1}{x - 2}$ ($x < 2 \implies x - 2 \to 0^-$) | Decreases without bound | $-\infty$ |
| Right-hand limit | $\lim_{x\to 2^+} \frac{1}{x - 2}$ ($x > 2 \implies x - 2 \to 0^+$) | Increases without bound | $+\infty$ |
| Two-sided limit | $\lim_{x\to 2} \frac{1}{x - 2}$ | One-sided limits are infinite and unequal ($-\infty \neq +\infty$) | Does not exist |
| Vertical asymptote | Line where $\lvert f(x) \rvert \to \infty$ | Graph hugs line on both sides in opposite directions | $x = 2$ |

---

## Final Answer

$$
\boxed{\lim_{x\to 2^-} \frac{1}{x - 2} = -\infty, \qquad \lim_{x\to 2^+} \frac{1}{x - 2} = +\infty, \qquad \lim_{x\to 2} \frac{1}{x - 2} \text{ does not exist}}
$$

- **Left-hand limit:** $-\infty$, because for $x < 2$ the denominator $x - 2$ approaches $0$ through negative values.
- **Right-hand limit:** $+\infty$, because for $x > 2$ the denominator $x - 2$ approaches $0$ through positive values.
- **Two-sided limit:** Does not exist, since the function diverges without bound in opposite directions ($-\infty \neq +\infty$) on either side of $x = 2$.
- **Vertical asymptote:** The line $x = 2$, which the left branch approaches downward ($y \to -\infty$) and the right branch approaches upward ($y \to +\infty$).