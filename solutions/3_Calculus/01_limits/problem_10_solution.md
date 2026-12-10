# Exercise 10. Continuity of a Piecewise Function

## Given

Consider the piecewise-defined function

$$
f(x) =
\begin{cases}
ax + 1, & x < 2, \\
x^2 - 1, & x \ge 2,
\end{cases}
$$

where $a \in \mathbb{R}$ is a constant parameter[cite: 1].

## Problem statement

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value[cite: 1].

---

## Step 1: Mechanism — Definition of Continuity at a Point

A function $f(x)$ is **continuous at a point $x = c$** if and only if the following three conditions hold simultaneously:

1. **$f(c)$ is defined:** The point $c$ belongs to the domain of $f$.
2. **The two-sided limit $\lim_{x\to c} f(x)$ exists:** Both one-sided limits exist as finite real numbers and are equal:

$$
\lim_{x\to c^-} f(x) = \lim_{x\to c^+} f(x).
$$

3. **The limit equals the function value:**

$$
\lim_{x\to c^-} f(x) = \lim_{x\to c^+} f(x) = f(c).
$$

For a piecewise function whose formula changes at $x = c$, each individual piece (here a linear polynomial for $x < 2$ and a quadratic polynomial for $x \ge 2$) is already continuous on its own open interval. Continuity at the boundary point $x = 2$ therefore reduces to matching the left-hand limit, right-hand limit, and function value at $x = 2$.

---

## Step 2: Compute the Three Quantities at $x = 2$

### 1. Function Value $f(2)$

Since $x = 2$ satisfies the condition $x \ge 2$, use the second branch $f(x) = x^2 - 1$:

$$
f(2) = 2^2 - 1 = 4 - 1 = 3.
$$

### 2. Right-Hand Limit $\lim_{x\to 2^+} f(x)$

When $x \to 2^+$, we consider values $x > 2$, which also lie in the branch $x \ge 2$ where $f(x) = x^2 - 1$:

$$
\lim_{x\to 2^+} f(x) = \lim_{x\to 2^+} (x^2 - 1) = 2^2 - 1 = 4 - 1 = 3.
$$

### 3. Left-Hand Limit $\lim_{x\to 2^-} f(x)$

When $x \to 2^-$, we consider values $x < 2$, which lie in the first branch where $f(x) = ax + 1$:

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^-} (ax + 1) = a(2) + 1 = 2a + 1.
$$

---

## Step 3: Compare the Three Quantities and Solve for $a$

To ensure continuity at $x = 2$, all three quantities must be equal:

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2).
$$

Substituting the three expressions computed in Step 2 gives:

$$
2a + 1 = 3 = 3.
$$

Notice that the right-hand limit and the function value already agree ($\lim_{x\to 2^+} f(x) = f(2) = 3$) because the second branch $x^2 - 1$ is continuous and includes the endpoint $x = 2$. Setting the left-hand limit equal to this common value yields a linear equation for $a$:

$$
2a + 1 = 3.
$$

Subtract $1$ from both sides:

$$
2a = 2.
$$

Divide by $2$:

$$
\boxed{a = 1}
$$

---

## Step 4: Explicit Verification with $a = 1$

Substitute $a = 1$ back into the piecewise function:

$$
f(x) =
\begin{cases}
x + 1, & x < 2, \\
x^2 - 1, & x \ge 2.
\end{cases}
$$

Now verify all three quantities at $x = 2$:

1. **Left-hand limit:** $\lim_{x\to 2^-} (x + 1) = 2 + 1 = 3$.
2. **Right-hand limit:** $\lim_{x\to 2^+} (x^2 - 1) = 2^2 - 1 = 3$.
3. **Function value:** $f(2) = 2^2 - 1 = 3$.

Since

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2) = 3,
$$

the two-sided limit exists and equals $f(2)$, confirming that $f$ is continuous at $x = 2$ (and hence continuous on all of $\mathbb{R}$, since both polynomial pieces are continuous everywhere else).

---

## Summary Table

| Quantity | Active Formula | Calculation at $x = 2$ | Value |
|---|---|---|---|
| Left-hand limit $\lim_{x\to 2^-} f(x)$ | $ax + 1$ ($x < 2$) | $a(2) + 1$ | $2a + 1$ |
| Right-hand limit $\lim_{x\to 2^+} f(x)$ | $x^2 - 1$ ($x \ge 2$) | $2^2 - 1$ | $3$ |
| Function value $f(2)$ | $x^2 - 1$ ($x \ge 2$) | $2^2 - 1$ | $3$ |
| Continuity condition | $\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2)$ | $2a + 1 = 3 \implies a = 1$ | $a = 1$ |

---

## Final Answer

$$
\boxed{a = 1}
$$

- **Value of the parameter:** $a = 1$.
- **Explicit comparison at $x = 2$:**
  - **Left-hand limit:** $\lim_{x\to 2^-} f(x) = 2a + 1$.
  - **Right-hand limit:** $\lim_{x\to 2^+} f(x) = 3$.
  - **Function value:** $f(2) = 3$.
  - Setting $\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2)$ gives $2a + 1 = 3$, so $a = 1$, at which all three quantities equal $3$.