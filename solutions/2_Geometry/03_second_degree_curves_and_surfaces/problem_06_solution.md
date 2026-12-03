# Exercise 6. Shifted Ellipse

## Given

Consider the general second-degree equation in $\mathbb{R}^2$:

$$4x^2 + 9y^2 - 16x + 18y - 11 = 0.$$

## Problem statement

Reduce

$$4x^2 + 9y^2 - 16x + 18y - 11 = 0$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

---

## Step 1: Mechanism — Completing the Square for a Shifted Ellipse

A second-degree equation in $\mathbb{R}^2$ with no mixed $xy$ term and with positive squared coefficients of unequal weight after normalization represents a shifted ellipse:

$$Ax^2 + By^2 + Dx + Ey + F = 0, \qquad A > 0,\quad B > 0.$$

To put it into standard canonical form

$$\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1, \qquad a > 0,\quad b > 0,$$

we proceed in four steps:

**1. Group like variables and move the constant term:**
Collect the $x$-terms and $y$-terms on the left-hand side and move $-F$ to the right-hand side:

$$(Ax^2 + Dx) + (By^2 + Ey) = -F.$$

**2. Factor out the leading coefficients $A$ and $B$:**
Before completing the square, factor $A$ out of the $x$-group and $B$ out of the $y$-group so that each inner quadratic is monic:

$$A\left(x^2 + \frac{D}{A}x\right) + B\left(y^2 + \frac{E}{B}y\right) = -F.$$

**3. Complete each square inside the parentheses and balance both sides:**
Inside the $x$-parentheses, add $\left(\frac{D}{2A}\right)^2$, which adds $A\left(\frac{D}{2A}\right)^2 = \frac{D^2}{4A}$ to the left-hand side; add the same quantity to the right-hand side. Do the analogous step for $y$ by adding $\left(\frac{E}{2B}\right)^2$ inside the $y$-parentheses and $B\left(\frac{E}{2B}\right)^2 = \frac{E^2}{4B}$ to the right-hand side.

**4. Normalize the right-hand side to $1$:**
Factoring the squares gives $A(x - h)^2 + B(y - k)^2 = M$ (with $M > 0$ for a real ellipse). Dividing both sides by $M$ yields

$$\frac{(x - h)^2}{M/A} + \frac{(y - k)^2}{M/B} = 1,$$

so the center is $C = (h, k)$ and the semiaxis lengths are $a = \sqrt{M/A}$ along $x$ and $b = \sqrt{M/B}$ along $y$.

---

## Step 2: Complete the Square to Obtain Canonical Form

Start with the given equation:

$$4x^2 + 9y^2 - 16x + 18y - 11 = 0.$$

**1. Group the $x$-terms and $y$-terms, and move $-11$ to the right-hand side:**

$$(4x^2 - 16x) + (9y^2 + 18y) = 11.$$

**2. Factor out $4$ from the $x$-group and $9$ from the $y$-group:**

$$4(x^2 - 4x) + 9(y^2 + 2y) = 11.$$

**3. Complete the square inside each set of parentheses:**

- **For $x^2 - 4x$:** Half of $-4$ is $-2$, and $(-2)^2 = 4$. Adding $4$ inside $4(x^2 - 4x)$ adds $4 \cdot 4 = 16$ to the left-hand side.
- **For $y^2 + 2y$:** Half of $2$ is $1$, and $1^2 = 1$. Adding $1$ inside $9(y^2 + 2y)$ adds $9 \cdot 1 = 9$ to the left-hand side.

Add both compensating terms ($16$ and $9$) to the right-hand side as well:

$$4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9.$$

**4. Factor the squares and simplify the right-hand side:**

$$4(x - 2)^2 + 9(y + 1)^2 = 36.$$

**5. Divide both sides by $36$ so the right-hand side equals $1$:**

$$\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = \frac{36}{36} \implies \frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1.$$

Writing $y + 1$ as $y - (-1)$ and $9 = 3^2$, $4 = 2^2$ displays the canonical form explicitly:

$$\frac{(x - 2)^2}{3^2} + \frac{(y - (-1))^2}{2^2} = 1.$$

Therefore, the canonical form of the ellipse is:

$$\boxed{\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1}$$

---

## Step 3: Identify the Center, Semiaxis Lengths, and Sketch

Comparing $\frac{(x - 2)^2}{3^2} + \frac{(y - (-1))^2}{2^2} = 1$ with $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:

- **Center:** $h = 2$ and $k = -1$, so the center is $C = (2, -1)$.
- **Semiaxis lengths:** $a^2 = 9 \implies a = \sqrt{9} = 3$ along the $x$-axis, and $b^2 = 4 \implies b = \sqrt{4} = 2$ along the $y$-axis. Because $a = 3 > b = 2$, the major axis is horizontal ($y = -1$) and the minor axis is vertical ($x = 2$).
- **Vertices:** Left/right vertices at $(2 - 3, -1) = (-1, -1)$ and $(2 + 3, -1) = (5, -1)$; top/bottom vertices at $(2, -1 + 2) = (2, 1)$ and $(2, -1 - 2) = (2, -3)$.

Therefore:

$$\boxed{C = (2, -1), \qquad a = 3, \qquad b = 2}$$

### Sketch

```text
               y
               ^
               |       (2,1)
               |     . ' + ' .
               |   .'    |    '.
     ----------+--+------+------+------> x
               | (-1,-1) C(2,-1) (5,-1)
               |   '.    |    .'
               |     ' . + . '
               |       (2,-3)
```

---

## Step 4: Check the Center Coordinates in Both Sides of the Equation

Substitute the center $C = (2, -1)$ (so $x = 2$ and $y = -1$) into the original general left-hand side:

$$
\text{LHS}_{\text{gen}}(2, -1) = 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11.
$$

Evaluate each term carefully:

$$
\text{LHS}_{\text{gen}}(2, -1) = 4(4) + 9(1) - 32 - 18 - 11 = 16 + 9 - 32 - 18 - 11 = 25 - 61 = -36.
$$

Why is this value $-36$ completely consistent with the canonical form we obtained?

1. **Before dividing by $36$:** The completed-square form is $4(x - 2)^2 + 9(y + 1)^2 - 36 = 0$. At the center $(x, y) = (2, -1)$, the squared terms $(x - 2)^2$ and $(y + 1)^2$ vanish ($0$ and $0$), leaving only the constant offset $-36$. That is why the constant term in the zero-set form $4(x - 2)^2 + 9(y + 1)^2 - 36 = 0$ is $-36$.
2. **In canonical form $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$:** Moving the constant $11$ to the right-hand side in Step 2 gave $(4x^2 - 16x) + (9y^2 + 18y) = 11$, and adding $16 + 9 = 25$ to both sides gave $4(x - 2)^2 + 9(y + 1)^2 = 11 + 25 = 36$. Because $4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) = -25$, we have $-25 - 11 = -36$, which equals $-36 = -11 - 25$ (and after dividing by $36$, the normalized value at the center is $\frac{-36}{36} = -1$, matching $\frac{(2 - 2)^2}{9} + \frac{(-1 + 1)^2}{4} - 1 = -1$).

---

## Summary Table

| Feature / Check | Formula / Method | Calculation | Result |
|---|---|---|---|
| Factor & complete square in $x$ | $4(x^2 - 4x + 4)$ | Add $4 \cdot 4 = 16$ to RHS | $4(x - 2)^2$ |
| Factor & complete square in $y$ | $9(y^2 + 2y + 1)$ | Add $9 \cdot 1 = 9$ to RHS | $9(y + 1)^2$ |
| Canonical equation | Divide $4(x-2)^2 + 9(y+1)^2 = 36$ by $36$ | $\frac{(x-2)^2}{9} + \frac{(y+1)^2}{4} = 1$ | $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$ |
| Center and semiaxes | Read $(h, k)$, $\sqrt{a^2}$, $\sqrt{b^2}$ | $h = 2$, $k = -1$, $\sqrt{9} = 3$, $\sqrt{4} = 2$ | $C = (2, -1)$, $a = 3$, $b = 2$ |
| Center check in LHS | Substitute $(2, -1)$ into general LHS | $16 + 9 - 32 - 18 - 11 = -36$ | $-36$, consistent with $-36$ offset ✓ |

---

## Final answer

$$
\boxed{
\text{Canonical form: } \frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1, \qquad
\text{Center: } C = (2, -1), \qquad
\text{Semiaxes: } a = 3,\ b = 2
}
$$

- **Canonical form:** $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$.
- **Center and semiaxes:** Center at $C = (2, -1)$ with horizontal semiaxis $a = 3$ and vertical semiaxis $b = 2$.
- **Center substitution check:** Substituting $(2, -1)$ into $4x^2 + 9y^2 - 16x + 18y - 11$ yields $16 + 9 - 32 - 18 - 11 = -36$, which matches the constant term $-36$ in $4(x - 2)^2 + 9(y + 1)^2 - 36 = 0$ (and after dividing by $36$, the normalized offset $-1$ from $1$ on the right-hand side of the canonical equation).