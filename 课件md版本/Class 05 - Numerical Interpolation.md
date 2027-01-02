---
title: "Class 5 — Numerical Interpolation"
source_pdf: "Numercial Analysis 1 - Class 5 - R3 - by Mansour.pdf"
slide_count: 75
unit: "(3/8) Numerical Interpolation"
---

# Numerical Analysis I · Class 5 — Numerical Interpolation

> **来源**：`Numercial Analysis 1 - Class 5 - R3 - by Mansour.pdf` · 75 张幻灯片
> **单元**：(3/8) Numerical Interpolation
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes |
| 4 | Review: Newton and secant |
| 5 | Review: a small residual needs interpretation |
| 6 | A new question: estimating between data |
| 7 | An engineering table with a missing value |
| 8 | The meaning of interpolation |
| 9 | Interpolation, extrapolation and fitting |
| 10 | Where interpolation is useful |
| 11 | The route through today’s methods |
| 12 | Linear interpolation: the geometry |
| 13 | Deriving the linear formula |
| 14 | Linear interpolation as a weighted average |
| 15 | Worked example: modulus at 30°C |
| 16 | Verification and interpretation |
| 17 | In-class exercise: sensor calibration |
| 18 | Exercise solution: calibration |
| 19 | Why (need) use a third point? |
| 20 | Polynomial degree and interpolation conditions |
| 21 | Existence and uniqueness |
| 22 | Why the interpolating polynomial is unique |
| 23 | A direct coefficient approach |
| 24 | Lagrange’s idea: one basis per data point |
| 25 | Constructing the first basis function |
| 26 | The other two basis functions |
| 27 | The basis functions at the nodes |
| 28 | The Lagrange basis curves |
| 29 | The general Lagrange formula |
| 30 | Worked example: three-point interpolation |
| 31 | Worked example: assemble the polynomial |
| 32 | Worked example: evaluation without expansion |
| 33 | Worked example: checks and comparison |
| 34 | In-class exercise: a quadratic interpolant |
| 35 | Exercise solution: the basis functions |
| 36 | Exercise solution: polynomial and estimate |
| 37 | Why introduce another polynomial form? |
| 38 | Newton’s form: adding corrections |
| 39 | First divided differences |
| 40 | Second divided differences |
| 41 | Why the second coefficient has this form |
| 42 | Worked example: first differences |
| 43 | Worked example: complete the table |
| 44 | Worked example: Newton polynomial |
| 45 | Higher-order divided differences |
| 46 | A new data point arrives |
| 47 | Updating the divided-difference table |
| 48 | The updated polynomial and its check |
| 49 | Nested evaluation of the Newton form |
| 50 | In-class exercise: unequal node spacing |
| 51 | Exercise solution: table and polynomial |
| 52 | Exercise solution: table and polynomial |
| 53 | Lagrange and Newton: what changes? |
| 54 | How accurate is the value between the data? |
| 55 | Worked example 1: temperature calibration |
| 56 | Calibration: calculation and actual error |
| 57 | The error is the vertical gap between curves |
| 58 | A simple bound for linear interpolation |
| 59 | Closer calibration points reduce this error |
| 60 | Worked example 2: position between readings |
| 61 | Position: calculation and actual error |
| 62 | A simple bound for quadratic interpolation |
| 63 | Extrapolation: the same formula, larger errors |
| 64 | Measurement error also affects the answer |
| 65 | In-class exercise: a square-root lookup table |
| 66 | Exercise solution: estimate, error and guarantee |
| 67 | What to report with an interpolated value |
| 68 | Check your understanding |
| 69 | Understanding check: answers |
| 70 | Key references |
| 71 | Thanks for listening! |
| 72 | Today’s homework |
| 73 | ② Homework 2: an error certificate |
| 74 | ③ Homework 3: adding a point and interpreting data |
| 75 | MATLAB and OriginPro |

---

## Slide 1 · Numerical Analysis I

From Mathematical Theory to Engineering Computation

**Dr. Ahmed Al-Mansour**

mansour@buaa.edu.cn | Office: R1(3116)

Hangzhou International Innovation Institute  
Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree

Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c05r3/slides/slide-001.jpg)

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

[原页截图](assets/c05r3/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes

- Construct an interpolating polynomial from tabulated values.
- Use Lagrange and Newton forms and explain their equivalence.
- Calculate an error bound when derivative information is available.
- Recognize the risks of high degree, noisy data and extrapolation.

[原页截图](assets/c05r3/slides/slide-003.jpg)

---

## Slide 4 · Review: Newton and secant

Last class: solve a known equation $f(x) = 0$ for an unknown input.

Newton uses a tangent slope $f'(x_n)$. Secant estimates the slope from two points.

Both can converge quickly near a simple root, but neither automatically preserves a bracket.

$$ \text{Newton:}\quad x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)} $$

> Slope information helped us locate a root.

[原页截图](assets/c05r3/slides/slide-004.jpg)

---

## Slide 5 · Review: a small residual needs interpretation

The residual is $f(x)$. The root error is $|x - r|$, where $f(r) = 0$.

If $|f'(t)| \ge m > 0$ between $x$ and $r$, then $|x - r| \le |f(x)|/m$.

For the spring, residual units were $N$ and displacement-error units were $m$.

> An accuracy claim needs assumptions and the correct units.

[原页截图](assets/c05r3/slides/slide-005.jpg)

---

## Slide 6 · A new question: estimating between data

