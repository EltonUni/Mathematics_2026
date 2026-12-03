# Exercise 8. Sphere

## Given & Problem Statement

Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Step 1: Mechanism

To reduce a general sphere equation to canonical form, use the method of **completing the square**.

The general canonical equation of a sphere is:

$$
(x-a)^2+(y-b)^2+(z-c)^2=R^2
$$

Where:
- $(a,b,c)$ is the center of the sphere.
- $R$ is the radius.

The method consists of three main steps:

1. Group the terms containing the same variable.
2. Complete the square for each variable.
3. Rearrange the equation into canonical form.

The coefficients of $x^2$, $y^2$, and $z^2$ must be equal for this equation to represent a sphere.

## Step-by-Step Solution

### Step 1.1: Group the variables

Start with the given equation:

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

Group the terms:

$$
(x^2-4x)+(y^2+2y)+(z^2-6z)=2
$$

### Step 1.2: Complete the square

Recall that:

$$
u^2+bu=
\left(u+\frac{b}{2}\right)^2-
\left(\frac{b}{2}\right)^2
$$

Apply this formula to each group.

For the $x$-terms:

$$
x^2-4x=(x-2)^2-4
$$

For the $y$-terms:

$$
y^2+2y=(y+1)^2-1
$$

For the $z$-terms:

$$
z^2-6z=(z-3)^2-9
$$

### Step 1.3: Substitute the completed squares

Substitute these expressions into the original equation:

$$
(x-2)^2-4+(y+1)^2-1+(z-3)^2-9=2
$$

Move the constants to the right-hand side:

$$
(x-2)^2+(y+1)^2+(z-3)^2
=2+4+1+9
$$

Simplify:

$$
(x-2)^2+(y+1)^2+(z-3)^2=16
$$

Therefore, the canonical form is:

$$
\boxed{(x-2)^2+(y+1)^2+(z-3)^2=16}
$$

### Step 1.4: Find the center and radius

Compare the obtained equation with the general canonical equation:

$$
(x-a)^2+(y-b)^2+(z-c)^2=R^2
$$

We obtain:

$$
a=2,\qquad b=-1,\qquad c=3
$$

The center is:

$$
\boxed{C=(2,-1,3)}
$$

For the radius:

$$
R^2=16
$$

$$
R=\sqrt{16}=4
$$

Therefore:

$$
\boxed{R=4}
$$

### Step 1.5: Find two points on the sphere

To find points on the sphere, start from its center and move a distance equal to the radius along a coordinate axis.

**Point 1: Move 4 units along the positive $x$-axis.**

Starting from the center:

$$
C=(2,-1,3)
$$

Add $4$ to the $x$-coordinate:

$$
P_1=(2+4,-1,3)
$$

$$
\boxed{P_1=(6,-1,3)}
$$

**Point 2: Move 4 units along the positive $z$-axis.**

Starting from the center:

$$
C=(2,-1,3)
$$

Add $4$ to the $z$-coordinate:

$$
P_2=(2,-1,3+4)
$$

$$
\boxed{P_2=(2,-1,7)}
$$

Both points should satisfy the sphere equation.

### Step 1.6: Verify the first point

Substitute $P_1=(6,-1,3)$ into the original equation:

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

$$
6^2+(-1)^2+3^2
-4(6)+2(-1)-6(3)-2=0
$$

Simplify:

$$
36+1+9-24-2-18-2=0
$$

$$
46-46=0
$$

$$
\boxed{0=0}
$$

The first point satisfies the original equation.

### Step 1.7: Verify the second point

Substitute $P_2=(2,-1,7)$ into the original equation:

$$
2^2+(-1)^2+7^2
-4(2)+2(-1)-6(7)-2=0
$$

Simplify:

$$
4+1+49-8-2-42-2=0
$$

$$
54-54=0
$$

$$
\boxed{0=0}
$$

The second point also satisfies the original equation.

Both points belong to the sphere.

## Summary Table

| Feature | Result |
|---|---|
| Original equation | $x^2+y^2+z^2-4x+2y-6z-2=0$ |
| Canonical equation | $(x-2)^2+(y+1)^2+(z-3)^2=16$ |
| Object | Sphere |
| Center | $(2,-1,3)$ |
| Radius | $4$ |
| First point | $(6,-1,3)$ |
| Second point | $(2,-1,7)$ |
| Verification | Both points satisfy the original equation |

## Final Answer

The canonical equation of the sphere is:

$$
\boxed{(x-2)^2+(y+1)^2+(z-3)^2=16}
$$

**Key results:**

- **Object:** Sphere.
- **Center:** $C=(2,-1,3)$.
- **Radius:** $R=4$.
- **First point:** $P_1=(6,-1,3)$.
- **Second point:** $P_2=(2,-1,7)$.
- **Verification:** Both points satisfy the original equation.

The completing-the-square method transforms the general equation into canonical form, allowing us to identify the sphere's center and radius directly.