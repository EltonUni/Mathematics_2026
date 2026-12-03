# Exercise 3. Ellipse

## Given

Consider the canonical equation of an ellipse in $\mathbb{R}^2$:

$$\frac{x^2}{25} + \frac{y^2}{9} = 1.$$

## Problem statement

For

$$\frac{x^2}{25} + \frac{y^2}{9} = 1,$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

---

## Step 1: Mechanism — Reading Semiaxes, Intercepts, and Stretching from Canonical Form

An ellipse centered at the origin $(0, 0)$ with axes aligned with the coordinate axes has the canonical equation

$$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1, \qquad a > 0, \quad b > 0.$$

We read its geometry directly from the denominators $a^2$ and $b^2$:

**1. Semiaxis lengths:**
The positive square roots $a = \sqrt{a^2}$ and $b = \sqrt{b^2}$ give the maximum horizontal and vertical radii measured from the center $(0, 0)$.

**2. Intercepts with the coordinate axes:**
- Setting $y = 0$ yields $\frac{x^2}{a^2} = 1 \implies x^2 = a^2 \implies x = \pm a$, giving the $x$-intercepts $(-a, 0)$ and $(a, 0)$.
- Setting $x = 0$ yields $\frac{y^2}{b^2} = 1 \implies y^2 = b^2 \implies y = \pm b$, giving the $y$-intercepts $(0, -b)$ and $(0, b)$.

**3. Direction of stretching:**
The larger denominator corresponds to the longer semiaxis and therefore determines the **major axis**, along which the ellipse is more stretched:
- If $a > b$, the ellipse is stretched horizontally along the $x$-axis, with semimajor axis $a$ and semiminor axis $b$.
- If $b > a$, the ellipse is stretched vertically along the $y$-axis, with semimajor axis $b$ and semiminor axis $a$.

---

## Step 2: Find the Semiaxis Lengths

Compare the given equation $\frac{x^2}{25} + \frac{y^2}{9} = 1$ directly with $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$:

$$a^2 = 25, \qquad b^2 = 9.$$

Take the positive square roots to find the semiaxis lengths along the $x$-axis and $y$-axis:

$$a = \sqrt{25} = 5, \qquad b = \sqrt{9} = 3.$$

- **Horizontal semiaxis length along the $x$-axis:** $a = 5$ (full horizontal width is $2a = 10$).
- **Vertical semiaxis length along the $y$-axis:** $b = 3$ (full vertical height is $2b = 6$).

Additionally, the focal distance from the center $(0, 0)$ is $c = \sqrt{a^2 - b^2} = \sqrt{25 - 9} = \sqrt{16} = 4$, placing the foci at $(-4, 0)$ and $(4, 0)$.

Therefore, the semiaxis lengths are:

$$\boxed{a = 5, \qquad b = 3}$$

---

## Step 3: Find the Intercepts with the Coordinate Axes

### 1. Intercepts with the $x$-axis

Every point on the $x$-axis satisfies $y = 0$. Substitute $y = 0$ into $\frac{x^2}{25} + \frac{y^2}{9} = 1$:

$$\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies \frac{x^2}{25} = 1 \implies x^2 = 25 \implies x = \pm 5.$$

Thus, the $x$-intercepts are:

$$(-5, 0) \qquad \text{and} \qquad (5, 0).$$

### 2. Intercepts with the $y$-axis

Every point on the $y$-axis satisfies $x = 0$. Substitute $x = 0$ into $\frac{x^2}{25} + \frac{y^2}{9} = 1$:

$$\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3.$$

Thus, the $y$-intercepts are:

$$(0, -3) \qquad \text{and} \qquad (0, 3).$$

**Verification on all four intercepts:**
- At $(\pm 5, 0)$: $\frac{(\pm 5)^2}{25} + \frac{0^2}{9} = \frac{25}{25} + 0 = 1$. $\checkmark$
- At $(0, \pm 3)$: $\frac{0^2}{25} + \frac{(\pm 3)^2}{9} = 0 + \frac{9}{9} = 1$. $\checkmark$