Root finding: the equation is known and the required input is unknown.

Interpolation: values are known at selected inputs, but a value between them is missing.

Example: a material-property table gives $E$ at 20°C and 40°C. What is $E$ at 30°C?

> We now construct an approximate function from data.

[原页截图](assets/c05r3/slides/slide-006.jpg)

---

## Slide 7 · An engineering table with a missing value

Illustrative material data for teaching. $E$ is elastic modulus, a measure of stiffness.

We need $E$ at 30°C, inside the tabulated temperature range.

| Temperature T (°C) | Elastic modulus E (GPa) |
|---|---:|
| 20 | 210 |
| 30 | Unknown |
| 40 | 206 |

> These illustrative values do not represent a certified material dataset.

[原页截图](assets/c05r3/slides/slide-007.jpg)

---

## Slide 8 · The meaning of interpolation

An interpolant is a function that passes through the supplied data points.

A node is a known input, written $x_i$. Its supplied output is $y_i$.

$P(x)$ denotes our interpolating polynomial. The subscript $i$ labels a data point.

$$ P(x_i) = y_i \quad \text{at every supplied node} $$

> Passing through the nodes is the defining requirement.

[原页截图](assets/c05r3/slides/slide-008.jpg)

---

## Slide 9 · Interpolation, extrapolation and fitting

| Task | Meaning |
|---|---|
| Interpolation | Estimate inside the range of known inputs. |
| Extrapolation | Estimate outside that range. |
| Data fitting | Choose a trend that need not pass through every point. |

> Exact passage through measured data also reproduces their measurement errors.

[原页截图](assets/c05r3/slides/slide-009.jpg)

---

## Slide 10 · Where interpolation is useful

- Material properties tabulated against temperature or pressure.
- Calibration tables that convert a sensor reading into a physical quantity.
- Values of a costly simulation between previously computed inputs.
- Geometry or motion specified at discrete positions or times.

> The data and the intended use determine which interpolant is suitable.

[原页截图](assets/c05r3/slides/slide-010.jpg)

---

## Slide 11 · The route through today’s methods

Begin with a straight line through two points.

Use more points to construct a polynomial in Lagrange and Newton forms.

Then ask how far the polynomial may be from the underlying function.

Finally assess interpolation error, measurement uncertainty, and extrapolation.

> Next: the simplest interpolating polynomial.

[原页截图](assets/c05r3/slides/slide-011.jpg)

---

## Slide 12 · Linear interpolation: the geometry

![Linear interpolation: modulus E (GPa) against temperature T (°C), with an interpolating line through the known values](assets/c05r3/figures/fig-p012-01.png)

*Figure: Modulus E (GPa) against Temperature T (°C); legend: Interpolating line, Known values. The line passes through the known values at (20, 210) and (40, 206).*

Two distinct points determine one straight line.

The slope is the change in output divided by the change in input.

We use that slope to estimate the output change from a known point.

> The straight-line assumption applies over the selected interval.

[原页截图](assets/c05r3/slides/slide-012.jpg)

---

## Slide 13 · Deriving the linear formula

Let the known points be $(x_0, y_0)$ and $(x_1, y_1)$, with $x_0 \ne x_1$.

Their slope is $(y_1 - y_0)/(x_1 - x_0)$.

Starting from $y_0$, add slope multiplied by the distance $x - x_0$.

$$ P_1(x) = y_0 + \frac{x - x_0}{x_1 - x_0}(y_1 - y_0) $$

> The subscript 1 indicates degree at most one.

[原页截图](assets/c05r3/slides/slide-013.jpg)

---

## Slide 14 · Linear interpolation as a weighted average

Define $t = (x - x_0)/(x_1 - x_0)$, the fraction of the interval traversed.

Inside $[x_0, x_1]$, we have $0 \le t \le 1$.

The weights $1 - t$ and $t$ add to one. At the midpoint, each equals $1/2$.

$$ P_1(x) = (1 - t)y_0 + t y_1 $$

> Inside the interval, the linear estimate lies between the endpoint outputs.

[原页截图](assets/c05r3/slides/slide-014.jpg)

---

## Slide 15 · Worked example: modulus at 30°C

Known: $E(20) = 210$ GPa and $E(40) = 206$ GPa.

Interval fraction: $t = (30 - 20)/(40 - 20) = 0.5$.

Output change: $0.5(206 - 210) = -2$ GPa.

$$ E(30) \approx 210 - 2 = 208\ \text{GPa} $$

> The interpolating line gives 208 GPa. Physical accuracy needs more information.

[原页截图](assets/c05r3/slides/slide-015.jpg)

---

## Slide 16 · Verification and interpretation

At $T = 20^\circ\text{C}$, $t = 0$ and the formula returns $210\ \text{GPa}$.

At $T = 40^\circ\text{C}$, $t = 1$ and it returns $206\ \text{GPa}$.

At $T = 30^\circ\text{C}$, the estimate lies between the endpoint values.

Curvature or measurement uncertainty can make the actual modulus different.

> Node checks verify the construction, not the physical model.

[原页截图](assets/c05r3/slides/slide-016.jpg)

---

## Slide 17 · In-class exercise: sensor calibration

A calibration table gives the following two values. Assume linear variation.

1. Estimate temperature at a sensor output of 1.3 V.
2. Is estimating temperature at 2.2 V interpolation or extrapolation?

