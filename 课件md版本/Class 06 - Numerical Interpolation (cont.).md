---
title: "Class 6 — Numerical Interpolation (continued)"
source_pdf: "Numercial Analysis 1 - Class 6 - by Mansour.pdf"
slide_count: 64
unit: "(3/8) Numerical Interpolation"
---

# Numerical Analysis I · Class 6 — Numerical Interpolation (continued)

> **来源**：`Numercial Analysis 1 - Class 6 - by Mansour.pdf` · 64 张幻灯片
> **单元**：(3/8) Numerical Interpolation
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes |
| 4 | Class 5 review: what interpolation does |
| 5 | Class 5 review: two forms of one polynomial |
| 6 | Class 5 review: what controls the error |
| 7 | A practical question: motion between measurements |
| 8 | Why a straight line is insufficient |
| 9 | Hermite interpolation: values and slopes |
| 10 | Why two nodes lead to a cubic |
| 11 | Worked example: the four motion conditions |
| 12 | Worked example: solving for the coefficients |
| 13 | Worked example: checking all four conditions |
| 14 | The motion curve and the straight line |
| 15 | What the motion example does not guarantee |
| 16 | A reusable formula for any interval |
| 17 | The four cubic Hermite basis polynomials |
| 18 | Why these basis polynomials work |
| 19 | The cubic Hermite formula |
| 20 | Why the slope terms contain h |
| 21 | The motion example using the basis formula |
| 22 | In-class exercise: a moving carriage |
| 23 | Exercise solution: constructing the cubic |
| 24 | Exercise solution: evaluating and checking |
| 25 | More than two nodes |
| 26 | What a repeated node means |
| 27 | Why the derivative replaces the quotient |
| 28 | Worked example: repeated-node data |
| 29 | Worked example: completing the table |
| 30 | Worked example: reading the polynomial |
| 31 | Quick exercise: recognizing an exact result |
| 32 | Quick exercise: solution |
| 33 | Hermite interpolation error on one interval |
| 34 | An error bound that applies across the interval |
| 35 | Worked error example: estimating e^0.5 |
| 36 | Worked error example: estimate and certificate |
| 37 | In-class exercise: a Hermite error bound |
| 38 | Error exercise: solution |
| 39 | Several values, but no measured slopes |
| 40 | Piecewise interpolation and knots |
| 41 | Piecewise linear interpolation |
| 42 | A quick calculation with the straight lines |
| 43 | The corner at the middle point |
| 44 | Cubic splines |
| 45 | What must match at a join? |
| 46 | Natural endpoint conditions |
| 47 | Worked example: the two cubic pieces |
| 48 | The interval determines the formula |
| 49 | Worked example: position on the first interval |
| 50 | Worked example: position on the second interval |
| 51 | Checking the supplied data |
| 52 | Checking the smooth join |
| 53 | Checking the natural endpoints |
| 54 | Straight lines and the cubic spline |
| 55 | In-class exercise: a raised curve |
| 56 | Exercise solution: the two estimates |
| 57 | Exercise solution: the join |
| 58 | A smooth curve can overshoot |
| 59 | Choosing an interpolation approach |
| 60 | Interpolation follows measurement noise |
| 61 | Key references |
| 62 | Thanks for listening! |
| 63 | Today’s homework |
| 64 | Homework ②: evaluating a natural spline |

---

## Slide 1 · Numerical Analysis I

**Numerical Analysis I**

From Mathematical Theory to Engineering Computation

**Dr. Ahmed Al-Mansour**  
mansour@buaa.edu.cn \| Office: R1(2026)  
Hangzhou International Innovation Institute  
Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree  
Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c06/slides/slide-001.jpg)

---

## Slide 2 · Table of contents

- (1/8) Numerical Foundations: numerical errors, conditioning, convergence and stability
- (2/8) Nonlinear Equations: bisection, fixed-point iteration, Newton’s method, secant method
- (3/8) Numerical Interpolation: polynomial, Hermite, spline interpolations, and interpolation error
- (4/8) Least-Squares Approximation: with experimental-data fitting
- (5/8) Computational Data Fitting: computer-assisted experimental-data fitting and result evaluation
- (6/8) Differentiation and Integration: including composite quadrature and Gaussian quadrature
- (7/8) Linear Systems: including Gaussian elimination, LU factorization, Jacobi, and Gauss-Seidel
- (8/8) Numerical ODEs: including Euler and Runge-Kutta methods

