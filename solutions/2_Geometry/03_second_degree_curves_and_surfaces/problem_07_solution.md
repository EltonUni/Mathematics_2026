# Exercise 7. Classifying a Second-Degree Equation

## Given & Problem Statement

Determine the type of object described by:

1. $4x^2+9y^2=36$,
2. $x^2-y^2=1$,
3. $x^2-4y=0$,
4. $x^2+y^2+1=0$.

In the last case, explain why there are no real points.

## Step 1: Mechanism

To classify a second-degree equation in two variables, examine which squared terms appear and the signs of their coefficients.

- **Ellipse:** Both variables are squared and have coefficients with the same sign. When the equation is normalized, the squared terms are added.
- **Hyperbola:** Both variables are squared and have coefficients with opposite signs. When the equation is normalized, one squared term is subtracted from the other.
- **Parabola:** Only one variable is squared, while the other appears linearly.
- **No real points:** Check whether the equation can be satisfied by real values. Remember that $x^2\geq 0$ and $y^2\geq 0$ for all real $x$ and $y$.

The goal is to rewrite each equation in a recognizable form and identify its geometric features.

## Step-by-Step Solution

### 1. Equation: $4x^2+9y^2=36$

**Step 1.1: Reduce to canonical form**

Divide both sides by $36$:

$$
\frac{4x^2}{36}+\frac{9y^2}{36}=1
$$

Simplify:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1}
$$

**Step 1.2: Identify the curve**

Compare the equation with the canonical ellipse equation:

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
$$

We obtain:

$$
a^2=9 \qquad b^2=4
$$

Therefore:

$$
a=3 \qquad b=2
$$

Both squared terms are positive, so the equation describes an **ellipse** centered at the origin.

Its semiaxes are:

- Horizontal semiaxis: $a=3$.
- Vertical semiaxis: $b=2$.

Since $3>2$, the ellipse is stretched more along the $x$-axis.

**Step 1.3: Find the intercepts**

Set $y=0$:

$$
4x^2=36
$$

$$
x^2=9
$$

$$
x=\pm 3
$$

The $x$-intercepts are:

$$
(-3,0),\quad (3,0)
$$

Set $x=0$:

$$
9y^2=36
$$

$$
y^2=4
$$

$$
y=\pm 2
$$

The $y$-intercepts are:

$$
(0,-2),\quad (0,2)
$$

**Step 1.4: Verify the intercepts**

Substitute $(3,0)$ into the original equation:

$$
4(3)^2+9(0)^2=36
$$

$$
36=36
$$

Substitute $(0,2)$:

$$
4(0)^2+9(2)^2=36
$$

$$
36=36
$$

Both points satisfy the original equation. By symmetry, the other two intercepts also satisfy it.

**Result:** An ellipse centered at $(0,0)$ with semiaxes $3$ and $2$.

### 2. Equation: $x^2-y^2=1$

**Step 2.1: Identify the canonical form**

Compare the equation with the canonical hyperbola equation:

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

We obtain:

$$
a^2=1 \qquad b^2=1
$$

Therefore:

$$
a=1 \qquad b=1
$$

The squared terms have opposite signs, so the equation describes a **hyperbola**.

**Step 2.2: Identify its main features**

- Center: $(0,0)$.
- Transverse axis: the $x$-axis.
- Vertices: $(\pm 1,0)$.
- The two branches open to the left and right.

**Step 2.3: Find the intercepts**

Set $y=0$:

$$
x^2=1
$$

$$
x=\pm 1
$$

The $x$-intercepts are:

$$
(-1,0),\quad (1,0)
$$

Set $x=0$:

$$
-y^2=1
$$

$$
y^2=-1
$$

There are no real solutions for $y$, so the hyperbola has no $y$-intercepts.

**Step 2.4: Find the asymptotes**

For a hyperbola in the form

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

the asymptotes are:

$$
y=\pm\frac{b}{a}x
$$

Since $a=b=1$:

$$
\boxed{y=\pm x}
$$

**Step 2.5: Verify a point**

Choose the point $(\sqrt{2},1)$:

$$
(\sqrt{2})^2-(1)^2=1
$$