| Sensor output $V$ (V) | Temperature $T$ (°C) |
|---|---:|
| 1.0 | 20 |
| 1.5 | 45 |

> Student work: 3 minutes. Show the interval fraction and the units.

[原页截图](assets/c05r3/slides/slide-017.jpg)

---

## Slide 18 · Exercise solution: calibration

The interval fraction is $t = (1.3 - 1.0)/(1.5 - 1.0) = 0.6$.

The temperature change is $0.6(45 - 20) = 15^\circ\text{C}$.

At 2.2 V, the input lies outside $[1.0, 1.5]$, so the task is extrapolation.

$$ T(1.3) \approx 20 + 15 = 35^\circ\text{C} $$

> The same formula can extrapolate, but the data do not justify its trend there.

[原页截图](assets/c05r3/slides/slide-018.jpg)

---

## Slide 19 · Why (need) use a third point?

![A quadratic through three data points: value against x, with the data points marked](assets/c05r3/figures/fig-p019-01.png)

*Figure: Value against x; legend: Quadratic through three points, Data.*

A line captures a constant rate of change.

A third point can reveal that the rate changes across the interval.

A quadratic polynomial can represent this curvature while matching all three values.

> More information can justify a richer approximation.

[原页截图](assets/c05r3/slides/slide-019.jpg)

---

## Slide 20 · Polynomial degree and interpolation conditions

A degree-at-most-$n$ polynomial has $n + 1$ coefficients.

For $n = 2$: $P_2(x) = a_0 + a_1 x + a_2 x^2$ has three coefficients.

Each condition $P_2(x_i) = y_i$ gives one equation. Three distinct nodes determine them.

> Degree “at most” matters: collinear data may give a polynomial of degree one.

[原页截图](assets/c05r3/slides/slide-020.jpg)

---

## Slide 21 · Existence and uniqueness

For $n + 1$ distinct nodes and any supplied values, exactly one polynomial of degree at most $n$ interpolates them.

Distinct means no two node inputs are equal.

Repeated inputs with conflicting outputs cannot define a single-valued interpolant.

> Lagrange’s construction will establish existence explicitly.

[原页截图](assets/c05r3/slides/slide-021.jpg)

---

## Slide 22 · Why the interpolating polynomial is unique

Suppose $P$ and $Q$ both have degree at most $n$ and match the same $n + 1$ nodes.

Their difference $D = P - Q$ is zero at all those nodes.

A nonzero polynomial of degree at most $n$ cannot have $n + 1$ distinct roots.

Therefore, $D$ is identically zero, so $P$ and $Q$ are the same polynomial.

> Different expressions ($P$ and $Q$) can represent the same unique polynomial when $n$ is the same and both pass the same three points with distinct $x$-values.

[原页截图](assets/c05r3/slides/slide-022.jpg)

---

## Slide 23 · A direct coefficient approach

For $(1, 2), (2, 3), (3, 6)$, let $P_2(x) = a_0 + a_1 x + a_2 x^2$.

The three equations (based on the points) are: $a_0 + a_1 + a_2 = 2$; $a_0 + 2a_1 + 4a_2 = 3$; and $a_0 + 3a_1 + 9a_2 = 6$.

Solving gives $a_0 = 3$, $a_1 = -2$, $a_2 = 1$.

$$ P_2(x) = x^2 - 2x + 3 $$

> Lagrange provides a construction without solving this coefficient system.

[原页截图](assets/c05r3/slides/slide-023.jpg)

---

## Slide 24 · Lagrange’s idea: one basis per data point

A basis function is a building block used to construct the polynomial.

For node $x_i$, construct $L_i(x)$ equal to 1 at $x_i$ and 0 at every other node.

Then $y_i L_i(x)$ contributes $y_i$ at its own node and zero at the others.

> Adding these contributions reproduces all supplied values.

[原页截图](assets/c05r3/slides/slide-024.jpg)

---

## Slide 25 · Constructing the first basis function

Use nodes $x_0 = 1$, $x_1 = 2$ and $x_2 = 3$.

The numerator $(x - 2)(x - 3)$ is zero at the other two nodes.

At $x = 1$ it equals $(1 - 2)(1 - 3) = 2$. Divide by 2 to make its value one.

$$ L_0(x) = \frac{(x - 2)(x - 3)}{2} $$

> For the first Lagrange basis function, we focus on the first data point, where $x = 1$. We want this basis function to be zero at $x = 2$ and $x = 3$.

> Zeros select the other nodes. The denominator normalizes the chosen node.

[原页截图](assets/c05r3/slides/slide-025.jpg)

---

## Slide 26 · The other two basis functions

For $x_1 = 2$, the denominator is $(2 - 1)(2 - 3) = -1$.

Thus, $L_1(x) = -(x - 1)(x - 3)$.

For $x_2 = 3$, the denominator is $(3 - 1)(3 - 2) = 2$.

$$ L_2(x) = \frac{(x - 1)(x - 2)}{2} $$

> Check the sign of each denominator before simplifying.

[原页截图](assets/c05r3/slides/slide-026.jpg)

---

## Slide 27 · The basis functions at the nodes

| $x$ | $L_0(x)$ | $L_1(x)$ | $L_2(x)$ |
|---:|---:|---:|---:|
| 1 | 1 | 0 | 0 |
| 2 | 0 | 1 | 0 |
| 3 | 0 | 0 | 1 |

> At each node, exactly one contribution survives.

[原页截图](assets/c05r3/slides/slide-027.jpg)