[原页截图](assets/c06/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes

- Construct a cubic that matches two values and two slopes.
- Use a Hermite divided-difference table with repeated nodes
- Evaluate a supplied natural cubic spline and check its values, smoothness at the join, and endpoint conditions.
- Explain the natural endpoint condition and interpret the Hermite interpolation error bound under its stated assumptions.

[原页截图](assets/c06/slides/slide-003.jpg)

---

## Slide 4 · Class 5 review: what interpolation does

Given distinct nodes $x_0, \ldots, x_n$ and values $y_0, \ldots, y_n$, find $P_n$ with $P_n(x_i) = y_i$.

A node is an input location where a value is known.

There is one polynomial of degree at most $n$ satisfying these $n + 1$ value conditions.

> Matching the data exactly does not guarantee accuracy between the nodes.

[原页截图](assets/c06/slides/slide-004.jpg)

---

## Slide 5 · Class 5 review: two forms of one polynomial

Lagrange form uses basis polynomials that select individual data values.

Newton form uses divided differences and is convenient when a node is added.

For the same nodes and degree limit, both forms give the same polynomial.

$$P_2(x) = x^2 - 2x + 3$$

> For $(1, 2)$, $(2, 3)$, $(3, 6)$, both methods give $P_2(2.5) = 4.25$.

[原页截图](assets/c06/slides/slide-005.jpg)

---

## Slide 6 · Class 5 review: what controls the error

The interpolation remainder is $E(x) = |f(x) - P_n(x)|$.

Its size depends on a derivative of $f$ and the distances from $x$ to the nodes.

A high-degree polynomial can oscillate between nodes, especially near interval ends.

> Today: incorporate slopes when available, or use several low-degree pieces.

[原页截图](assets/c06/slides/slide-006.jpg)

---

## Slide 7 · A practical question: motion between measurements

A small carriage moves along a straight track. Position $s$ is measured in meters and time $t$ in seconds.

At $t = 0$, the carriage is at 0 m and at rest. At $t = 2$, it is at 1 m and at rest.

What smooth position curve could connect these two states?

| Time t (s) | Position s (m) | Velocity v (m/s) |
|---:|---:|---|
| 0 | 0 | 0 (Starts at rest) |
| 2 | 1 | 0 (Reaches the destination and stops) |

[原页截图](assets/c06/slides/slide-007.jpg)

---

## Slide 8 · Why a straight line is insufficient

The line through the two positions is $s(t) = t/2$.

Its velocity is $s'(t) = 1/2$ m/s at every time.

It matches both positions, but neither specified endpoint velocity.

$$s(t) = mt + b$$

$$\text{slope} = \frac{\text{change in position}}{\text{change in time}} = \frac{1 - 0}{2 - 0} = \frac{1}{2}$$

$$m = \frac{1}{2}, \qquad \text{and } b = 0, \qquad \text{then: } s(t) = \frac{t}{2}$$

> Position data alone do NOT determine endpoint slopes.

> The derivative supplies additional physical information.

[原页截图](assets/c06/slides/slide-008.jpg)

---

## Slide 9 · Hermite interpolation: values and slopes

Hermite interpolation constructs a polynomial that matches function values and specified derivatives.

Here, $y_i = f(x_i)$ is a value and $m_i = f'(x_i)$ is a slope.

For position as a function of time, the slope is velocity.

$$H(x_i) = y_i, \qquad H'(x_i) = m_i$$

> Lagrange uses values. Hermite can use values together with derivatives.

[原页截图](assets/c06/slides/slide-009.jpg)

---

## Slide 10 · Why two nodes lead to a cubic

Two endpoints supply two value conditions and two slope conditions.

Four independent conditions require four adjustable coefficients.

A polynomial of degree at most three has exactly four coefficients.

$$H(x) = a + bx + cx^2 + dx^3$$

> “Cubic Hermite” means degree at most 3, not necessarily exactly 3.

[原页截图](assets/c06/slides/slide-010.jpg)

---

## Slide 11 · Worked example: the four motion conditions

Let $s(t) = a + bt + ct^2 + dt^3$ for $0 \le t \le 2$.

Differentiate: $s'(t) = b + 2ct + 3dt^2$.

Apply the position and velocity requirements at both endpoints.

Mathematically:

$$s(0) = 0, \qquad s'(0) = 0, \qquad s(2) = 1, \qquad s'(2) = 0$$

> Start with the conditions before doing any algebra.

[原页截图](assets/c06/slides/slide-011.jpg)

---

## Slide 12 · Worked example: solving for the coefficients

At $t = 0$: $a = 0$ and $b = 0$.

At $t = 2$: $4c + 8d = 1$ and $4c + 12d = 0$.

Subtract the equations: $4d = -1$. Thus $d = -1/4$ and $c = 3/4$.

$$s(t) = \frac{3}{4}t^2 - \frac{1}{4}t^3$$

> The four physical conditions determine the polynomial.

[原页截图](assets/c06/slides/slide-012.jpg)

---

## Slide 13 · Worked example: checking all four conditions

$s(0) = 0$ and $s(2) = 3 - 2 = 1$ m.

$s'(t) = (3/2)t - (3/4)t^2$.

Therefore $s'(0) = 0$ and $s'(2) = 3 - 3 = 0$ m/s.

$$s(1) = 0.5\ \text{m}, \qquad s'(1) = 0.75\ \text{m/s}$$

> Check the derivatives as well as the function values.

[原页截图](assets/c06/slides/slide-013.jpg)

---

## Slide 14 · The motion curve and the straight line

- Both curves pass through the two positions.
- The cubic has horizontal endpoint tangents.
- The line has constant nonzero slope.

![Position versus time: cubic Hermite, straight line, and data](assets/c06/figures/fig-p014-01.png)

*Position $s$ (m) versus time $t$ (s): Cubic Hermite, Straight line, Data.*

> Identical endpoint positions can describe different motions.

[原页截图](assets/c06/slides/slide-014.jpg)

---

## Slide 15 · What the motion example does not guarantee

Acceleration is $s''(t) = 1.5 - 1.5t$, measured in m/s². *(From the previous example)*

The cubic has zero endpoint velocity but nonzero endpoint acceleration.

Joining it directly to a stationary segment creates an acceleration jump.

> If acceleration must also match, additional conditions and a higher degree may be needed.

[原页截图](assets/c06/slides/slide-015.jpg)

---

## Slide 16 · A reusable formula for any interval

Let $a$ and $b$ be the endpoints, with $a < b$. Define the interval length $h = b - a$.

Use the normalized coordinate $u = (x - a)/h$. Then $x = a$ gives $u = 0$, and $x = b$ gives $u = 1$.

Normalization lets us reuse the same four basis polynomials on every interval.

$$u = (x - a)/h, \qquad 0 \le u \le 1$$

> $u$ is dimensionless. $h$ has the same units as $x$.

[原页截图](assets/c06/slides/slide-016.jpg)

---

## Slide 17 · The four cubic Hermite basis polynomials

$A_0$ and $A_1$ carry the endpoint values. $B_0$ and $B_1$ carry the endpoint slopes.

These are fixed polynomial shapes, not additional unknowns.

| Basis | Formula | Role |
|---|---|---|
| $A_0(u)$ | $2u^3 - 3u^2 + 1$ | Supplies the starting position |
| $A_1(u)$ | $-2u^3 + 3u^2$ | Supplies the final position |
| $B_0(u)$ | $u^3 - 2u^2 + u$ | Supplies the starting slope |
| $B_1(u)$ | $u^3 - u^2$ | Supplies the final slope |

> The next slide shows why these four shapes are useful.

[原页截图](assets/c06/slides/slide-017.jpg)

---

## Slide 18 · Why these basis polynomials work

All slopes in this table are derivatives with respect to $u$.

| Basis | Value at 0 | Value at 1 | Slope at 0 | Slope at 1 |
|---|---:|---:|---:|---:|
| $A_0$ | 1 | 0 | 0 | 0 |
| $A_1$ | 0 | 1 | 0 | 0 |
| $B_0$ | 0 | 0 | 1 | 0 |
| $B_1$ | 0 | 0 | 0 | 1 |

> Each basis satisfies one condition and contributes zero to the other three.

[原页截图](assets/c06/slides/slide-018.jpg)

---

## Slide 19 · The cubic Hermite formula

The endpoint values are $y_0 = f(a)$, $y_1 = f(b)$. The endpoint slopes are $m_0 = f'(a)$, $m_1 = f'(b)$.

Use $u = (x - a)/h$, with $h = b - a$.

Each term multiplies a known datum by its corresponding basis polynomial.

$$H(x) = y_0 A_0(u) + y_1 A_1(u) + h m_0 B_0(u) + h m_1 B_1(u)$$

> The factors $h$ are necessary. They convert slopes into contributions with the units of $y$.

[原页截图](assets/c06/slides/slide-019.jpg)

---

## Slide 20 · Why the slope terms contain h

Because $u = (x - a)/h$, the chain rule gives $du/dx = 1/h$.

Differentiating $h m_0 B_0(u)$ with respect to $x$ gives $m_0 B_0'(u)$.

At $x = a$, $B_0'(0) = 1$. The contribution to $H'(a)$ is therefore exactly $m_0$.

$$\frac{d[hm_0B_0(u)]}{dx} = hm_0B_0'(u) \times (1/h)$$

> Without $h$, the endpoint slope would be scaled incorrectly.

[原页截图](assets/c06/slides/slide-020.jpg)

---

## Slide 21 · The motion example using the basis formula

Here $a = 0$, $b = 2$, $h = 2$ and $u = t/2$.

The data are $y_0 = 0$, $y_1 = 1$, $m_0 = 0$, $m_1 = 0$.

Only $A_1$ remains: $s(t) = -2(t/2)^3 + 3(t/2)^2$.

$$s(t) = (3/4)t^2 - (1/4)t^3$$

> The coefficient method and the basis formula describe the same cubic.

[原页截图](assets/c06/slides/slide-021.jpg)

---

## Slide 22 · In-class exercise: a moving carriage

At $t = 0$: position is 1 m and velocity is 1 m/s. At $t = 1$: position is 3 m and velocity is 0.

1. Write a cubic $s(t)$ and determine its four coefficients.
2. Estimate position and velocity at $t = 0.5$.
3. Check the four endpoint conditions.

> Work for 5 minutes. Use $s'(t)$ as the velocity.

[原页截图](assets/c06/slides/slide-022.jpg)

---

## Slide 23 · Exercise solution: constructing the cubic

Let $s(t) = a + bt + ct^2 + dt^3$. At $t = 0$, $a = 1$ and $b = 1$.

At $t = 1$, $c + d = 1$ and $2c + 3d = -1$.

Subtract twice the first equation from the second: $d = -3$, so $c = 4$.

$$s(t) = 1 + t + 4t^2 - 3t^3$$

> The values set the position. The derivatives set the direction and speed.

[原页截图](assets/c06/slides/slide-023.jpg)

---

## Slide 24 · Exercise solution: evaluating and checking

$s(0.5) = 1 + 0.5 + 4(0.25) - 3(0.125) = 2.125$ m.

$s'(t) = 1 + 8t - 9t^2$, so $s'(0.5) = 2.75$ m/s.

Checks: $s(0) = 1$, $s(1) = 3$, $s'(0) = 1$, $s'(1) = 0$.

> A large interior velocity can occur even when the endpoint velocity is zero.

[原页截图](assets/c06/slides/slide-024.jpg)

---

## Slide 25 · More than two nodes

Suppose values and first derivatives are known at $n + 1$ distinct nodes.

A unique polynomial of degree at most $2n + 1$ has $2n + 2$ conditions (so it has enough coefficients to satisfy them).

Repeated-node divided differences extend the Newton construction from Class 5.

> Two nodes (where $n = 1$) give degree at most 3. Three nodes ($n = 2$) give degree at most 5.

[原页截图](assets/c06/slides/slide-025.jpg)

---

## Slide 26 · What a repeated node means

List each node twice: $z_0 = x_0$, $z_1 = x_0$, $z_2 = x_1$, $z_3 = x_1$, and so on.

The repeated entry encodes derivative information at the same location.

It does not mean we divide by zero or measure the same value twice.

$$f[x_i, x_i] = f'(x_i)$$

> For a repeated-node first divided difference, use the given derivative. Otherwise, use the divided-difference recurrence.

[原页截图](assets/c06/slides/slide-026.jpg)

---

## Slide 27 · Why the derivative replaces the quotient

For a nonzero input change $\varepsilon$, $f[x, x + \varepsilon] = [f(x + \varepsilon) - f(x)]/\varepsilon$.

As $\varepsilon$ approaches zero, this quotient approaches the derivative $f'(x)$.

That limit defines the repeated-node divided difference.

$$\lim_{\varepsilon \to 0} f[x, x + \varepsilon] = f'(x)$$

> Repeated nodes connect Hermite interpolation directly to calculus.

[原页截图](assets/c06/slides/slide-027.jpg)

---

## Slide 28 · Worked example: repeated-node data

Use the carriage exercise: $f(0) = 1$, $f'(0) = 1$, $f(1) = 3$, $f'(1) = 0$.

The first differences are 1, 2 and 0.

| z | f(z) | First difference |
|---:|---:|---|
| 0 | 1 | — |
| 0 | 1 | 1 (given derivative) |
| 1 | 3 | $(3 - 1)/(1 - 0) = 2$ |
| 1 | 3 | 0 (given derivative) |

> Only the equal-node first differences require derivative values.

[原页截图](assets/c06/slides/slide-028.jpg)

---

## Slide 29 · Worked example: completing the table

Second differences: $(2 - 1)/(1 - 0) = 1$ and $(0 - 2)/(1 - 0) = -2$.

Third difference: $(-2 - 1)/(1 - 0) = -3$.

| z | f(z) | First | Second | Third |
|---:|---:|---:|---:|---:|
| 0 | 1 | — | — | — |
| 0 | 1 | 1 | — | — |
| 1 | 3 | 2 | 1 | — |
| 1 | 3 | 0 | −2 | −3 |

> Read the Newton coefficients along the diagonal: 1, 1, 1, −3.

[原页截图](assets/c06/slides/slide-029.jpg)

---

## Slide 30 · Worked example: reading the polynomial

With $z_0 = z_1 = 0$ and $z_2 = z_3 = 1$, the Newton products repeat the factor $x$.

$$H(x) = 1 + 1(x - 0) + 1(x - 0)^2 - 3(x - 0)^2(x - 1)$$

Expand the expression to compare it with the earlier result.

$$H(x) = 1 + x + 4x^2 - 3x^3$$

> The repeated-node table reproduces the cubic we already derived.

[原页截图](assets/c06/slides/slide-030.jpg)

---

## Slide 31 · Quick exercise: recognizing an exact result

Given $f(0) = 0$, $f'(0) = 0$, $f(1) = 1$ and $f'(1) = 2$:

1. Complete the table for repeated nodes 0, 0, 1, 1.
2. Construct $H(x)$. Is a nonzero cubic term required?

> Work for 2 minutes. Try to recognize a familiar polynomial first.

[原页截图](assets/c06/slides/slide-031.jpg)

---

## Slide 32 · Quick exercise: solution

First differences are 0, 1 and 2.

Second differences are 1 and 1. The third difference is 0.

The Newton coefficients are 0, 0, 1 and 0.

$$H(x) = x^2$$

> Degree at most three includes quadratics. More conditions do not force a nonzero cubic term.

[原页截图](assets/c06/slides/slide-032.jpg)

---

## Slide 33 · Hermite interpolation error on one interval

Assume $f$ has four continuous derivatives on $[a, b]$, and $H$ matches exact values and exact first derivatives at $a$ and $b$.

For each interior $x$, some unknown $\xi$ in $(a, b)$ satisfies the formula below.

The symbol $f^{(4)}$ means the fourth derivative. The factorial $4!$ equals 24.

$$f(x) - H(x) = \frac{f^{(4)}(\xi)}{24}(x - a)^2(x - b)^2$$

> Squared distance factors reflect the value and derivative conditions at each endpoint.

[原页截图](assets/c06/slides/slide-033.jpg)

---

## Slide 34 · An error bound that applies across the interval

Suppose $|f^{(4)}(x)| \le M_4$ on $[a, b]$. $M_4$ is an upper bound, not a fitted coefficient.

Let $h = b - a$. Inside the interval, $(x - a)(b - x) \le h^2/4$.

Squaring this product and dividing by 24 gives the bound.

$$|f(x) - H(x)| \le \frac{M_4 h^4}{384}$$

> For the same derivative bound, halving $h$ divides this upper bound by 16.

[原页截图](assets/c06/slides/slide-034.jpg)

---

## Slide 35 · Worked error example: estimating e^0.5

Use $f(x) = e^x$ on $[0, 1]$. Since $f'(x) = e^x$, both endpoint slopes are known.

The data are $y_0 = 1$, $y_1 = e$, $m_0 = 1$ and $m_1 = e$.

At $x = 0.5$, $h = 1$ and $u = 0.5$.

| $A_0$ | $A_1$ | $B_0$ | $B_1$ |
|---:|---:|---:|---:|
| $1/2$ | $1/2$ | $1/8$ | $-1/8$ |

> Use $e \approx 2.718281828$, retaining more digits during calculation.

[原页截图](assets/c06/slides/slide-035.jpg)

---

## Slide 36 · Worked error example: estimate and certificate

$H(0.5) = 1/2 + e/2 + 1/8 - e/8 = (5 + 3e)/8 \approx 1.644355686$.

Since $f^{(4)}(x) = e^x \le e$, choose $M_4 = e$. The bound is $e/384 \approx 0.007078859$.

Actual error: $e^{0.5} - H(0.5) \approx 0.004365585$, which is below the bound.

> The exact value is used only to check this teaching example. The bound does not require it.

[原页截图](assets/c06/slides/slide-036.jpg)

---

## Slide 37 · In-class exercise: a Hermite error bound

For $f(x) = \cos x$ on $[0, 0.4]$, let $H$ match the exact endpoint values and slopes. Angles are in radians.

1. Find $H(x)$.
2. Bound the error anywhere on the interval using $|f^{(4)}| \le 1$.
3. What happens to that bound if the interval length is halved?
4. Does the bound certify an absolute error below $10^{-4}$?

> Work for 5 minutes. Use the Hermite basis table; leave your answer in basis form without expanding.

[原页截图](assets/c06/slides/slide-037.jpg)

---

## Slide 38 · Error exercise: solution

Since $h = 0.4$ and $u = \dfrac{x}{0.4}$, then: $H(x) = A_0(u) + \cos(0.4)\,A_1(u) - 0.4\sin(0.4)\,B_1(u)$

As $h = 0.4$ and $M_4 = 1$, so the bound is $0.4^4/384$.

Since $0.4^4 = 0.0256$, the result is $0.0000666667 \approx 6.67 \times 10^{-5}$.

For $h = 0.2$, the bound is $4.1667 \times 10^{-6}$, sixteen times smaller.

Yes: $6.67 \times 10^{-5} < 10^{-4}$, provided the exact-data assumptions hold.

> A certificate needs both the numerical bound and the assumptions behind it.

[原页截图](assets/c06/slides/slide-038.jpg)

---

## Slide 39 · Several values, but no measured slopes

Hermite interpolation used positions and velocities.

Now suppose we know several values, but their slopes are unknown.

A cubic spline connects the values using several smooth polynomial pieces.

We will check what makes these pieces a valid spline.

> Today: use cubic pieces, evaluate them, and check their joins.

[原页截图](assets/c06/slides/slide-039.jpg)

---

## Slide 40 · Piecewise interpolation and knots

A knot is an $x$-location where polynomial pieces meet.

Data: $(0, 0)$, $(1, 1)$, $(2, 0)$.

First interval: $0 \le x \le 1$.

Second interval: $1 \le x \le 2$.

The interior knot is $x = 1$.

![Data points (0, 0), (1, 1), (2, 0) plotted as Value against x](assets/c06/figures/fig-p040-01.png)

*Data points for piecewise interpolation: Value versus $x$.*

> A knot is an $x$-location where polynomial pieces meet.

[原页截图](assets/c06/slides/slide-040.jpg)

---

## Slide 41 · Piecewise linear interpolation

On $[0, 1]$, the slope is $(1 - 0)/(1 - 0) = 1$.

$$L_0(x) = x, \qquad 0 \le x \le 1$$

On $[1, 2]$, the slope is $(0 - 1)/(2 - 1) = -1$.

$$L_1(x) = 2 - x, \qquad 1 \le x \le 2$$

> $b = 2$; $[2, 0]$ & $m = -1$

> Each straight line matches the two data points on its interval.

[原页截图](assets/c06/slides/slide-041.jpg)

---

## Slide 42 · A quick calculation with the straight lines

At $x = 0.5$, use the first interval:

$$L_0(0.5) = 0.5.$$

At $x = 1.5$, use the second interval:

$$L_1(1.5) = 2 - 1.5 = 0.5.$$

> The subscript selects the interval. It is not an iteration number.

[原页截图](assets/c06/slides/slide-042.jpg)

---

## Slide 43 · The corner at the middle point

Both pieces give $L(1) = 1$.

Left slope: $+1$.

Right slope: $-1$.

If $x$ represents time, a position curve like this has an abrupt velocity change.

![Straight-line pieces through the data points, with a corner at x = 1](assets/c06/figures/fig-p043-01.png)

*Value versus $x$: Straight lines and Data.*

> Matching the values alone does not ensure a smooth slope.

[原页截图](assets/c06/slides/slide-043.jpg)

---

## Slide 44 · Cubic splines

A cubic spline still passes through the supplied data.

Its pieces meet with matching first and second derivatives.

This gives a smooth connection at the interior knot.

![Cubic spline through the data points](assets/c06/figures/fig-p044-01.png)

*Value versus $x$: Cubic spline and Data.*

> Each interval has a polynomial of degree at most three.

[原页截图](assets/c06/slides/slide-044.jpg)

---

## Slide 45 · What must match at a join?

| At $x = 1$ | Required equality | For a position curve |
|---|---|---|
| Value | $S_0(1) = S_1(1)$ | Same position |
| First derivative | $S_0'(1) = S_1'(1)$ | Same velocity |
| Second derivative | $S_0''(1) = S_1''(1)$ | Same acceleration |

> Smoothness means agreement from the left and the right.

[原页截图](assets/c06/slides/slide-045.jpg)

---

## Slide 46 · Natural endpoint conditions

The data and smooth joins still leave two conditions to choose.

For a natural cubic spline, choose:

$$S''(0) = 0 \qquad \text{and} \qquad S''(2) = 0.$$

For position versus time, these conditions mean zero endpoint acceleration.

> Natural endpoints have zero second derivative. Their slopes may be nonzero.

[原页截图](assets/c06/slides/slide-046.jpg)

---

## Slide 47 · Worked example: the two cubic pieces

Data: $(0, 0)$, $(1, 1)$, $(2, 0)$. Natural endpoint conditions.

$$S_0(x) = 1.5x - 0.5x^3, \qquad 0 \le x \le 1$$

$$S_1(x) = 1 - 1.5(x - 1)^2 + 0.5(x - 1)^3, \qquad 1 \le x \le 2$$

$S(x)$ means the complete curve. $S_0$ and $S_1$ are its two pieces.

> Our task is to evaluate and verify them. You can also get them using the previous methods.

> We will verify the data, the smooth join, and the natural endpoints.

[原页截图](assets/c06/slides/slide-047.jpg)

---

## Slide 48 · The interval determines the formula

| Evaluation point | Its interval | Use |
|---|---|---|
| $x = 0.5$ | $[0, 1]$ | $S_0(x)$ |
| $x = 1.5$ | $[1, 2]$ | $S_1(x)$ |
| $x = 1$ | Shared endpoint | Either piece |

> At the shared knot, either piece must give the same value.

[原页截图](assets/c06/slides/slide-048.jpg)

---

## Slide 49 · Worked example: position on the first interval

Because 0.5 belongs to $[0, 1]$, use $S_0$.

$$
\begin{aligned}
S(0.5) &= 1.5(0.5) - 0.5(0.5)^3 \\
&= 0.75 - 0.5(0.125) \\
&= 0.75 - 0.0625 = 0.6875.
\end{aligned}
$$

> The spline estimate at $x = 0.5$ is 0.6875.

[原页截图](assets/c06/slides/slide-049.jpg)

---

## Slide 50 · Worked example: position on the second interval

Because 1.5 belongs to $[1, 2]$, use $S_1$. Here $x - 1 = 0.5$.

$$
\begin{aligned}
S(1.5) &= 1 - 1.5(0.5)^2 + 0.5(0.5)^3 \\
&= 1 - 0.375 + 0.0625 \\
&= 0.6875.
\end{aligned}
$$

> The offset $x - 1$ measures distance from the second interval’s left endpoint.

[原页截图](assets/c06/slides/slide-050.jpg)

---

## Slide 51 · Checking the supplied data

| Point | Substitution | Result |
|---|---|---:|
| $x = 0$ | $S_0(0) = 0 - 0$ | 0 |
| $x = 1$, left piece | $S_0(1) = 1.5 - 0.5$ | 1 |
| $x = 1$, right piece | $S_1(1) = 1 - 0 + 0$ | 1 |
| $x = 2$ | $S_1(2) = 1 - 1.5 + 0.5$ | 0 |

> Both formulas agree at the interior knot.

[原页截图](assets/c06/slides/slide-051.jpg)

---

## Slide 52 · Checking the smooth join

$$S_0'(x) = 1.5 - 1.5x^2 \qquad S_0''(x) = -3x$$

$$S_1'(x) = -3(x - 1) + 1.5(x - 1)^2$$

$$S_1''(x) = -3 + 3(x - 1)$$

| At $x = 1$ | First piece | Second piece |
|---|---:|---:|
| First derivative | $1.5 - 1.5 = 0$ | 0 |
| Second derivative | $-3$ | $-3$ |

> At $x = 1$, the value, first derivative, and second derivative all agree.

[原页截图](assets/c06/slides/slide-052.jpg)

---

## Slide 53 · Checking the natural endpoints

At the left endpoint: $S_0''(0) = -3(0) = 0$.

At the right endpoint: $S_1''(2) = -3 + 3(2 - 1) = 0$.

But the endpoint slopes are:

$$S_0'(0) = 1.5 \qquad \text{and} \qquad S_1'(2) = -1.5.$$

> Zero endpoint acceleration can coexist with nonzero endpoint velocity.

[原页截图](assets/c06/slides/slide-053.jpg)

---

## Slide 54 · Straight lines and the cubic spline

Both curves pass through all three data points.

At $x = 0.5$:

- Straight-line estimate: 0.5
- Spline estimate: 0.6875

![Linear interpolation and cubic spline compared with the data points](assets/c06/figures/fig-p054-01.png)

*Value versus $x$: Linear, Spline, Data.*

> The true function is unknown. Smoothness alone does not prove greater accuracy.

[原页截图](assets/c06/slides/slide-054.jpg)

---

## Slide 55 · In-class exercise: a raised curve

Data: $(0, 1)$, $(1, 2)$, $(2, 1)$. Use these natural spline pieces:

$$Q_0(x) = 1 + 1.5x - 0.5x^3, \qquad 0 \le x \le 1$$

$$Q_1(x) = 2 - 1.5(x - 1)^2 + 0.5(x - 1)^3, \qquad 1 \le x \le 2$$

> Prove them!

1. Find $Q(0.5)$ and $Q(1.5)$.
2. Check values and first derivatives at $x = 1$.

> Work for 5 minutes. Use the supplied pieces and show your substitutions.

[原页截图](assets/c06/slides/slide-055.jpg)

---

## Slide 56 · Exercise solution: the two estimates

$$
\begin{aligned}
Q(0.5) &= 1 + 1.5(0.5) - 0.5(0.5)^3 \\
&= 1 + 0.75 - 0.0625 = 1.6875.
\end{aligned}
$$

$$
\begin{aligned}
Q(1.5) &= 2 - 1.5(0.5)^2 + 0.5(0.5)^3 \\
&= 2 - 0.375 + 0.0625 = 1.6875.
\end{aligned}
$$

> Both estimates are 1.6875, exactly one above the earlier curve.

[原页截图](assets/c06/slides/slide-056.jpg)

---

## Slide 57 · Exercise solution: the join

$$Q_0'(x) = 1.5 - 1.5x^2$$

$$Q_1'(x) = -3(x - 1) + 1.5(x - 1)^2$$

| At x = 1 | From $Q_0$ | From $Q_1$ |
|---|---:|---:|
| Value | $1 + 1.5 - 0.5 = 2$ | 2 |
| First derivative | $1.5 - 1.5 = 0$ | 0 |
| Second derivative (extra check) | $-3$ | $-3$ |

> Adding a constant changes position but leaves derivatives unchanged.

[原页截图](assets/c06/slides/slide-057.jpg)

---

## Slide 58 · A smooth curve can overshoot

New data: $(0, 0)$, $(1, 2)$, $(3, 2)$.

On $[1, 3]$, the natural spline is:

$$S_1(x) = 2 + (4/3)(x - 1) - (x - 1)^2 + (x - 1)^3/6$$

At $x = 2$: $S(2) = 2 + 4/3 - 1 + 1/6 = 2.5$.

> A spline can exceed the measured range. Check whether that is physically reasonable.

[原页截图](assets/c06/slides/slide-058.jpg)

---

## Slide 59 · Choosing an interpolation approach

| Approach | Information and use |
|---|---|
| Lagrange / Newton | Values at distinct nodes. Two forms of the same global polynomial. |
| Cubic Hermite | Values and slopes. Match prescribed motion or other derivative data. |
| Cubic spline | Values plus endpoint conditions. Join low-degree pieces with matching first and second derivatives. |

> Reliable derivative data favor Hermite. Several values with smooth joins favor splines.

[原页截图](assets/c06/slides/slide-059.jpg)

---

## Slide 60 · Interpolation follows measurement noise

Interpolation passes through every supplied value, including its error.

A smooth spline does not automatically remove measurement noise.

For an underlying experimental trend, a fitted model may be more useful.

Before choosing a curve, ask: must it pass through every measurement?

> Next topic: least squares allows a controlled mismatch to noisy data.

[原页截图](assets/c06/slides/slide-060.jpg)

---

## Slide 61 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
- Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. Applied Numerical Methods with MATLAB for Engineers and Scientists. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
- Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
- Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c06/slides/slide-061.jpg)