$$
2-1=1
$$

The point satisfies the original equation.

**Result:** A hyperbola centered at the origin, opening left and right, with vertices at $(\pm 1,0)$ and asymptotes $y=\pm x$.

### 3. Equation: $x^2-4y=0$

**Step 3.1: Rearrange the equation**

Move the linear term to the other side:

$$
x^2=4y
$$

Divide both sides by $4$:

$$
\boxed{y=\frac{x^2}{4}}
$$

**Step 3.2: Identify the curve**

Compare the equation with the canonical parabola equation:

$$
x^2=4py
$$

We obtain:

$$
4p=4
$$

$$
p=1
$$

Only $x$ is squared, while $y$ appears linearly. Therefore, the equation describes a **parabola**.

Its main features are:

- Vertex: $(0,0)$.
- Axis of symmetry: the $y$-axis.
- Opening direction: positive $y$-direction.
- Focus: $(0,1)$.
- Directrix: $y=-1$.

**Step 3.3: Find points on the parabola**

Choose $x=2$:

$$
y=\frac{2^2}{4}=1
$$

This gives the point:

$$
(2,1)
$$

Choose $x=-2$:

$$
y=\frac{(-2)^2}{4}=1
$$

This gives the point:

$$
(-2,1)
$$

The vertex $(0,0)$ is also on the parabola.

**Step 3.4: Verify the points**

Substitute $(2,1)$ into the original equation:

$$
2^2-4(1)=0
$$

$$
4-4=0
$$

Substitute $(-2,1)$:

$$
(-2)^2-4(1)=0
$$

$$
4-4=0
$$

Both points satisfy the original equation.

**Result:** A parabola with vertex at $(0,0)$, symmetric about the $y$-axis and opening upward.

### 4. Equation: $x^2+y^2+1=0$

**Step 4.1: Rearrange the equation**

Move the constant to the right-hand side:

$$
x^2+y^2=-1
$$

**Step 4.2: Check whether real solutions exist**

For all real numbers $x$ and $y$:

$$
x^2\geq 0
$$

$$
y^2\geq 0
$$

Therefore:

$$
x^2+y^2\geq 0
$$

However, the equation requires:

$$
x^2+y^2=-1
$$

This is impossible because the sum of two nonnegative real numbers cannot be negative.

**Step 4.3: Verify the contradiction**

The smallest possible value of $x^2+y^2$ is $0$, which occurs at $(0,0)$.

Substituting this point into the original equation gives:

$$
0^2+0^2+1=1\neq 0
$$

No other real values can satisfy the equation because the sum of the squares cannot become negative.

**Result:** The equation has no real solutions. Therefore, it describes no real curve in the coordinate plane.

## Summary Table

| No. | Equation | Canonical Form | Classification | Main Features |
|---|---|---|---|---|
| 1 | $4x^2+9y^2=36$ | $\frac{x^2}{9}+\frac{y^2}{4}=1$ | Ellipse | Center $(0,0)$; semiaxes $3$ and $2$ |
| 2 | $x^2-y^2=1$ | $\frac{x^2}{1}-\frac{y^2}{1}=1$ | Hyperbola | Center $(0,0)$; vertices $(\pm1,0)$; asymptotes $y=\pm x$ |
| 3 | $x^2-4y=0$ | $x^2=4y$ | Parabola | Vertex $(0,0)$; opens upward; axis of symmetry is the $y$-axis |
| 4 | $x^2+y^2+1=0$ | $x^2+y^2=-1$ | No real curve | No real solutions because $x^2+y^2\geq0$ |

## Final Answer

$$
\boxed{
\begin{aligned}
1.\;&\text{Ellipse}\\
2.\;&\text{Hyperbola}\\
3.\;&\text{Parabola}\\
4.\;&\text{No real points}
\end{aligned}
}
$$

**Key points to remember:**

- **Equation 1:** Both squared terms have positive coefficients, giving an ellipse.
- **Equation 2:** The squared terms have opposite signs, giving a hyperbola.
- **Equation 3:** Only one variable is squared, giving a parabola.
- **Equation 4:** The sum of two real squares cannot equal $-1$, so there are no real points.