---

## Slide 28 · The Lagrange basis curves

![Lagrange basis curves L0, L1 and L2 against x](assets/c05r3/figures/fig-p028-01.png)

*Figure: Basis value against x; legend: $L_0$, $L_1$, $L_2$.*

Each curve takes value one at its own node and zero at the other nodes.

Between nodes, a basis function can be negative.

The sum $L_0(x) + L_1(x) + L_2(x)$ equals one for every $x$.

> Higher-degree interpolation weights need not all be positive.

[原页截图](assets/c05r3/slides/slide-028.jpg)

---

## Slide 29 · The general Lagrange formula

The symbol $\prod$ means multiply the listed factors. The symbol $\sum$ means add the terms.

In $L_i$, include every node index $j$ except $j = i$. Distinct nodes keep denominators nonzero.

Here $i$ and $j$ label nodes from 0 to $n$.

$$ L_i(x) = \prod_{j \ne i} \frac{x - x_j}{x_i - x_j}, \qquad P_n(x) = \sum_{i=0}^{n} y_i L_i(x) $$

> At $x = x_k$, all terms vanish except $y_k L_k(x_k) = y_k$.

[原页截图](assets/c05r3/slides/slide-029.jpg)

---

## Slide 30 · Worked example: three-point interpolation

Given the following data, estimate the value at $x = 2.5$.

First construct the quadratic. Then evaluate it and verify the node values.

| Node index $i$ | $x_i$ | $y_i$ |
|---:|---:|---:|
| 0 | 1 | 2 |
| 1 | 2 | 3 |
| 2 | 3 | 6 |

> These data will also be used for Newton divided differences.

[原页截图](assets/c05r3/slides/slide-030.jpg)

---

## Slide 31 · Worked example: assemble the polynomial

Multiply each basis function by its supplied output.

$$ P_2(x) = 2L_0(x) + 3L_1(x) + 6L_2(x) $$

This gives $(x - 2)(x - 3) - 3(x - 1)(x - 3) + 3(x - 1)(x - 2)$.

$$ P_2(x) = x^2 - 2x + 3 $$

> The expanded form agrees with the coefficient calculation.

[原页截图](assets/c05r3/slides/slide-031.jpg)

---

## Slide 32 · Worked example: evaluation without expansion

At $x = 2.5$: $L_0 = (0.5)(-0.5)/2 = -0.125$.

$L_1 = -(1.5)(-0.5) = 0.75$ and $L_2 = (1.5)(0.5)/2 = 0.375$.

Their sum is $-0.125 + 0.75 + 0.375 = 1$.

$$ P_2(2.5) = 2(-0.125) + 3(0.75) + 6(0.375) = 4.25 $$

> You can evaluate the interpolant directly in its Lagrange form.

[原页截图](assets/c05r3/slides/slide-032.jpg)

---

## Slide 33 · Worked example: checks and comparison

![The quadratic through the three data points compared with the line through x = 2 and 3](assets/c05r3/figures/fig-p033-01.png)

*Figure: Value against x; legend: Quadratic, Line through x = 2 and 3.*

Node checks: $P_2(1) = 2$, $P_2(2) = 3$ and $P_2(3) = 6$.

The line through the last two points gives $3 + 0.5(6 - 3) = 4.5$.

The quadratic gives 4.25. These estimates use different amounts of data.

> The data alone do not tell us which estimate is closer to the underlying function.

[原页截图](assets/c05r3/slides/slide-033.jpg)

---

## Slide 34 · In-class exercise: a quadratic interpolant

Use the points $(0, 1)$, $(1, 2)$ and $(2, 5)$.

1. Write $L_0$, $L_1$ and $L_2$. Construct $P_2(x)$.
2. Estimate the value at $x = 1.5$.
3. Check the polynomial at all three nodes.

> Student work: 5 minutes. Keep the factored form until you need to expand.

[原页截图](assets/c05r3/slides/slide-034.jpg)

---

## Slide 35 · Exercise solution: the basis functions

$L_0(x) = \frac{(x - 1)(x - 2)}{(0 - 1)(0 - 2)} = \frac{(x - 1)(x - 2)}{2}$.

$L_1(x) = \frac{x(x - 2)}{(1 - 0)(1 - 2)} = -x(x - 2)$.

$L_2(x) = \frac{x(x - 1)}{(2 - 0)(2 - 1)} = \frac{x(x - 1)}{2}$.

> Each basis is one at its own node and zero at the other two.

[原页截图](assets/c05r3/slides/slide-035.jpg)

---

## Slide 36 · Exercise solution: polynomial and estimate

$P_2(x) = 1 \cdot L_0(x) + 2 \cdot L_1(x) + 5 \cdot L_2(x)$.

Expanding: $(x^2 - 3x + 2)/2 - 2x^2 + 4x + (5x^2 - 5x)/2$.

The $x$ terms cancel and the result is $x^2 + 1$.

$$ P_2(1.5) = 1.5^2 + 1 = 3.25 $$

> Checks: $P_2(0) = 1$, $P_2(1) = 2$ and $P_2(2) = 5$.

[原页截图](assets/c05r3/slides/slide-036.jpg)

---

## Slide 37 · Why introduce another polynomial form?

Lagrange explains interpolation clearly and treats the nodes symmetrically.

If a new data point arrives, its standard basis functions change.

Newton’s form organizes the same polynomial as *successive corrections*.

