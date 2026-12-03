# Exercise 13. Intersection of a Sphere and a Plane

## Given & Problem Statement

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Step 1: Mechanism

To find the intersection of a sphere and a plane, substitute the plane equation into the sphere equation.

The canonical equation of a sphere centered at the origin is:

$$
x^2+y^2+z^2=R^2
$$

A horizontal plane has the equation:

$$
z=c
$$

Substituting $z=c$ gives:

$$
x^2+y^2+c^2=R^2
$$

Rearranging:

$$
x^2+y^2=R^2-c^2
$$

This is the equation of a circle when the right-hand side is positive.

Three situations are possible:

- If $R^2-c^2>0$, the intersection is a circle.
- If $R^2-c^2=0$, the intersection is a single point.
- If $R^2-c^2<0$, there is no real intersection.

## Step-by-Step Solution

### Step 1.1: Identify the sphere's center and radius

The given equation is:

$$
x^2+y^2+z^2=25
$$

Compare it with the canonical sphere equation:

$$
(x-a)^2+(y-b)^2+(z-c)^2=R^2
$$

We obtain:

$$
a=0,\qquad b=0,\qquad c=0
$$

and:

$$
R^2=25
$$

Therefore, the center is:

$$
\boxed{O=(0,0,0)}
$$

The radius is:

$$
\boxed{R=5}
$$

### Step 1.2: Find the intersection with the plane $z=3$

The plane is:

$$
z=3
$$

Substitute $z=3$ into the sphere equation:

$$
x^2+y^2+3^2=25
$$

Simplify:

$$
x^2+y^2+9=25
$$

Move $9$ to the right-hand side:

$$
\boxed{x^2+y^2=16}
$$

This is the canonical equation of a circle.

Its center in the $xy$-plane is $(0,0)$, and its radius is:

$$
r^2=16
$$

$$
\boxed{r=4}
$$

Since the circle lies in the plane $z=3$, its center in three-dimensional space is:

$$
\boxed{C=(0,0,3)}
$$

Therefore, the intersection is a circle centered at $(0,0,3)$ with radius $4$.

### Step 1.3: Find points on the intersection circle

The intersection equation is:

$$
x^2+y^2=16
$$

Choose $y=0$:

$$
x^2=16
$$

$$
x=\pm4
$$

This gives two points:

$$
P_1=(4,0,3)
$$

$$
P_2=(-4,0,3)
$$

We can also choose $x=0$:

$$
y^2=16
$$

$$
y=\pm4
$$

This gives:

$$
P_3=(0,4,3)
$$

$$
P_4=(0,-4,3)
$$

### Step 1.4: Verify the points in the original sphere equation

**First point: $P_1=(4,0,3)$**

Substitute:

$$
4^2+0^2+3^2=25
$$

$$
16+0+9=25
$$

$$
\boxed{25=25}
$$

**Second point: $P_3=(0,4,3)$**

Substitute:

$$
0^2+4^2+3^2=25
$$

$$
0+16+9=25
$$

$$
\boxed{25=25}
$$

Both points belong to the sphere and lie in the plane $z=3$.

### Step 1.5: Describe the general intersection for $z=c$

Now consider an arbitrary horizontal plane:

$$
z=c
$$

Substitute into the original sphere equation:

$$
x^2+y^2+c^2=25
$$

Rearrange:

$$
\boxed{x^2+y^2=25-c^2}
$$

Compare this with the equation of a circle:

$$
x^2+y^2=r^2
$$

Therefore:

$$
r^2=25-c^2
$$

The radius is:

$$
\boxed{r=\sqrt{25-c^2}}
$$

However, the expression under the square root must be nonnegative for a real intersection to exist.

### Step 1.6: Examine the different cases

**Case 1: $\lvert c\rvert<5$**

In this case:

$$
25-c^2>0
$$

Therefore, the intersection is a circle with radius:

$$
\boxed{r=\sqrt{25-c^2}}
$$

For example, when $c=3$:

$$
r=\sqrt{25-9}
$$

$$
\boxed{r=4}
$$

When $c=0$:

$$
r=\sqrt{25}=5
$$

The largest circle occurs at the equatorial plane $z=0$.

**Case 2: $\lvert c\rvert=5$**

In this case:

$$
25-c^2=0
$$

Therefore:

$$
x^2+y^2=0
$$

The only solution is:

$$
x=0,\qquad y=0
$$

The intersection consists of a single point.

For $c=5$, the point is:

$$
(0,0,5)
$$

For $c=-5$, the point is:

$$
(0,0,-5)
$$

These are the top and bottom points of the sphere.

**Case 3: $\lvert c\rvert>5$**

In this case:

$$
25-c^2<0
$$

The equation requires the sum of two squares to equal a negative number:

$$
x^2+y^2=25-c^2
$$

This is impossible for real $x$ and $y$.

Therefore, no real intersection exists.

### Step 1.7: Make a qualitative sketch

The sphere has radius $5$ and is centered at the origin.

The plane $z=3$ cuts the sphere above its center, creating a circle with radius $4$.

```text
                    z
                    |
                .---+---.
             .-'    |    '-.
           .'       |       '.
          /         |         \
         |----------+----------|  z = 3
         |       circle        |
         |      radius 4       |
          \                   /
           '.               .'
             '-._________.-'
                    |
                    O
```

The sketch illustrates that the intersection circle becomes smaller as the horizontal plane moves toward the top or bottom of the sphere.

## Summary Table

| Feature | Result |
|---|---|
| Original sphere | $x^2+y^2+z^2=25$ |
| Sphere center | $(0,0,0)$ |
| Sphere radius | $5$ |
| Given plane | $z=3$ |
| Intersection equation | $x^2+y^2=16$ |
| Intersection center | $(0,0,3)$ |
| Intersection radius | $4$ |
| General cross-section $z=c$ | $x^2+y^2=25-c^2$ |
| For $\lvert c\rvert<5$ | Circle |
| For $\lvert c\rvert=5$ | Single point |
| For $\lvert c\rvert>5$ | No real intersection |

## Final Answer

The intersection of the sphere and the plane $z=3$ is:

$$
\boxed{x^2+y^2=16}
$$

Its center and radius are:

$$
\boxed{C=(0,0,3),\qquad r=4}
$$

For a general horizontal plane $z=c$, the intersection equation is:

$$
\boxed{x^2+y^2=25-c^2}
$$

The radius is:

$$
\boxed{r=\sqrt{25-c^2}}
$$

**Key points to remember:**

- For $\lvert c\rvert<5$, the intersection is a circle.
- For $\lvert c\rvert=5$, the intersection is a single point.
- For $\lvert c\rvert>5$, there is no real intersection.
- The largest circle occurs at $z=0$, with radius $5$.
- The intersection circles become smaller as the plane approaches the top or bottom of the sphere.

The essential idea is that a horizontal plane cuts a sphere in a circle whose radius depends on its distance from the sphere's center.