Therefore, the coordinate intercepts are:

$$\boxed{x\text{-intercepts: } (-5, 0),\ (5, 0), \qquad y\text{-intercepts: } (0, -3),\ (0, 3)}$$

---

## Step 4: Sketch of the Ellipse

The ellipse is centered at $(0, 0)$, bounded within the rectangle $[-5, 5] \times [-3, 3]$, and passes smoothly through the four vertices $(-5, 0)$, $(5, 0)$, $(0, 3)$, and $(0, -3)$:

```text
                 y
                 ^
             (0,3)+
         . '      |      ' .
       .'         |         '.
(-5,0)+-----------+-----------+--> x
       '.       (0,0)       (5,0)
         ' .      |      . '
            (0,-3)+
```

---

## Step 5: Along Which Axis the Ellipse Is More Stretched and Why

The ellipse is **more stretched along the $x$-axis (horizontally)**.

This is directly visible in the canonical equation $\frac{x^2}{25} + \frac{y^2}{9} = 1$ in two equivalent ways:

**1. Comparing the denominators $a^2$ and $b^2$:**
The denominator under $x^2$ is $25$, which is strictly larger than the denominator $9$ under $y^2$. Taking square roots shows that the horizontal semiaxis $a = 5$ exceeds the vertical semiaxis $b = 3$ ($5 > 3$), so the total span along the $x$-axis ($2a = 10$) is greater than the total span along the $y$-axis ($2b = 6$).

**2. Scaling effect of the denominators:**
In the equation $\frac{x^2}{5^2} + \frac{y^2}{3^2} = \left(\frac{x}{5}\right)^2 + \left(\frac{y}{3}\right)^2 = 1$, the variable $x$ is divided by $5$ whereas $y$ is divided by $3$. Because $x$ must vary over a wider range ($[-5, 5]$) than $y$ ($[-3, 3]$) to produce the same contribution to the sum $1$, the unit circle $u^2 + v^2 = 1$ is stretched by a factor of $5$ horizontally and only $3$ vertically.

---

## Summary Table

| Feature / Property | Formula / Method | Calculation | Result |
|---|---|---|---|
| Horizontal semiaxis $a$ | $\sqrt{\text{denominator of } x^2}$ | $\sqrt{25}$ | $a = 5$ (major semiaxis) |
| Vertical semiaxis $b$ | $\sqrt{\text{denominator of } y^2}$ | $\sqrt{9}$ | $b = 3$ (minor semiaxis) |
| $x$-axis intercepts | Set $y = 0$ in $\frac{x^2}{25} + \frac{y^2}{9} = 1$ | $x^2 = 25 \implies x = \pm 5$ | $(-5, 0)$ and $(5, 0)$ |
| $y$-axis intercepts | Set $x = 0$ in $\frac{x^2}{25} + \frac{y^2}{9} = 1$ | $y^2 = 9 \implies y = \pm 3$ | $(0, -3)$ and $(0, 3)$ |
| Direction of greater stretch | Compare $a^2 = 25$ and $b^2 = 9$ | $25 > 9 \implies a = 5 > b = 3$ | Stretched horizontally along the $x$-axis |

---

## Final answer

$$
\boxed{
\text{Semiaxes: } a = 5,\ b = 3, \qquad
x\text{-intercepts: } (\pm 5, 0), \qquad
y\text{-intercepts: } (0, \pm 3)
}
$$

- **Semiaxis lengths:** $a = 5$ along the $x$-axis and $b = 3$ along the $y$-axis.
- **Coordinate intercepts:** $(-5, 0)$ and $(5, 0)$ on the $x$-axis; $(0, -3)$ and $(0, 3)$ on the $y$-axis.
- **Stretching direction:** The ellipse is more stretched along the **$x$-axis**, which is visible in the equation because the denominator $25$ under $x^2$ is larger than the denominator $9$ under $y^2$, giving $a = 5 > b = 3$.