This makes adding a node and reusing earlier work more convenient.

> Newton interpolation is different from Newton’s root-finding method.

[原页截图](assets/c05r3/slides/slide-037.jpg)

---

## Slide 38 · Newton’s form: adding corrections

Begin with a constant $a_0$ that matches the first node.

Add $a_1(x - x_0)$. This term is zero at $x_0$, preserving the first match.

Add $a_2(x - x_0)(x - x_1)$. This preserves both earlier matches.

$$ P_2(x) = a_0 + a_1(x - x_0) + a_2(x - x_0)(x - x_1) $$

> Each new factor protects the nodes already matched.

[原页截图](assets/c05r3/slides/slide-038.jpg)

---

## Slide 39 · First divided differences

Define $f[x_i] = y_i$. Brackets here denote divided differences, not an interval.

For two nodes, divide the output difference by the input difference.

This is the slope of the line through the two data points.

$$ f[x_i, x_j] = \frac{y_j - y_i}{x_j - x_i} $$

> The first divided difference supplies the first correction coefficient.

[原页截图](assets/c05r3/slides/slide-039.jpg)

---

## Slide 40 · Second divided differences

Compare two first divided differences, then divide by the full input span.

This measures how the secant slopes change across three nodes.

For a quadratic, it equals the coefficient of $x^2$, not the second derivative itself.

$$ f[x_0, x_1, x_2] = \frac{f[x_1, x_2] - f[x_0, x_1]}{x_2 - x_0} $$

> For a quadratic $ax^2 + bx + c$, this divided difference equals $a$.

[原页截图](assets/c05r3/slides/slide-040.jpg)

---

## Slide 41 · Why the second coefficient has this form

For three nodes, $P_2(x_0) = a_0$ and the first slope is $a_1$.

On $[x_1, x_2]$, the average slope of the Newton polynomial is $a_1 + a_2(x_2 - x_0)$.

Subtract the first slope and divide by $x_2 - x_0$. This isolates $a_2$.

$$ a_2 = f[x_0, x_1, x_2] $$

> The denominator spans the first and last nodes used in that entry.

[原页截图](assets/c05r3/slides/slide-041.jpg)

---

## Slide 42 · Worked example: first differences

Reuse $(1, 2), (2, 3), (3, 6)$.

$f[1, 2] = (3 - 2)/(2 - 1) = 1$.

$f[2, 3] = (6 - 3)/(3 - 2) = 3$.

| $x_i$ | $y_i$ | First difference |
|---:|---:|---:|
| 1 | 2 | 1 |
| 2 | 3 | 3 |
| 3 | 6 |  |

> In this table, each entry starts at the node on its row.

[原页截图](assets/c05r3/slides/slide-042.jpg)

---

## Slide 43 · Worked example: complete the table

$f[1, 2, 3] = (3 - 1)/(3 - 1) = 1$.

Read the coefficients along the first row: 2, 1, 1.

| $x_i$ | $y_i$ | First difference | Second difference |
|---:|---:|---:|---:|
| 1 | 2 | 1 | 1 |
| 2 | 3 | 3 |  |
| 3 | 6 |  |  |

> Table orientation can vary between textbooks. Follow the labelled node spans.

[原页截图](assets/c05r3/slides/slide-043.jpg)

---

## Slide 44 · Worked example: Newton polynomial

Use $x_0 = 1$ and $x_1 = 2$ with coefficients 2, 1 and 1.

$P_2(x) = 2 + (x - 1) + (x - 1)(x - 2)$.

Expanding gives $x^2 - 2x + 3$, the same Lagrange polynomial.

$$ P_2(2.5) = 2 + 1.5 + 1.5(0.5) = 4.25 $$

> Uniqueness explains why the results agree.

[原页截图](assets/c05r3/slides/slide-044.jpg)

---

## Slide 45 · Higher-order divided differences

An order-$k$ entry uses $k + 1$ nodes. Here $k$ is the order of the difference.

Subtract adjacent entries of order $k - 1$.

Divide by the last input minus the first input in the node span.

$$ f[x_i, \dots, x_{i+k}] = \frac{f[x_{i+1}, \dots, x_{i+k}] - f[x_i, \dots, x_{i+k-1}]}{x_{i+k} - x_i} $$

> Use actual input spacings. The nodes need not be equally spaced.

[原页截图](assets/c05r3/slides/slide-045.jpg)

---

## Slide 46 · A new data point arrives

Add $(4, 13)$ to the original three points.

The old quadratic predicts $P_2(4) = 11$, so the new value requires a correction.

Multiply the correction by $(x - 1)(x - 2)(x - 3)$ to preserve the old nodes.

$$ P_3(x) = P_2(x) + a_3(x - 1)(x - 2)(x - 3) $$

> At $x = 4$, the required change is $13 - 11 = 2$.

[原页截图](assets/c05r3/slides/slide-046.jpg)

---

## Slide 47 · Updating the divided-difference table

The new entries are 7, then 2, then 1/3.

For example, $f[2, 3, 4] = (7 - 3)/(4 - 2) = 2$.

| $x_i$ | $y_i$ | Order 1 | Order 2 | Order 3 |
|---:|---:|---:|---:|---:|
| 1 | 2 | 1 | 1 | 1/3 |
| 2 | 3 | 3 | 2 |  |
| 3 | 6 | 7 |  |  |
| 4 | 13 |  |  |  |