---

## Slide 62 · Thanks for listening!

**Thanks for listening!**

**Q&A**

The class is over… but the numerical work continues — in your homework!

[原页截图](assets/c06/slides/slide-062.jpg)

---

## Slide 63 · Today’s homework

**① Homework 1: a Hermite motion profile**

A carriage moves from $s(0) = 0$ m to $s(2) = 4$ m.

Its endpoint velocities are $s'(0) = s'(2) = 1$ m/s.

1. Find the cubic using coefficients or the Hermite basis table.
2. Calculate position and velocity at $t = 1$.
3. Check all four endpoint conditions.
4. Explain why a straight line does not satisfy all the data.

> Construct the polynomial and retain the physical units.

[原页截图](assets/c06/slides/slide-063.jpg)

---

## Slide 64 · Homework ②: evaluating a natural spline

Data: $(0, 0)$, $(1, 2)$, $(2, 0)$. Use:

$$R_0(x) = 3x - x^3, \qquad 0 \le x \le 1$$

$$R_1(x) = 2 - 3(x - 1)^2 + (x - 1)^3, \qquad 1 \le x \le 2$$

1. Find $R(0.5)$ and $R(1.5)$.
2. Check the value and both derivatives at $x = 1$.
3. Verify the natural endpoints. Are the endpoint slopes zero?

> The formulas are supplied. Show how you select and check each piece.

[原页截图](assets/c06/slides/slide-064.jpg)

