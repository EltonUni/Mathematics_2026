# Exercise 2. Circle by Completing the Square

## Given

Consider the general second-degree equation in $\mathbb{R}^2$:

$$x^2 + y^2 - 6x + 4y - 3 = 0.$$

## Problem statement

Reduce

$$x^2 + y^2 - 6x + 4y - 3 = 0$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

---

## Step 1: Mechanism — Reducing a General Circle Equation to Canonical Form

A general second-degree equation with equal unit coefficients on $x^2$ and $y^2$ and no mixed $xy$ term has the form

$$x^2 + y^2 + Dx + Ey + F = 0.$$

To reveal its geometric center $C = (h, k)$ and radius $r > 0$, we rewrite it in the canonical form

$$(x - h)^2 + (y - k)^2 = r^2$$

via three steps:

**1. Group variables and isolate the constant:**
Move the constant term $F$ to the right-hand side and group the terms in $x$ together and the terms in $y$ together:

$$(x^2 + Dx) + (y^2 + Ey) = -F.$$

**2. Complete the square separately in $x$ and in $y$:**
For $x^2 + Dx$, take half of the linear coefficient $D$, square it to obtain $\left(\frac{D}{2}\right)^2$, and add this value to both sides so that $x^2 + Dx + \left(\frac{D}{2}\right)^2 = \left(x + \frac{D}{2}\right)^2$. Repeat the exact same procedure for $y^2 + Ey$ by adding $\left(\frac{E}{2}\right)^2$ to both sides.

**3. Read the center and radius:**
Once written as $(x - h)^2 + (y - k)^2 = r^2$, a real circle exists whenever $r^2 > 0$, with center $C = (h, k)$ and radius $r = \sqrt{r^2}$. If $r^2 = 0$, the equation describes the single point $(h, k)$; if $r^2 < 0$, there are no real points.

---

## Step 2: Complete the Square to Obtain Canonical Form

Start with the given general equation:

$$x^2 + y^2 - 6x + 4y - 3 = 0.$$

**1. Group the terms in $x$ and $y$, and move $-3$ to the right-hand side:**

$$(x^2 - 6x) + (y^2 + 4y) = 3.$$

**2. Compute the constants needed to complete each square:**

- **For $x^2 - 6x$:** The coefficient of $x$ is $D = -6$. Half of $-6$ is $\frac{-6}{2} = -3$, and squaring gives $(-3)^2 = 9$.
- **For $y^2 + 4y$:** The coefficient of $y$ is $E = 4$. Half of $4$ is $\frac{4}{2} = 2$, and squaring gives $2^2 = 4$.

**3. Add $9 + 4 = 13$ to both sides of the equation:**

$$(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4.$$

**4. Factor both perfect square trinomials and simplify the right-hand side:**

$$(x - 3)^2 + (y + 2)^2 = 16.$$

Writing $y + 2$ as $y - (-2)$ and $16$ as $4^2$ puts the equation in explicit center-radius canonical form:

$$(x - 3)^2 + (y - (-2))^2 = 4^2.$$

Therefore, the canonical form of the circle is:

$$\boxed{(x - 3)^2 + (y + 2)^2 = 16}$$

---

## Step 3: Identify the Center, Radius, and Sketch

Comparing $(x - 3)^2 + (y - (-2))^2 = 4^2$ with $(x - h)^2 + (y - k)^2 = r^2$:

- **Center:** $h = 3$ and $k = -2$, so the center is $C = (3, -2)$.
- **Radius:** $r^2 = 16 > 0$, so the radius is $r = \sqrt{16} = 4$.
- **Cardinal boundary points:** Moving $4$ units left, right, up, and down from $C = (3, -2)$ gives $(-1, -2)$, $(7, -2)$, $(3, 2)$, and $(3, -6)$.
- **Domain and range:** $x \in [-1, 7]$ and $y \in [-6, 2]$.

Therefore:

$$\boxed{C = (3, -2), \qquad r = 4}$$

### Sketch

```text
               y
               ^
               |     (3,2)
               |   . ' + ' .
               | .'    |    '.
     ----------+-------+-------+----------> x
       (-1,-2) +---C(3,-2)-----+ (7,-2)
               | '.    |    .'
               |   ' . + . '
               |     (3,-6)
```

---

## Step 4: Choose Two Simple Points on the Circle and Verify in Both Equations

Moving $r = 4$ units horizontally and vertically from the center $C = (3, -2)$ yields integer-coordinate points on the circle. Choose the rightmost point and the topmost point:

$$
P_1 = (3 + 4,\ -2) = (7, -2), \qquad P_2 = (3,\ -2 + 4) = (3, 2).
$$

### 1. Check $P_1 = (7, -2)$ in both forms

- **In canonical form $(x - 3)^2 + (y + 2)^2 = 16$:**

$$
(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16 + 0 = 16. \quad \checkmark
$$

- **In general form $x^2 + y^2 - 6x + 4y - 3 = 0$:**

$$
7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 53 - 53 = 0. \quad \checkmark
$$

### 2. Check $P_2 = (3, 2)$ in both forms

- **In canonical form $(x - 3)^2 + (y + 2)^2 = 16$:**

$$
(3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 0 + 16 = 16. \quad \checkmark
$$

- **In general form $x^2 + y^2 - 6x + 4y - 3 = 0$:**

$$
3^2 + 2^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 21 - 21 = 0. \quad \checkmark
$$

Both points satisfy both the canonical and general equations identically.

---

## Summary Table

| Item / Check | Formula / Method | Calculation | Result |
|---|---|---|---|
| Complete square in $x$ | Add $\left(\frac{-6}{2}\right)^2 = 9$ | $x^2 - 6x + 9$ | $(x - 3)^2$ |
| Complete square in $y$ | Add $\left(\frac{4}{2}\right)^2 = 4$ | $y^2 + 4y + 4$ | $(y + 2)^2$ |
| Canonical equation | Add $9 + 4$ to RHS $3$ | $3 + 9 + 4 = 16$ | $(x - 3)^2 + (y + 2)^2 = 16$ |
| Center and radius | Read $(h, k)$ and $\sqrt{r^2}$ | $h = 3$, $k = -2$, $r = \sqrt{16}$ | $C = (3, -2)$, $r = 4$ |
| Point $P_1 = (7, -2)$ check | Substitute into both forms | Canonical: $16 = 16$; General: $0 = 0$ | Satisfied ✓ |
| Point $P_2 = (3, 2)$ check | Substitute into both forms | Canonical: $16 = 16$; General: $0 = 0$ | Satisfied ✓ |

---

## Final answer

$$
\boxed{
\text{Canonical form: } (x - 3)^2 + (y + 2)^2 = 16, \qquad
\text{Center: } C = (3, -2), \qquad
\text{Radius: } r = 4
}
$$

- **Verification with $P_1 = (7, -2)$:** Canonical form gives $(7 - 3)^2 + (-2 + 2)^2 = 16$, and general form gives $49 + 4 - 42 - 8 - 3 = 0$.
- **Verification with $P_2 = (3, 2)$:** Canonical form gives $(3 - 3)^2 + (2 + 2)^2 = 16$, and general form gives $9 + 4 - 18 + 8 - 3 = 0$.