> The existing coefficients remain 2, 1 and 1. The new coefficient is 1/3.

[原页截图](assets/c05r3/slides/slide-047.jpg)

---

## Slide 48 · The updated polynomial and its check

$P_3(x) = 2 + (x - 1) + (x - 1)(x - 2) + (x - 1)(x - 2)(x - 3)/3$.

At $x = 4$, the correction is $(3)(2)(1)/3 = 2$, so $P_3(4) = 13$.

At $x = 1$, 2 and 3, the correction is zero.

$$ P_3(2.5) = 4.25 + \frac{(1.5)(0.5)(-0.5)}{3} = 4.125 $$

> A new measurement can change the estimate between existing nodes.

[原页截图](assets/c05r3/slides/slide-048.jpg)

---

## Slide 49 · Nested evaluation of the Newton form

Factor the polynomial to reduce repeated multiplication.

For the quadratic, write $P_2(x) = 2 + (x - 1)[1 + (x - 2)]$.

At $x = 2.5$, evaluate from the inner brackets outward: 0.5, 1.5, then 4.25.

$$ P_3(x) = 2 + (x - 1)\{1 + (x - 2)[1 + (x - 3)/3]\} $$

> Nested multiplication evaluates the same polynomial efficiently.

[原页截图](assets/c05r3/slides/slide-049.jpg)

---

## Slide 50 · In-class exercise: unequal node spacing

Use $(0, 1), (1, 2), (3, 10)$.

1. Build the divided-difference table.
2. Construct $P_2(x)$ and estimate $P_2(2)$.
3. A new measurement gives $(4, 20)$. Extend the divided difference table and find corrected $P(2)$.

> Student work: 4 minutes. Use the node spacings rather than the row numbers.

[原页截图](assets/c05r3/slides/slide-050.jpg)

---

## Slide 51 · Exercise solution: table and polynomial

First differences: $(2 - 1)/(1 - 0) = 1$ and $(10 - 2)/(3 - 1) = 4$.

Second difference: $(4 - 1)/(3 - 0) = 1$.

| $x_i$ | $y_i$ | Order 1 | Order 2 |
|---:|---:|---:|---:|
| 0 | 1 | 1 | 1 |
| 1 | 2 | 4 |  |
| 3 | 10 |  |  |

> $P_2(x) = 1 + x + x(x - 1) = x^2 + 1$. Therefore, $P_2(2) = 5$.

[原页截图](assets/c05r3/slides/slide-051.jpg)

---

## Slide 52 · Exercise solution: table and polynomial

| $x_i$ | $y_i$ | Order 1 | Order 2 | Order 3 |
|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 1 | 1/4 |
| 1 | 2 | 4 | 2 |  |
| 3 | 10 | 10 |  |  |
| 4 | 20 |  |  |  |

> Can you find that $P_3(2) = 5 + \frac{1}{4}(2)(2 - 1)(2 - 3) = 4.5$.

[原页截图](assets/c05r3/slides/slide-052.jpg)

---

## Slide 53 · Lagrange and Newton: what changes?

| Feature | Lagrange form | Newton form |
|---|---|---|
| Polynomial | Same unique interpolant | Same unique interpolant |
| Construction | Weighted basis functions | Divided differences |
| New data point | Standard basis changes | Append a correction |
| Hand calculation | Convenient for few nodes | Organized table and nesting |

> Algebraic equivalence does not guarantee identical floating-point rounding.

[原页截图](assets/c05r3/slides/slide-053.jpg)

---

## Slide 54 · How accurate is the value between the data?

Newton and Lagrange give a polynomial $P(x)$ that matches the supplied values.

Between those points, $P(x)$ may differ from the underlying function $f(x)$.

When a reference value is available, we can calculate the actual error.

When it is unavailable, extra information can sometimes give an upper bound.

$$ \text{Absolute error } E(x) = |f(x) - P(x)| $$

> Matching every data point does not guarantee accuracy between the points.

[原页截图](assets/c05r3/slides/slide-054.jpg)

---

## Slide 55 · Worked example 1: temperature calibration

A sensor produces voltage $V$. Two exact calibration readings are available.

Estimate the temperature at $V = 2$ using a straight line.

For this example, the reference model is $T(V) = 20 + 5V^2$.

Use the model afterward to check the error in the interpolated temperature.

| Voltage V (V) | Temperature T (°C) |
|---|---:|
| 1 | 25 |
| 3 | 65 |

> The quadratic calibration model is an assumption for this example.

[原页截图](assets/c05r3/slides/slide-055.jpg)

---

## Slide 56 · Calibration: calculation and actual error

Fraction of the interval: $(2 - 1)/(3 - 1) = 1/2$.

Linear estimate: $P_1(2) = 25 + (1/2)(65 - 25) = 45^\circ\text{C}$.

Reference value: $T(2) = 20 + 5(2^2) = 40^\circ\text{C}$.

Absolute error: $E(2) = |40 - 45| = 5^\circ\text{C}$.

$$ P_1(2) = 45^\circ\text{C}, \quad \text{while } T(2) = 40^\circ\text{C} $$

> The straight line overestimates the reference temperature by 5 °C.

[原页截图](assets/c05r3/slides/slide-056.jpg)

---

## Slide 57 · The error is the vertical gap between curves

![Reference temperature T(V) and linear interpolant P1(V) against voltage V, with the error at V = 2 marked](assets/c05r3/figures/fig-p057-01.png)

