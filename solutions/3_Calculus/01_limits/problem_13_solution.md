# Exercise 13. Fundamental Trigonometric Limit

## Given

We are given the fundamental trigonometric limit

$$
\lim_{x\to 0}\frac{\sin x}{x} = 1,
$$

and two functions defined for $x \neq 0$ (and sufficiently close to $0$):

$$
f(x) = \frac{\sin 5x}{x}, \qquad g(x) = \frac{\sin 2x}{\sin 3x}.
$$

## Problem statement

Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

---

## Step 1: Mechanism — Matching the Argument Inside $\sin(u)$ via Substitution

Direct substitution of $x = 0$ into $\frac{\sin 5x}{x}$ or $\frac{\sin 2x}{\sin 3x}$ produces the indeterminate form $\frac{0}{0}$.

To apply the fundamental limit $\lim_{u\to 0} \frac{\sin u}{u} = 1$, the expression in the denominator must **match the exact argument $u$ inside $\sin(u)$**, and $u$ must approach $0$ as $x \to 0$:

1. **Create matching ratios $\frac{\sin(kx)}{kx}$:** For any nonzero constant $k \neq 0$, multiply and divide by $kx$ (valid on a punctured neighborhood of $0$ where $x \neq 0$ and $\sin(kx) \neq 0$):

$$
\sin(kx) = kx \cdot \frac{\sin(kx)}{kx}.
$$

2. **Change variables ($u = kx$):** Since $u = kx$ is continuous and $u \to 0$ as $x \to 0$ (with $u \neq 0$ whenever $x \neq 0$), the composition rule for limits gives

$$
\lim_{x\to 0} \frac{\sin(kx)}{kx} = \lim_{u\to 0} \frac{\sin u}{u} = 1.
$$

3. **Combine using product and quotient limit laws:** Once each sine term is paired with its matching argument, factor out the remaining constants and apply standard limit laws.

---

## Step 2: Compute the First Limit $\lim_{x\to 0}\frac{\sin 5x}{x}$

Start with the first limit:

$$
L_1 = \lim_{x\to 0}\frac{\sin 5x}{x}.
$$

**1. Identify the argument inside the sine function:**
The sine term is $\sin(5x)$, so we need $5x$ in the denominator instead of $x$.

**2. Multiply numerator and denominator by $5$ (valid for all $x \neq 0$):**

$$
\frac{\sin 5x}{x} = \frac{5 \sin 5x}{5x} = 5 \cdot \frac{\sin 5x}{5x}.
$$

**3. Introduce the substitution $u = 5x$:**
As $x \to 0$ with $x \neq 0$, the new variable $u = 5x$ also satisfies $u \to 0$ with $u \neq 0$. Therefore, by the fundamental trigonometric limit:

$$
\lim_{x\to 0} \frac{\sin 5x}{5x} = \lim_{u\to 0} \frac{\sin u}{u} = 1.
$$

**4. Apply the constant multiple rule for limits:**

$$
L_1 = \lim_{x\to 0}\left(5 \cdot \frac{\sin 5x}{5x}\right) = 5 \cdot \lim_{x\to 0}\frac{\sin 5x}{5x} = 5 \cdot 1 = 5.
$$

Therefore:

$$
\boxed{\lim_{x\to 0}\frac{\sin 5x}{x} = 5}
$$

---

## Step 3: Compute the Second Limit $\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}$

Now consider the second limit:

$$
L_2 = \lim_{x\to 0}\frac{\sin 2x}{\sin 3x}.
$$

**1. Check the domain near $x = 0$:**
For $0 < \lvert x \rvert < \frac{\pi}{3}$, we have $0 < \lvert 3x \rvert < \pi$, so $\sin 3x \neq 0$ and the quotient is well-defined on a punctured neighborhood of $0$.

**2. Rewrite both $\sin 2x$ and $\sin 3x$ in the form $\frac{\sin u}{u}$:**
Divide both the numerator and the denominator by $x$ (for $x \neq 0$), then adjust the constants so each sine matches its argument ($2x$ in the numerator, $3x$ in the denominator):

