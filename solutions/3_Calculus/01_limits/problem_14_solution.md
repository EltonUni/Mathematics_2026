# Exercise 14. A $0/0$ Limit with Trigonometry

## Given

Consider the trigonometric function defined for $x \neq 0$ by

$$
f(x) = \frac{1 - \cos x}{x^2},
$$

together with the fundamental trigonometric limit

$$
\lim_{u\to 0}\frac{\sin u}{u} = 1.
$$

## Problem statement

Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

---

## Step 1: Mechanism — Converting $1 - \cos x$ into Sine Terms

Direct substitution of $x = 0$ into $\frac{1 - \cos x}{x^2}$ gives $\frac{1 - \cos 0}{0^2} = \frac{0}{0}$, an indeterminate form.

Because the fundamental trigonometric limit $\lim_{u\to 0}\frac{\sin u}{u} = 1$ applies to $\sin u$ rather than $\cos x$, we must rewrite $1 - \cos x$ in terms of $\sin$. Two standard algebraic/trigonometric routes accomplish this without l'Hôpital's rule:

1. **Half-angle identity (primary method):** Use the identity $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$ to turn the numerator directly into the square of a sine function, matching the $x^2$ in the denominator.
2. **Trigonometric conjugate + Pythagorean identity (alternative verification):** Multiply numerator and denominator by $1 + \cos x$ to turn $1 - \cos x$ into $1 - \cos^2 x = \sin^2 x$.

Once the numerator is expressed as a squared sine, regroup the quotient into a product of $\frac{\sin u}{u}$ factors and apply the product rule for limits.

---

## Step 2: Compute the Limit Using a Trigonometric Identity and the Fundamental Limit

Start with the given limit:

$$
L = \lim_{x\to 0}\frac{1 - \cos x}{x^2}.
$$

**1. Apply the half-angle trigonometric identity:**
Recall the double-angle formula for cosine, $\cos(2\theta) = 1 - 2\sin^2\theta$. Setting $\theta = \frac{x}{2}$ yields the half-angle identity:

$$
1 - \cos x = 2\sin^2\left(\frac{x}{2}\right).
$$

**2. Substitute the identity into the fraction (valid for all $x \neq 0$):**

$$
\frac{1 - \cos x}{x^2}
= \frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}.
$$

**3. Match the denominator to the squared argument $\left(\frac{x}{2}\right)^2$:**
Since $x^2 = 4\left(\frac{x}{2}\right)^2$, rewrite the denominator so each factor of $\sin\left(\frac{x}{2}\right)$ is paired with $\frac{x}{2}$:

$$
\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}
= \frac{2\sin^2\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2}
= \frac{1}{2}\left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2.
$$

**4. Introduce the substitution $u = \frac{x}{2}$ and apply the fundamental limit:**
As $x \to 0$ with $x \neq 0$, the new variable $u = \frac{x}{2}$ also satisfies $u \to 0$ with $u \neq 0$. Therefore:

$$
\lim_{x\to 0}\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}} = \lim_{u\to 0}\frac{\sin u}{u} = 1.
$$

**5. Apply the constant multiple and product rules for limits:**

$$
L = \lim_{x\to 0}\left[\frac{1}{2}\left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2\right]
= \frac{1}{2} \cdot \left(\lim_{x\to 0}\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2
= \frac{1}{2} \cdot 1^2
= \frac{1}{2}.
$$

Therefore:

$$
\boxed{\lim_{x\to 0}\frac{1 - \cos x}{x^2} = \frac{1}{2}}
$$

---

## Step 3: Alternative Justification (Conjugate + Pythagorean Identity)

We can also derive the exact same result using the conjugate $1 + \cos x$ and the Pythagorean identity $\sin^2 x + \cos^2 x = 1$ (for $0 < \lvert x \rvert < \pi$, where $1 + \cos x > 0$):

$$
\begin{aligned}
\frac{1 - \cos x}{x^2}
&= \frac{(1 - \cos x)(1 + \cos x)}{x^2(1 + \cos x)} \\
&= \frac{1 - \cos^2 x}{x^2(1 + \cos x)} \\
&= \frac{\sin^2 x}{x^2(1 + \cos x)} \\
&= \left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x}.
\end{aligned}
$$

Taking the limit as $x \to 0$ using $\lim_{x\to 0}\frac{\sin x}{x} = 1$ and $\lim_{x\to 0}\cos x = \cos 0 = 1$:

$$
\lim_{x\to 0}\frac{1 - \cos x}{x^2}
= \left(\lim_{x\to 0}\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \lim_{x\to 0}\cos x}
= 1^2 \cdot \frac{1}{1 + 1}
= \frac{1}{2}.
$$

Both trigonometric routes confirm $L = \frac{1}{2}$ without using l'Hôpital's rule.

---

## Step 4: Numerical Sanity Check Around $x = 0$ (in Radians)

Evaluating $f(x) = \frac{1 - \cos x}{x^2}$ at small nonzero radian values of $x$ confirms convergence to $\frac{1}{2} = 0.5$:

- **For $x = 0.5$:**

$$
f(0.5) = \frac{1 - \cos(0.5)}{0.25} \approx \frac{1 - 0.8775826}{0.25} \approx 0.4897.
$$

- **For $x = 0.1$:**

$$
f(0.1) = \frac{1 - \cos(0.1)}{0.01} \approx \frac{1 - 0.9950042}{0.01} \approx 0.4996.
$$

- **For $x = \pm 0.01$:**

$$
f(\pm 0.01) = \frac{1 - \cos(0.01)}{0.0001} \approx \frac{1 - 0.9999500004}{0.0001} \approx 0.499996.
$$

Because $f(-x) = f(x)$ (an even function), both left-hand and right-hand values approach $0.5 = \frac{1}{2}$ from below.

---

## Summary Table

| Method | Identity Used | Algebraic Rewrite ($x \neq 0$) | Limit Evaluation | Result |
|---|---|---|---|---|
| Primary (half-angle) | $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$ | $\frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2$ | $\frac{1}{2} \cdot 1^2$ (with $u = \frac{x}{2} \to 0$) | $\frac{1}{2}$ |
| Alternative (conjugate) | $1 - \cos^2 x = \sin^2 x$ | $\left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x}$ | $1^2 \cdot \frac{1}{1 + \cos 0} = \frac{1}{2}$ | $\frac{1}{2}$ |

---

## Final Answer

$$
\boxed{\lim_{x\to 0}\frac{1 - \cos x}{x^2} = \frac{1}{2}}
$$

- **Computed limit:** $\frac{1}{2}$ (or $0.5$).
- **Justification without l'Hôpital's rule:** Applying the half-angle identity $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$ rewrites the quotient as $\frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2$. Substituting $u = \frac{x}{2} \to 0$ and applying the fundamental limit $\lim_{u\to 0}\frac{\sin u}{u} = 1$ yields $\frac{1}{2} \cdot 1^2 = \frac{1}{2}$.