*Figure: Temperature (°C) against Voltage V (V); legend: Reference $T(V)$, Linear $P_1(V)$, Error at $V = 2$, Data.*

The line and curve meet at $V = 1$ and $V = 3$.

At $V = 2$, the line gives 45 °C and the curve gives 40 °C.

The vertical separation is the 5 °C error.

> Zero error at the calibration points can coexist with error between them.

[原页截图](assets/c05r3/slides/slide-057.jpg)

---

## Slide 58 · A simple bound for linear interpolation

Assume exact endpoint data and a continuous second derivative on $[a, b]$.

Let $M_2$ be a number with $|f''(x)| \le M_2$ throughout $[a, b]$.

For this sensor: $a = 1$, $b = 3$, and $T''(V) = 10$, so $M_2 = 10$.

At $V = 2$: $E(2) \le (10/2)|(2 - 1)(2 - 3)| = 5^\circ\text{C}$.

$$ E(x) \le \frac{M_2}{2}|(x - a)(x - b)| \quad \text{for } x \in [a, b] $$

> An error bound is a maximum allowed by the assumptions, not usually the actual error.

[原页截图](assets/c05r3/slides/slide-058.jpg)

---

## Slide 59 · Closer calibration points reduce this error

Use $V = 1.5$ and 2.5 instead. The model gives $T = 31.25$ and $51.25^\circ\text{C}$.

$V = 2$ is the midpoint: $P_1(2) = (31.25 + 51.25)/2 = 41.25^\circ\text{C}$.

Actual error: $|40 - 41.25| = 1.25^\circ\text{C}$.

Bound: $E(2) \le (10/2)|(2 - 1.5)(2 - 2.5)| = 1.25^\circ\text{C}$.

$$ \text{Interval width halves: error changes from } 5^\circ\text{C} \text{ to } 1.25^\circ\text{C} $$

> At the midpoint, the linear error bound is $M_2 h^2/8$, where $h = b - a$.

[原页截图](assets/c05r3/slides/slide-059.jpg)

---

## Slide 60 · Worked example 2: position between readings

An illustrative motion model gives position $s(t) = t^3$ meters, with $t$ in seconds.

Exact readings: $(0, 0), (1, 1), (2, 8)$. Estimate $s(1.5)$ by a quadratic.

First divided differences: $(1 - 0)/(1 - 0) = 1$ and $(8 - 1)/(2 - 1) = 7$.

Second divided difference: $(7 - 1)/(2 - 0) = 3$.

$$ P_2(t) = 0 + t + 3t(t - 1) = 3t^2 - 2t $$

> A quadratic matches all three readings, but the reference motion is cubic.

[原页截图](assets/c05r3/slides/slide-060.jpg)

---

## Slide 61 · Position: calculation and actual error

Quadratic estimate: $P_2(1.5) = 3(1.5^2) - 2(1.5) = 3.75\ \text{m}$.

Reference position: $s(1.5) = 1.5^3 = 3.375\ \text{m}$.

Absolute error: $|3.375 - 3.75| = 0.375\ \text{m}$.

Percentage error: $(0.375/3.375) \times 100\% \approx 11.11\%$.

$$ E(1.5) = 0.375\ \text{m} = 37.5\ \text{cm} $$

> Matching three readings still leaves a substantial position error at $t = 1.5\ \text{s}$.

[原页截图](assets/c05r3/slides/slide-061.jpg)

---

## Slide 62 · A simple bound for quadratic interpolation

For exact data and a continuous third derivative, let $|f'''(x)| \le M_3$.

The bound must hold over the interval containing the nodes and target.

Here $s'''(t) = 6$, so $M_3 = 6$ and $3! = 6$.

Then: $E(1.5) \le (6/6)|(1.5 - 0)(1.5 - 1)(1.5 - 2)| = 0.375\ \text{m}$.

$$ E(x) \le \frac{M_3}{6}|(x - x_0)(x - x_1)(x - x_2)| $$

> The same idea works again: a derivative bound times distances to the data points.

[原页截图](assets/c05r3/slides/slide-062.jpg)

---

## Slide 63 · Extrapolation: the same formula, larger errors

The original sensor readings cover only $1 \le V \le 3$. The line is $P_1(V) = 20V + 5$.

Compare its predictions with the assumed reference $T(V) = 20 + 5V^2$.

| Target V | Linear estimate (°C) | Reference (°C) | Actual error (°C) |
|---|---:|---:|---:|
| 2 (inside) | 45 | 40 | 5 |
| 4 (outside) | 85 | 100 | 15 |
| 5 (outside) | 105 | 145 | 40 |

> An extrapolation needs evidence that the assumed relationship remains valid outside the data.

[原页截图](assets/c05r3/slides/slide-063.jpg)

---

## Slide 64 · Measurement error also affects the answer

Suppose each original temperature reading may contain an error up to $0.2^\circ\text{C}$.

At $V = 2$, linear interpolation averages the two readings.

If the reading errors are $\delta_1$ and $\delta_2$, the estimate changes by $(\delta_1 + \delta_2)/2$.

Its magnitude is at most $(0.2 + 0.2)/2 = 0.2^\circ\text{C}$.

$$ \text{Total error} \le \text{interpolation bound} + \text{data-error bound} = 5.2^\circ\text{C} $$

> This bound assumes exact voltages, the stated calibration model and negligible arithmetic error.

[原页截图](assets/c05r3/slides/slide-064.jpg)

---