$$
\frac{\sin 2x}{\sin 3x}
= \frac{\dfrac{\sin 2x}{x}}{\dfrac{\sin 3x}{x}}
= \frac{2 \cdot \dfrac{\sin 2x}{2x}}{3 \cdot \dfrac{\sin 3x}{3x}}
= \frac{2}{3} \cdot \frac{\dfrac{\sin 2x}{2x}}{\dfrac{\sin 3x}{3x}}.
$$

**3. Evaluate the two fundamental limit pieces using substitutions:**
- Let $u = 2x$. As $x \to 0$ ($x \neq 0$), $u \to 0$ ($u \neq 0$), so

$$
\lim_{x\to 0} \frac{\sin 2x}{2x} = \lim_{u\to 0} \frac{\sin u}{u} = 1.
$$

- Let $v = 3x$. As $x \to 0$ ($x \neq 0$), $v \to 0$ ($v \neq 0$), so

$$
\lim_{x\to 0} \frac{\sin 3x}{3x} = \lim_{v\to 0} \frac{\sin v}{v} = 1 \neq 0.
$$

**4. Apply the constant multiple and quotient rules for limits:**

$$
L_2 = \frac{2}{3} \cdot \frac{\lim_{x\to 0}\dfrac{\sin 2x}{2x}}{\lim_{x\to 0}\dfrac{\sin 3x}{3x}}
= \frac{2}{3} \cdot \frac{1}{1}
= \frac{2}{3}.
$$

Therefore:

$$
\boxed{\lim_{x\to 0}\frac{\sin 2x}{\sin 3x} = \frac{2}{3}}
$$

---

## Step 4: Numerical Sanity Check Around $x = 0$ (in Radians)

Evaluating both functions at small nonzero radian values of $x$ confirms the analytical limits $5$ and $\frac{2}{3} \approx 0.6667$:

- **For $x = 0.1$:**
  - $\frac{\sin(0.5)}{0.1} \approx \frac{0.4794255}{0.1} \approx 4.7943$.
  - $\frac{\sin(0.2)}{\sin(0.3)} \approx \frac{0.1986693}{0.2955202} \approx 0.6723$.
- **For $x = 0.01$:**
  - $\frac{\sin(0.05)}{0.01} \approx \frac{0.0499792}{0.01} \approx 4.9979$.
  - $\frac{\sin(0.02)}{\sin(0.03)} \approx \frac{0.0199987}{0.0299955} \approx 0.6667$.
- **For $x = -0.01$:**
  - $\frac{\sin(-0.05)}{-0.01} \approx 4.9979$, and $\frac{\sin(-0.02)}{\sin(-0.03)} \approx 0.6667$ (both functions are even, so left-hand and right-hand values agree).

---

## Summary Table

| Limit | Indeterminate Form | Reduction to $\frac{\sin u}{u}$ | Substitution | Calculation | Result |
|---|---|---|---|---|---|
| $\lim_{x\to 0}\frac{\sin 5x}{x}$ | $\frac{0}{0}$ | $5 \cdot \frac{\sin 5x}{5x}$ | $u = 5x \to 0$ | $5 \cdot \lim_{u\to 0}\frac{\sin u}{u} = 5 \cdot 1$ | $5$ |
| $\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}$ | $\frac{0}{0}$ | $\frac{2}{3} \cdot \frac{\frac{\sin 2x}{2x}}{\frac{\sin 3x}{3x}}$ | $u = 2x \to 0$, $v = 3x \to 0$ | $\frac{2}{3} \cdot \frac{1}{1}$ | $\frac{2}{3}$ |

---

## Final Answer

$$
\boxed{\lim_{x\to 0}\frac{\sin 5x}{x} = 5, \qquad \lim_{x\to 0}\frac{\sin 2x}{\sin 3x} = \frac{2}{3}}
$$

- **First limit:** $5$, obtained by rewriting $\frac{\sin 5x}{x} = 5 \cdot \frac{\sin 5x}{5x}$ and substituting $u = 5x \to 0$ into $\lim_{u\to 0}\frac{\sin u}{u} = 1$.
- **Second limit:** $\frac{2}{3}$, obtained by rewriting $\frac{\sin 2x}{\sin 3x} = \frac{2}{3} \cdot \frac{(\sin 2x)/(2x)}{(\sin 3x)/(3x)}$ and applying the fundamental limit to both $u = 2x \to 0$ and $v = 3x \to 0$.