## Slide 65 · In-class exercise: a square-root lookup table

Use $f(x) = \sqrt{x}$ and the two exact readings $(4, 2), (9, 3)$. Target: $x = 6.25$.

1. Find the linear estimate $P_1(6.25)$, then compare it with $\sqrt{6.25} = 2.5$.
2. Calculate the absolute error and the percentage error.
3. Prove that $|f''(x)| \le 1/32$ on $[4, 9]$, then calculate the linear error bound.
4. Does this bound guarantee an absolute error below 0.1?

> Student work: 4–5 minutes. Formula: $E(x) \le (M_2/2)|(x - a)(x - b)|$.

[原页截图](assets/c05r3/slides/slide-065.jpg)

---

## Slide 66 · Exercise solution: estimate, error and guarantee

Using Newton’s: $P_1(6.25) = 2 + [(6.25 - 4)/(9 - 4)](3 - 2) = 2.45$.

Actual error $= |2.5 - 2.45| = 0.05$. Percentage error $= (0.05/2.5)100\% = 2\%$.

Bound $= (1/64)|(2.25)(-2.75)| = 6.1875/64 \approx 0.09668$.

Because $0.09668 < 0.1$, the bound guarantees the required accuracy.

$$ \text{Actual error } 0.05 \le \text{error bound } 0.09668 < \text{tolerance } 0.1 $$

> The bound is larger than the actual error, yet it still answers the accuracy question.

[原页截图](assets/c05r3/slides/slide-066.jpg)

---

## Slide 67 · What to report with an interpolated value

With a reliable reference: report the estimate and its measured discrepancy.

With a derivative bound: report the estimate and a guaranteed maximum error.

With only data: a new-point check can reveal error, but cannot guarantee accuracy everywhere.

A change from $P_2(x)$ to $P_3(x)$ shows sensitivity to added data. It is not an error bound.

**Class 6: slope information and piecewise curves offer other interpolation choices**

> More points or a higher degree do NOT automatically give a smaller error.

[原页截图](assets/c05r3/slides/slide-067.jpg)

---

## Slide 68 · Check your understanding

1. Do Lagrange and Newton forms give different exact interpolating polynomials?
2. Does zero error at the nodes guarantee zero error between them?
3. How do we choose $M_2$ for the linear interpolation error bound?
4. If an error bound exceeds our tolerance, does that prove the actual error exceeds the tolerance?

> Discuss for 2 minutes, then justify each answer.

[原页截图](assets/c05r3/slides/slide-068.jpg)

---

## Slide 69 · Understanding check: answers

1. No. For the same distinct nodes and degree limit, uniqueness gives the same polynomial.
2. No. The remainder may be nonzero between nodes.
3. Choose a number $M_2$ such that $|f''(x)| \le M_2$.
4. No. It only means that this bound cannot guarantee the requested accuracy. The actual error may still be smaller.

> Constructing an interpolant and certifying its accuracy are different tasks.

[原页截图](assets/c05r3/slides/slide-069.jpg)

---

## Slide 70 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
- Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. Applied Numerical Methods with MATLAB for Engineers and Scientists. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
- Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
- Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c05r3/slides/slide-070.jpg)

---

## Slide 71 · Thanks for listening!

**Q&A**

The class is over… but the numerical work continues — in your homework!

[原页截图](assets/c05r3/slides/slide-071.jpg)

---

## Slide 72 · Today’s homework

**① Homework 1: a calibration polynomial**

Illustrative calibration data: $(V, T) = (0, 10), (1, 15), (2, 24)$, with $V$ in volts and $T$ in °C.

1. Construct the quadratic using Lagrange form.
2. Reconstruct it using a divided-difference table.
3. Estimate $T$ at $V = 1.5$ and verify all three node values.

> Show the calculation steps. No programming is required.

[原页截图](assets/c05r3/slides/slide-072.jpg)

---

## Slide 73 · ② Homework 2: an error certificate

Use $f(x) = \sqrt{x}$ with the exact points $(1, 1)$ and $(4, 2)$. Target: $x = 2.25$.

1. Find $P_1(2.25)$. Calculate the actual error using $\sqrt{2.25} = 1.5$.
2. Given $|f''(x)| \le 1/4$ on $[1, 4]$, calculate the linear error bound.
3. Compare both values with tolerance 0.1. Explain what the bound can certify.
4. Would an error bound above 0.1 prove that the actual error exceeds 0.1?

> Show the substitutions. Explain the difference between actual error and an upper bound.

[原页截图](assets/c05r3/slides/slide-073.jpg)

---

## Slide 74 · ③ Homework 3: adding a point and interpreting data

Add $(3, 37)$ to Homework 1. Extend the divided-difference table.

Does the polynomial need a nonzero cubic correction? Explain.

At $V = 1.5$, calculate the three quadratic Lagrange weights.

If every original temperature has error at most $0.1^\circ\text{C}$, bound the change in the quadratic estimate.

> Report the data-error bound separately from any interpolation error.

[原页截图](assets/c05r3/slides/slide-074.jpg)

---

## Slide 75 · MATLAB and OriginPro

Screenshots of the MATLAB and Origin/OriginPro websites, with red arrows highlighting the product names.

![MATLAB website](assets/c05r3/figures/fig-p075-01.png)

![Origin and OriginPro website](assets/c05r3/figures/fig-p075-02.png)

[原页截图](assets/c05r3/slides/slide-075.jpg)
