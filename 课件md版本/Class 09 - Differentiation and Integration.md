---
title: "Class 9 — Differentiation and Integration"
source_pdf: "Numercial Analysis 1 - Class 9 - R1.pdf"
slide_count: 72
unit: "(6/8) Differentiation and Integration"
---

# Numerical Analysis I · Class 9 — Differentiation and Integration

> **来源**：`Numercial Analysis 1 - Class 9 - R1.pdf` · 72 张幻灯片
> **单元**：(6/8) Differentiation and Integration
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes |
| 4 | A brief review of Class 8 |
| 5 | From a fitted curve to a useful calculation |
| 6 | One dataset, two practical questions |
| 7 | Acceleration is a slope on this graph |
| 8 | The symbols in the difference formulas |
| 9 | Forward difference: use the next value |
| 10 | Backward difference: use the previous value |
| 11 | Central difference: use both sides |
| 12 | Worked example: the forward estimate |
| 13 | Worked example: backward and central |
| 14 | Which estimate is closest in this example? |
| 15 | Why does the central formula help? |
| 16 | Accuracy order describes the effect of h |
| 17 | A smaller step on a smooth known function |
| 18 | With measured data, smaller h can amplify noise |
| 19 | In-class exercise: velocity from position |
| 20 | Exercise solution: the one-sided estimates |
| 21 | Exercise solution: the central estimate |
| 22 | Which difference formula can I use? |
| 23 | From a local rate to an accumulated total |
| 24 | Why do we need numerical integration? |
| 25 | What do the integral symbols mean? |
| 26 | The area under velocity gives distance |
| 27 | The trapezoidal rule on one interval |
| 28 | Worked example: one large trapezoid |
| 29 | Composite means several smaller pieces |
| 30 | Counting intervals correctly |
| 31 | Why do the interior values get a factor of 2? |
| 32 | The composite trapezoidal rule |
| 33 | Worked example: all five velocity readings |
| 34 | Checking the distance against a known model |
| 35 | What happens when we halve the spacing? |
| 36 | If the measurements are not equally spaced |
| 37 | Engineering data: force, deformation and energy |
| 38 | In-class exercise: water delivered to a tank |
| 39 | Exercise solution: the trapezoidal volume |
| 40 | Could a curved segment improve the area? |
| 41 | Why are there three values in Simpson’s rule? |
| 42 | Simpson’s rule on one panel |
| 43 | Worked example: one Simpson panel |
| 44 | Combining two Simpson panels |
| 45 | The composite Simpson rule |
| 46 | Worked example: assign the Simpson weights |
| 47 | Worked example: calculate and interpret |
| 48 | Three checks before using composite Simpson |
| 49 | In-class exercise: assign the Simpson weights |
| 50 | A curved function where Simpson is not exact |
| 51 | Worked example: the full Simpson calculation |
| 52 | Comparing two rules on the same five values |
| 53 | Simpson accuracy when the spacing is halved |
| 54 | An error bound can certify an accuracy target |
| 55 | Worked bound: is an error below 0.02 guaranteed? |
| 56 | In-class exercise: a second estimate of the volume |
| 57 | Exercise solution: Simpson’s volume estimate |
| 58 | The two composite rules at a glance |
| 59 | What if we can choose where to evaluate? |
| 60 | The two-point rule on [−1, 1] |
| 61 | Why do the nodes involve 1/√3? |
| 62 | Moving from [−1, 1] to [a, b] |
| 63 | A usable two-point formula for any interval |
| 64 | Worked example: work done by a variable force |
| 65 | Worked example: nodes, values and work |
| 66 | Three rules on the same force model |
| 67 | In-class exercise: Gaussian nodes on a new interval |
| 68 | Exercise solution: the interval scale matters |
| 69 | Choosing a practical method |
| 70 | Key references |
| 71 | Thanks for listening! |
| 72 | Today’s homework |

---

## Slide 1 · Numerical Analysis I

**Numerical Analysis I**

From Mathematical Theory to Engineering Computation

**Dr. Ahmed Al-Mansour**

mansour@buaa.edu.cn | Office: R1(3116)

Hangzhou International Innovation Institute

Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree

Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c09/slides/slide-001.jpg)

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

[原页截图](assets/c09/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes

- Estimate a first derivative using forward, backward and central differences.
- Apply composite trapezoidal and Simpson rules to a small table.
- Use the two-point Gaussian rule on a specified interval.
- Check spacing, units and accuracy, then choose a suitable method.

[原页截图](assets/c09/slides/slide-003.jpg)

---

## Slide 4 · A brief review of Class 8

We used software to fit a line or a quadratic curve to experimental data.

The fitted value $\hat{y}$ predicts the measured quantity. Residuals $y - \hat{y}$ show the disagreement.

$SSE$, $RMSE$ and $R^2$ help evaluate a fit. A graph and residual plot help reveal a poor model.

> Today we use numerical values to calculate new physical quantities.

[原页截图](assets/c09/slides/slide-004.jpg)

---

## Slide 5 · From a fitted curve to a useful calculation

Position $s(t)$ gives velocity through its slope: $v(t) = s'(t)$.

Velocity $v(t)$ gives displacement through its accumulated area.

We may have a formula, a simulation, or only a table of measurements.

![Velocity model and samples: velocity v (m/s) versus time t (s)](assets/c09/figures/fig-p005-01.png)

> A numerical method can work with values even when symbolic calculus is unavailable.

[原页截图](assets/c09/slides/slide-005.jpg)

---

## Slide 6 · One dataset, two practical questions

A vehicle travels in one direction. Its velocity is sampled every second.

Question 1: what is its acceleration at t = 2 s?

Question 2: how far does it travel from 0 to 4 s?

| Time $t$ (s) | 0 | 1 | 2 | 3 | 4 |
|---:|---:|---:|---:|---:|---:|
| Velocity $v$ (m/s) | 2 | 5 | 10 | 17 | 26 |

> Velocity stays positive here, so displacement and distance are the same.

[原页截图](assets/c09/slides/slide-006.jpg)

---

## Slide 7 · Acceleration is a slope on this graph

This reuses the idea of a secant slope from root-finding.

At $t = 2$ s, acceleration is $v'(2)$.

A secant joins two sampled values. Its slope estimates the tangent slope.

Slope units: $(m/s) \div s = m/s^2$.

![Velocity curve, secant, tangent at t = 2, and samples: velocity v (m/s) versus time t (s)](assets/c09/figures/fig-p007-01.png)

[原页截图](assets/c09/slides/slide-007.jpg)

---

## Slide 8 · The symbols in the difference formulas

$x$ is the location where we want the derivative. In a time problem, replace $x$ by $t$.

$h$ is the positive spacing between **neighboring** input values.

$f(x - h)$, $f(x)$, and $f(x + h)$ are the values just before, at, and just after $x$.

$$x - h \qquad x \qquad x + h$$

> For the vehicle at $t = 2$ s with $h = 1$ s, use $v(1)$, $v(2)$ and $v(3)$.

[原页截图](assets/c09/slides/slide-008.jpg)

---

## Slide 9 · Forward difference: use the next value

The derivative is the limit of a slope as the spacing tends to zero.

Numerically, use a finite positive h and the value after $x$.

This is useful at the beginning of a table, where no earlier value is available.

$$f'(x) \approx [f(x + h) - f(x)] / h$$

> Subtract the values, then divide by their input spacing.

[原页截图](assets/c09/slides/slide-009.jpg)

---

## Slide 10 · Backward difference: use the previous value

Use the value at $x$ and the value immediately before it.

This is useful at the end of a table, or when only earlier measurements are available.

Keep the numerator and denominator in the same order.

$$f'(x) \approx [f(x) - f(x - h)] / h$$

> “Backward” describes which data we use. It does not mean the slope is negative.

[原页截图](assets/c09/slides/slide-010.jpg)

---

## Slide 11 · Central difference: use both sides

Use one point before $x$ and one point after $x$.

Those two points are $2h$ apart, so the denominator is $2h$.

For a **smooth** function with accurate values, symmetry usually **improves accuracy**.

$$f'(x) \approx [f(x + h) - f(x - h)] / (2h)$$

> The formula needs data on both sides of the location.

[原页截图](assets/c09/slides/slide-011.jpg)

---

## Slide 12 · Worked example: the forward estimate

We want acceleration at $t = 2$ s. Use $h = 1$ s.

The required values are $v(2) = 10$ m/s and $v(3) = 17$ m/s.

The velocity increases by 7 m/s over a 1 s interval.

$$v'(2) \approx [17 - 10] / 1 = 7\ \text{m/s}^2$$

> The forward estimate of acceleration is **$7\ \text{m/s}^2$**.

[原页截图](assets/c09/slides/slide-012.jpg)

---

## Slide 13 · Worked example: backward and central

Backward: use $v(1) = 5$ and $v(2) = 10$.

$v'(2) \approx (10 - 5)/1 = 5$ m/s².

Central: use $v(1) = 5$ and $v(3) = 17$.

The time difference is $3 - 1 = 2$ s.

The three formulas need not give identical estimates at a finite spacing.

$$v'(2) \approx [17 - 5] / 2 = 6\ \text{m/s}^2$$

> The central estimate uses a symmetric interval around $t = 2$ s.

[原页截图](assets/c09/slides/slide-013.jpg)

---

## Slide 14 · Which estimate is closest in this example?

For checking only, the data come from $v(t) = t^2 + 2t + 2$.

Therefore $v'(t) = 2t + 2$ and $v'(2) = 6$ m/s².

| Method | Estimate (m/s²) | Absolute error (m/s²) |
|---|---|---:|
| Forward | 7 | $\lvert 7 - 6 \rvert = 1$ |
| Backward | 5 | $\lvert 5 - 6 \rvert = 1$ |
| Central | 6 | $\lvert 6 - 6 \rvert = 0$ |

> Central difference is exact for this quadratic model, in exact arithmetic.

[原页截图](assets/c09/slides/slide-014.jpg)

---

## Slide 15 · Why does the central formula help?

Recall Taylor’s idea from Class 1: nearby values can be expanded around $x$.

$$f(x + h) = f(x) + h f'(x) + h^2 f''(x)/2 + \text{higher terms.}$$

$$f(x - h) = f(x) - h f'(x) + h^2 f''(x)/2 + \text{higher terms.}$$

Subtract: the constant and $h^2$ terms cancel. Dividing by $2h$ leaves $f'(x)$ with an error of order $h^2$.

> Using symmetric points cancels the leading curvature contribution.

[原页截图](assets/c09/slides/slide-015.jpg)

---

## Slide 16 · Accuracy order describes the effect of h

| Formula | Typical truncation error | If $h$ is halved |
|---|---|---|
| Forward | Order $h$, written $O(h)$ | Error becomes about 1/2 |
| Backward | Order $h$, written $O(h)$ | Error becomes about 1/2 |
| Central | Order $h^2$, written $O(h^2)$ | Error becomes about 1/4 |

> These trends assume a sufficiently smooth function and small data or rounding errors.

[原页截图](assets/c09/slides/slide-016.jpg)

---

## Slide 17 · A smaller step on a smooth known function

Let $f(x) = x^3$. We estimate $f'(2)$, whose exact value is 12.

Central formula: $[(2 + h)^3 - (2 - h)^3]/(2h) = 12 + h^2$.

| $h$ | Central estimate | Absolute error |
|---:|---:|---:|
| 1 | 13 | 1 |
| 0.5 | 12.25 | 0.25 |
| 0.25 | 12.0625 | 0.0625 |

> So, smaller $h$ helps all three, with central usually improving faster.

[原页截图](assets/c09/slides/slide-017.jpg)

---

## Slide 18 · With measured data, smaller h can amplify noise

Suppose each velocity measurement may be wrong by at most 0.01 m/s.

In a forward difference, subtracting two readings can create an error of up to 0.02 m/s in the numerator.

| Spacing $h$ | Maximum contribution from reading errors |
|---|---|
| 0.1 s | $0.02 / 0.1 = 0.2$ m/s² |
| 0.01 s | $0.02 / 0.01 = 2$ m/s² |

> Choose a spacing small enough to follow the curve accurately, but large enough that measurement errors do not dominate the calculated difference.

[原页截图](assets/c09/slides/slide-018.jpg)

---

## Slide 19 · In-class exercise: velocity from position

A moving object has the following position measurements. Use $h = 1$ s.

At $t = 2$ s, estimate velocity using forward, backward and central differences.

For comparison, find the reference model {hint: $s(t) = t^3$, so $s'(2) = 12$ m/s}.

| $t$ (s) | 0 | 1 | 2 | 3 | 4 |
|---:|---:|---:|---:|---:|---:|
| $s$ (m) | 0 | 1 | 8 | 27 | 64 |

> Work for 3 minutes. Show the two positions and the time difference for each estimate.

[原页截图](assets/c09/slides/slide-019.jpg)

---

## Slide 20 · Exercise solution: the one-sided estimates

Forward: $s(3) = 27$ m and $s(2) = 8$ m.

$s'(2) \approx (27 - 8)/(3 - 2) = 19$ m/s.

Backward: $s(2) = 8$ m and $s(1) = 1$ m.

$s'(2) \approx (8 - 1)/(2 - 1) = 7$ m/s.

Against the reference 12 m/s, the absolute errors are 7 m/s and 5 m/s.

> Both formulas use a one-second interval, but on opposite sides of $t = 2$ s.

[原页截图](assets/c09/slides/slide-020.jpg)

---

## Slide 21 · Exercise solution: the central estimate

Use the two positions on either side of $t = 2$ s: $s(1) = 1$ and $s(3) = 27$.

$s'(2) \approx (27 - 1)/(3 - 1) = 26/2 = 13$ m/s.

Absolute error = $|13 - 12| = 1$ m/s.

Central is closest here, but it is not exact for this cubic.

> The “$2h$” in the denominator is the full distance between the selected inputs.

[原页截图](assets/c09/slides/slide-021.jpg)

---

## Slide 22 · Which difference formula can I use?

| Situation | Simple choice | Check before calculating |
|---|---|---|
| Beginning of a table | Forward | The next value is available |
| End of a table | Backward | The previous value is available |
| Interior of a table | Central | The two distances are equal |
| Noisy measurements | Interpret with care | A small h may amplify noise |

> First identify the location and the available neighboring values.

[原页截图](assets/c09/slides/slide-022.jpg)

---

## Slide 23 · From a local rate to an accumulated total

A derivative answers a local question: how fast is the quantity **changing** near this point?

An integral answers a total question: how much **accumulates** over an interval?

We now return to the vehicle data and calculate its travel distance from 0 to 4 s.

> Differentiation uses a difference divided by spacing. Integration adds contributions over spacing.

[原页截图](assets/c09/slides/slide-023.jpg)

---

## Slide 24 · Why do we need numerical integration?

A flow meter records litres per minute. We need the *total litres* delivered.

A sensor records velocity. We need the *distance* or *displacement*.

A force model depends on displacement. We need the *work done*.

A formula may be **difficult to integrate**, or only sampled values may be available.

> Numerical integration estimates a definite integral from function values.

[原页截图](assets/c09/slides/slide-024.jpg)

---

## Slide 25 · What do the integral symbols mean?

$I$ denotes the total we want. $a$ and $b$ are the start and end of the interval.

$f(x)$ is the quantity being accumulated. $dx$ indicates integration with respect to $x$.

For the vehicle: $f$ becomes $v$, $x$ becomes $t$, $a = 0$ s and $b = 4$ s.

Because $v(t) \ge 0$ here, the integral is the distance travelled.

$$I = \int_a^b f(x)\,dx$$

> Units of $I$ = units of $f$ × units of $x$.

[原页截图](assets/c09/slides/slide-025.jpg)

---

## Slide 26 · The area under velocity gives distance

A short interval contributes approximately velocity × time.

Adding these contributions estimates the entire area under the curve.

A straight segment gives a trapezoid that is easy to integrate.

![Velocity curve, sampled values, and trapezoid outlines: velocity v (m/s) versus time t (s)](assets/c09/figures/fig-p026-01.png)

> The graph motivates the rule. The formula will add the trapezoid areas.

[原页截图](assets/c09/slides/slide-026.jpg)

---

## Slide 27 · The trapezoidal rule on one interval

Join the endpoint values $f(a)$ and $f(b)$ by a straight line.

A trapezoid has area = width × average of its two heights.

$T$ denotes the trapezoidal approximation to the integral $I$.

$$T = (b - a)[f(a) + f(b)] / 2$$

> This is the integral of a linear interpolant, which connects to Class 5.

[原页截图](assets/c09/slides/slide-027.jpg)

---

## Slide 28 · Worked example: one large trapezoid

Use only the vehicle’s endpoint velocities: $v(0) = 2$ and $v(4) = 26$ m/s.

Width = 4 s. Average endpoint velocity = $(2 + 26)/2 = 14$ m/s.

The straight endpoint line misses the curvature visible in the measurements.

$$T = 4(2 + 26)/2 = 56\ \text{m}$$

> The single-trapezoid estimate is 56 m. We can use the intermediate data to improve it.

[原页截图](assets/c09/slides/slide-028.jpg)

---

## Slide 29 · Composite means several smaller pieces

Use every neighboring pair of readings instead of only the two endpoints.

Each straight segment follows the curve over a shorter interval.

Add the areas of all the small trapezoids.

![Reference curve, small trapezoids, and one large trapezoid: velocity v (m/s) versus time t (s)](assets/c09/figures/fig-p029-01.png)

> The composite rule repeats the same simple rule across the interval.

[原页截图](assets/c09/slides/slide-029.jpg)

---

## Slide 30 · Counting intervals correctly

Divide $[a, b]$ into $n$ equal subintervals. There are $n + 1$ sample points.

The spacing is $h = (b - a)/n$. Write $x_i = a + ih$ and $f_i = f(x_i)$.

| Index $i$ | 0 | 1 | 2 | 3 | 4 |
|---:|---:|---:|---:|---:|---:|
| Input $x_i = t_i$ | 0 | 1 | 2 | 3 | 4 |
| Value $f_i = v(t_i)$ | 2 | 5 | 10 | 17 | 26 |

> Five points form four subintervals, so the vehicle example has $n = 4$ and $h = 1$ s.

[原页截图](assets/c09/slides/slide-030.jpg)

---

## Slide 31 · Why do the interior values get a factor of 2?

For four subintervals, add their four trapezoid areas:

$$(h/2)(f_0 + f_1) + (h/2)(f_1 + f_2) + (h/2)(f_2 + f_3) + (h/2)(f_3 + f_4)$$

Each interior value belongs to two neighboring trapezoids. Each endpoint belongs to only one.

$$T = (h/2)[f_0 + 2f_1 + 2f_2 + 2f_3 + f_4]$$

> The factors count how many times each value enters the sum.

[原页截图](assets/c09/slides/slide-031.jpg)

---

## Slide 32 · The composite trapezoidal rule

For equally spaced data, take the two endpoints once and every interior value twice.

Multiply the weighted total by $h/2$.

The dots mean “continue with every interior value up to $f_{n-1}$.”

$$T = (h/2)[f_0 + 2f_1 + \cdots + 2f_{n-1} + f_n]$$

> Weights: 1 at each endpoint and 2 at every interior point.

[原页截图](assets/c09/slides/slide-032.jpg)

---

## Slide 33 · Worked example: all five velocity readings

Here $h = 1$ s. The interior readings sum to $5 + 10 + 17 = 32$ m/s.

Weighted *total* = $2 + 2(32) + 26 = 92$ m/s.

Multiply by $h/2 = 1/2$ s to obtain a distance.

$$T = (1/2)[2 + 2(5 + 10 + 17) + 26] = 46\ \text{m}$$

> The composite trapezoidal estimate is **46 m**.

[原页截图](assets/c09/slides/slide-033.jpg)

---

## Slide 34 · Checking the distance against a known model

For this teaching dataset, $v(t) = t^2 + 2t + 2$.

Exact distance $= [t^3/3 + t^2 + 2t]$ from 0 to 4 $= 64/3 + 16 + 8 \approx 45.333333$ m.

| Approximation | Distance (m) | Absolute error (m) |
|---|---:|---:|
| One trapezoid | 56 | 10.666667 |
| Four trapezoids | 46 | 0.666667 |

> Intermediate samples reduce the error here, but an estimate is still an approximation.

[原页截图](assets/c09/slides/slide-034.jpg)

---

## Slide 35 · What happens when we halve the spacing?

Use the same smooth model $v(t) = t^2 + 2t + 2$ on $[0, 4]$.

Extra sample values are evaluated from the model.

| Subintervals $n$ | Spacing $h$ | $T$ (m) | Absolute error (m) |
|---:|---:|---:|---:|
| 1 | 4 | 56 | 10.666667 |
| 2 | 2 | 48 | 2.666667 |
| 4 | 1 | 46 | 0.666667 |
| 8 | 0.5 | 45.5 | 0.166667 |

> For smooth functions, composite trapezoidal error is typically proportional to $h^2$.

[原页截图](assets/c09/slides/slide-035.jpg)

---

## Slide 36 · If the measurements are not equally spaced

Keep the trapezoid idea, but use the actual width of each interval.

Example: times 0, 1, 3 s have velocities 2, 5, 17 m/s.

Area on $[0, 1] = 1(2 + 5)/2 = 3.5$ m.

Area on $[1, 3] = 2(5 + 17)/2 = 22$ m.

$$\text{Local area} = (x_{i+1} - x_i)(f_i + f_{i+1})/2$$

> Total = 25.5 m. A single common $h$ would be incorrect for this table.

[原页截图](assets/c09/slides/slide-036.jpg)

---

## Slide 37 · Engineering data: force, deformation and energy

![Spreadsheet of force–deformation measurements and force (kN) versus deformation (mm) curves for P10_1, P10_2 and P10_3](assets/c09/figures/fig-p037-01.png)

*Spreadsheet measurements for specimens 1, 2 and 3: force (kN), deformation (mm), area (kN/mm) and total area, with force–deformation curves for P10_1, P10_2 and P10_3.*

![Deformation (mm) and energy (J) comparison for Ref (7), Ref (28), E5 (7), E5 (28), E15 (7) and E15 (28)](assets/c09/figures/fig-p037-02.png)

*Deformation (mm) and energy (J) for Ref (7), Ref (28), E5 (7), E5 (28), E15 (7) and E15 (28); annotated increases: +13.51%, +19.40%, +26.57%, +8.72%, +28.83%, +21.33%, +53.15%, +9.46%.*

[原页截图](assets/c09/slides/slide-037.jpg)

---

## Slide 38 · In-class exercise: water delivered to a tank

A flow meter records $Q(t)$ in litres per minute. Estimate the volume delivered over 4 min.

1. State $n$ and $h$.
2. Use the composite trapezoidal rule.
3. Give the result with its unit.

| Time $t$ (min) | 0 | 1 | 2 | 3 | 4 |
|---:|---:|---:|---:|---:|---:|
| Flow $Q$ (L/min) | 2 | 4 | 5 | 4 | 2 |

> Work for 3 minutes. Flow rate × time gives a volume.

[原页截图](assets/c09/slides/slide-038.jpg)

---

## Slide 39 · Exercise solution: the trapezoidal volume

Five readings give $n = 4$ subintervals. $h = (4 - 0)/4 = 1$ min.

Interior sum = $4 + 5 + 4 = 13$ L/min.

Volume $\approx (1/2)[2 + 2(13) + 2] = 15$ L.

Check by small areas: $3 + 4.5 + 4.5 + 3 = 15$ L.

> The answer is a volume, not a flow rate.

[原页截图](assets/c09/slides/slide-039.jpg)

---

## Slide 40 · Could a curved segment improve the area?

The trapezoidal rule uses a straight segment between two values.

In Class 5, three values allowed us to construct a quadratic interpolant.

Integrating that quadratic gives Simpson’s rule.

![Quadratic through three points, endpoint line, and three values: velocity v (m/s) versus time t (s)](assets/c09/figures/fig-p040-01.png)

> Simpson’s rule reuses polynomial interpolation to estimate an integral.

[原页截图](assets/c09/slides/slide-040.jpg)

---

## Slide 41 · Why are there three values in Simpson’s rule?

Take the left endpoint $a$, the midpoint $m = (a + b)/2$, and the right endpoint $b$.

A quadratic interpolant passes through these three values.

Integrating its three Lagrange basis terms gives weights 1, 4, 1, multiplied by $(b - a)/6$.

We can use these weights directly without finding the quadratic coefficients each time.

> A single Simpson panel contains two equal subintervals.

[原页截图](assets/c09/slides/slide-041.jpg)

---

## Slide 42 · Simpson’s rule on one panel

Let $h = (b - a)/2$, so the three inputs are $a$, $a + h$, and $b$.

$S$ denotes the Simpson approximation to the integral $I$.

Multiply the midpoint value by 4, add the endpoint values, then multiply by $h/3$.

$$S = (h/3)[f(a) + 4f(a + h) + f(b)]$$

> Equivalent form: $S = (b - a)[f(a) + 4f((a + b)/2) + f(b)]/6$.

[原页截图](assets/c09/slides/slide-042.jpg)

---

## Slide 43 · Worked example: one Simpson panel

Use the vehicle values $v(0) = 2$, $v(2) = 10$ and $v(4) = 26$.

There are two subintervals, so $h = (4 - 0)/2 = 2$ s.

Weighted sum = $2 + 4(10) + 26 = 68$ m/s.

$$S = (2/3)(68) \approx 45.333333\ \text{m}$$

> The result equals the exact distance for this quadratic velocity model.

[原页截图](assets/c09/slides/slide-043.jpg)

---

## Slide 44 · Combining two Simpson panels

For points $x_0, x_1, x_2, x_3, x_4$ with the same spacing $h$:

First panel: $(h/3)(f_0 + 4f_1 + f_2)$.

Second panel: $(h/3)(f_2 + 4f_3 + f_4)$.

| Panel | Points used | Interval covered |
|---:|---|---|
| 1 | $x_0, x_1, x_2$ | $x_0$ to $x_2$ |
| 2 | $x_2, x_3, x_4$ | $x_2$ to $x_4$ |

The shared value $f_2$ appears once in each panel, giving a total weight of 2.

$$S = (h/3)[f_0 + 4f_1 + 2f_2 + 4f_3 + f_4]$$

> Each panel uses two subintervals. Together they use four.

[原页截图](assets/c09/slides/slide-044.jpg)

---

## Slide 45 · The composite Simpson rule

Use an even number $n$ of equally spaced subintervals, with $h = (b - a)/n$.

The endpoints have weight 1. Odd-index interior values have weight 4.

Even-index interior values have weight 2. Continue the alternating pattern to the last endpoint.

$$S = (h/3)[f_0 + 4f_1 + 2f_2 + \cdots + 2f_{n-2} + 4f_{n-1} + f_n]$$

> The weight pattern is 1, 4, 2, 4, 2, …, 4, 1.

[原页截图](assets/c09/slides/slide-045.jpg)

---

## Slide 46 · Worked example: assign the Simpson weights

Return to all five vehicle readings. Here $n = 4$ and $h = 1$ s.

| Time $t$ | 0 | 1 | 2 | 3 | 4 |
|---:|---:|---:|---:|---:|---:|
| Velocity $v$ | 2 | 5 | 10 | 17 | 26 |
| Weight | 1 | 4 | 2 | 4 | 1 |
| Weight × $v$ | 2 | 20 | 20 | 68 | 26 |

> Write the weights first. This prevents accidental use of the trapezoidal pattern.

[原页截图](assets/c09/slides/slide-046.jpg)

---

## Slide 47 · Worked example: calculate and interpret

Add the weighted values: $2 + 20 + 20 + 68 + 26 = 136$.

Multiply by $h/3 = 1/3$ s: $S = 136/3 \approx 45.333333$ m.

Composite trapezoidal gave 46 m. Composite Simpson gives the exact value here because the model is quadratic.

> Exactness in this example follows from the polynomial, not from using many points.

[原页截图](assets/c09/slides/slide-047.jpg)

---

## Slide 48 · Three checks before using composite Simpson

| Check | Why it matters | Example |
|---|---|---|
| Equal spacing | The displayed weights assume one $h$ | 0, 1, 2, 3, 4 works |
| Even $n$ (odd number of points) | Each panel uses two subintervals | 4 intervals = 5 points |
| Sufficient smoothness | Needed for the usual accuracy claim | Watch for jumps or undefined values |

> If the checks fail, use a suitable alternative rather than forcing the weight pattern.

[原页截图](assets/c09/slides/slide-048.jpg)

---

## Slide 49 · In-class exercise: assign the Simpson weights

A pond is 10 m long. Its water-filled cross-sectional area is measured at five equally spaced positions.

The measuring tape starts at the 2 m mark and ends at the 12 m mark.

| Position $x$ (m) | 2 | 4.5 | 7 | 9.5 | 12 |
|---|---:|---:|---:|---:|---:|
| Area covered $A$ (m²) | 0.6 | 2.3 | 3.2 | 2.7 | 0.8 |

**Question:** Estimate the water volume in litres using composite Simpson’s rule.

> Work individually.

[原页截图](assets/c09/slides/slide-049.jpg)

---

## Slide 50 · A curved function where Simpson is not exact

Estimate $I = \int_0^2 x^4\,dx$ with $n = 4$ subintervals.

Then $h = (2 - 0)/4 = 0.5$.

| $x$ | 0 | 0.5 | 1 | 1.5 | 2 |
|---:|---:|---:|---:|---:|---:|
| $f(x) = x^4$ | 0 | 0.0625 | 1 | 5.0625 | 16 |
| Simpson weight | 1 | 4 | 2 | 4 | 1 |

> This fourth-degree polynomial lets us see a genuine Simpson approximation error.

[原页截图](assets/c09/slides/slide-050.jpg)

---

## Slide 51 · Worked example: the full Simpson calculation

Multiply the odd-index values by 4:

$4(0.0625 + 5.0625) = 20.5$.

Multiply the even interior value by 2: $2(1) = 2$.

Include the endpoints: $0 + 20.5 + 2 + 16 = 38.5$.

$$S = (0.5/3)(38.5) \approx 6.4166667$$

> Keep the weighted sum separate from the final multiplication by $h/3$.

[原页截图](assets/c09/slides/slide-051.jpg)

---

## Slide 52 · Comparing two rules on the same five values

The exact integral is $I = [x^5/5]$ from 0 to 2 = 6.4.

Trapezoidal: $T = (0.5/2)[0 + 2(0.0625 + 1 + 5.0625) + 16]$.

| Method, $h = 0.5$ | Approximation | Absolute error |
|---|---:|---:|
| Composite trapezoidal | 7.0625 | 0.6625 |
| Composite Simpson | 6.4166667 | 0.0166667 |

> Simpson is much more accurate here, but its error is not zero.

[原页截图](assets/c09/slides/slide-052.jpg)

---

## Slide 53 · Simpson accuracy when the spacing is halved

Use $f(x) = x^4$ on $[0, 2]$ and compare the Simpson results.

| $n$ | $h$ | Simpson estimate | Absolute error |
|---:|---:|---:|---:|
| 2 | 1 | 6.6666667 | 0.2666667 |
| 4 | 0.5 | 6.4166667 | 0.0166667 |
| 8 | 0.25 | 6.4010417 | 0.0010417 |

> For sufficiently smooth functions, composite Simpson error is of order $h^4$.

[原页截图](assets/c09/slides/slide-053.jpg)

---

## Slide 54 · An error bound can certify an accuracy target

An error bound is a guaranteed upper limit under stated assumptions.

Assume $f$ has a continuous fourth derivative on $[a, b]$. Choose $M_4$ so that $|f^{(4)}(x)| \le M_4$ everywhere on that interval.

For composite Simpson, $n$ must be even and $h = (b - a)/n$.

$$|I - S| \le (b - a)h^4 M_4 / 180$$

> Simpson’s rule integrates polynomials of degree up to **3 exactly**. The first polynomial term it may fail to integrate exactly is degree **4**, so the error bound involves the fourth derivative.

> $M_4$ bounds the size of the fourth derivative. It is not the derivative at just any point.

[原页截图](assets/c09/slides/slide-054.jpg)

---

## Slide 55 · Worked bound: is an error below 0.02 guaranteed?

For $f(x) = x^4$: $f' = 4x^3$, $f'' = 12x^2$, $f''' = 24x$, and $f^{(4)} = 24$.

Therefore $M_4 = 24$ throughout $[0, 2]$. With $n = 4$, we have $h = 0.5$.

Bound $= 2(0.5)^4(24)/180 = 1/60 \approx 0.0166667$.

Since $0.0166667 < 0.02$, this $n$ meets the required integration-error tolerance.

> Compare the bound with the requested tolerance, not with the approximation itself.

[原页截图](assets/c09/slides/slide-055.jpg)

---

## Slide 56 · In-class exercise: a second estimate of the volume

Use the same flow readings. Estimate the volume with composite Simpson’s rule.

State $n$ and $h$, write all five weights, and calculate the total.

Then compare it with the trapezoidal estimate of 15 L.

| Time $t$ (min) | 0 | 1 | 2 | 3 | 4 |
|---:|---:|---:|---:|---:|---:|
| Flow $Q$ (L/min) | 2 | 4 | 5 | 4 | 2 |

> Work for 3 minutes. Does a different answer alone tell us which one is correct?

[原页截图](assets/c09/slides/slide-056.jpg)

---

## Slide 57 · Exercise solution: Simpson’s volume estimate

$n = 4$ and $h = 1$ min. Weights are 1, 4, 2, 4, 1.

Weighted total = $2 + 4(4) + 2(5) + 4(4) + 2 = 46$.

$S = 46/3 \approx 15.333333$ L. It exceeds $T = 15$ L by about 0.333333 L.

Without an exact model or error bound, this difference is not the true error of either estimate.

> For a smooth flow curve with accurate readings, Simpson is often the stronger estimate.

[原页截图](assets/c09/slides/slide-057.jpg)

---

## Slide 58 · The two composite rules at a glance

| Feature | Composite trapezoidal | Composite Simpson |
|---|---|---|
| Basic shape | Straight segment | Quadratic through 3 values |
| Equal-grid weights | 1, 2, 2, …, 2, 1 | 1, 4, 2, …, 4, 1 |
| Subinterval requirement | Any positive $n$ | Even $n$ |
| Exact through degree | 1 | 3 |
| Smooth-function error | Order $h^2$ | Order $h^4$ |

> Match the rule to the data before comparing its accuracy order.

[原页截图](assets/c09/slides/slide-058.jpg)

---

## Slide 59 · What if we can choose where to evaluate?

Earlier rules used fixed, equally spaced samples.

If we can evaluate a formula anywhere, we can choose special interior points.

Gaussian quadrature chooses the points and weights. We use the two-point Gauss–Legendre rule.

![Example f(x) = 2 + x³ with Gaussian nodes and endpoints: function value f(x) versus input x](assets/c09/figures/fig-p059-01.png)

> Quadrature means numerical integration. A node is an evaluation point.

[原页截图](assets/c09/slides/slide-059.jpg)

---

## Slide 60 · The two-point rule on [−1, 1]

Use two nodes: $\xi_1 = -1/\sqrt{3} \approx -0.57735027$ and $\xi_2 = 1/\sqrt{3} \approx 0.57735027$.

$\xi$, read “xi,” is the input coordinate on this standard interval. Both weights are 1.

Evaluate at the two nodes and add. The rule is exact for polynomials of degree at most 3 in exact arithmetic.

$$\int_{-1}^{1} f(\xi)\,d\xi \approx f(-1/\sqrt{3}) + f(1/\sqrt{3})$$

> The two nodes lie inside the interval. They are not its endpoints.

[原页截图](assets/c09/slides/slide-060.jpg)

---

## Slide 61 · Why do the nodes involve 1/√3?

Try two symmetric nodes $-c$ and $c$ with the same weight $w$.

For $f(\xi) = 1$, the exact area is 2: $2w = 2$, so $w = 1$.

For $f(\xi) = \xi^2$, the exact integral is 2/3: $2c^2 = 2/3$, so $c = 1/\sqrt{3}$.

The odd terms $\xi$ and $\xi^3$ cancel by symmetry. This explains exactness through degree 3.

> The special nodes come from matching integrals of simple polynomials.

[原页截图](assets/c09/slides/slide-061.jpg)

---

## Slide 62 · Moving from [−1, 1] to [a, b]

Let $m = (a + b)/2$ be the midpoint and $L = (b - a)/2$ be the half-width.

Use $x = m + L\xi$. When $\xi = -1$, $x = a$. When $\xi = 1$, $x = b$.

Since $dx = L\,d\xi$, the integral receives a multiplier $L$.

$$\int_a^b f(x)\,dx = L \int_{-1}^{1} f(m + L\xi)\,d\xi$$

> The midpoint shifts the nodes. The half-width scales both the nodes and the integral.

[原页截图](assets/c09/slides/slide-062.jpg)

---

## Slide 63 · A usable two-point formula for any interval

1. Find $m = (a + b)/2$ and $L = (b - a)/2$.
2. Find the nodes $x_1 = m - L/\sqrt{3}$ and $x_2 = m + L/\sqrt{3}$.
3. Evaluate $f(x_1)$, $f(x_2)$, add them, and multiply by $L$.

$G_2$ denotes this two-point Gaussian approximation.

$$G_2 = L[f(m - L/\sqrt{3}) + f(m + L/\sqrt{3})]$$

> Retain enough digits in the node locations before evaluating the function.

[原页截图](assets/c09/slides/slide-063.jpg)

---

## Slide 64 · Worked example: work done by a variable force

A force acts along a displacement $x$ from 0 to 2 m.

Its numerical model is $F(x) = 2 + x^3$, with $x$ in m and $F$ in N.

The work is $W = \int_0^2 F(x)\,dx$, measured in $N \cdot m$ = *joules* (J).

Use the two-point Gaussian rule to estimate this work.

> We can evaluate the force model at the two selected displacement values.

[原页截图](assets/c09/slides/slide-064.jpg)

---

## Slide 65 · Worked example: nodes, values and work

$a = 0$, $b = 2$, so $m = 1$ and $L = 1$.

$x_1 = 1 - 1/\sqrt{3} \approx 0.42264973$ m.

$x_2 = 1 + 1/\sqrt{3} \approx 1.57735027$ m.

$F(x_1) \approx 2.07549910$ N and $F(x_2) \approx 5.92450090$ N.

$$G_2 = 1(2.07549910 + 5.92450090) = 8\ \text{J}$$

> The Gaussian estimate is **8 J**. Use full calculator precision until the final result.

[原页截图](assets/c09/slides/slide-065.jpg)

---

## Slide 66 · Three rules on the same force model

For $F(x) = 2 + x^3$ on $[0, 2]$, the exact work is 8 J.

| Rule | Function values used | Estimate |
|---|---|---:|
| One trapezoid | $F(0), F(2)$: 2 values | 12 J |
| One Simpson panel | $F(0), F(1), F(2)$: 3 values | 8 J |
| Two-point Gaussian | $F(x_1), F(x_2)$: 2 values | 8 J |

> Gaussian quadrature can be efficient when new function evaluations are available.

[原页截图](assets/c09/slides/slide-066.jpg)

---

## Slide 67 · In-class exercise: Gaussian nodes on a new interval

Estimate $I = \int_0^3 (x^2 + 1)\,dx$ with the two-point Gaussian rule.

1. Calculate m and L.
2. Calculate both nodes.
3. Evaluate $x^2 + 1$ at the nodes, then calculate $G_2$.

For checking, the exact integral is $[x^3/3 + x]$ from 0 to 3.

> Work for 3 minutes. This interval has $L \ne 1$, so the final multiplier matters.

[原页截图](assets/c09/slides/slide-067.jpg)

---

## Slide 68 · Exercise solution: the interval scale matters

$m = (0 + 3)/2 = 1.5$ and $L = (3 - 0)/2 = 1.5$.

$x_1 = 1.5 - 1.5/\sqrt{3} \approx 0.63397460$.

$x_2 = 1.5 + 1.5/\sqrt{3} \approx 2.36602540$.

$f(x_1) \approx 1.40192379$ and $f(x_2) \approx 6.59807621$.

Their sum is 8. Multiply by $L = 1.5$.

$$G_2 = 1.5(1.40192379 + 6.59807621) = 12$$

> $G_2 = 12$ agrees with the exact integral $9 + 3 = 12$.

[原页截图](assets/c09/slides/slide-068.jpg)

---

## Slide 69 · Choosing a practical method

| Your task or data | A sensible starting choice |
|---|---|
| Rate at an interior point | Central difference |
| Rate at a table endpoint | Forward or backward difference |
| Integral of irregularly spaced data | Trapezoids with local widths |
| Smooth equal-spacing data, even $n$ | Composite Simpson |
| A smooth function evaluable anywhere | Two-point Gaussian rule |

> A good numerical result needs a suitable formula and suitable input data.

[原页截图](assets/c09/slides/slide-069.jpg)

---

## Slide 70 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
- Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. Applied Numerical Methods with MATLAB for Engineers and Scientists. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
- Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
- Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c09/slides/slide-070.jpg)

---

## Slide 71 · Thanks for listening!

**Thanks for listening!**

**Q&A**

The class is over… but the numerical work continues — in your homework!

[原页截图](assets/c09/slides/slide-071.jpg)

---

## Slide 72 · Today’s homework

**Homework: use the method as required for each and check the result**

1. Derivative: $f(x) = x^3$ at $x = 1$, with $h = 0.2$.
   Calculate forward, backward and central estimates. Compare their absolute errors with $f'(1) = 3$.
2. Volume: at $t = 0, 1, 2, 3, 4$ min, flow readings are 1, 3, 4, 3, 1 L/min. Calculate composite trapezoidal and Simpson estimates.
3. Gaussian: estimate $\int_1^4 (x^2 + 2)\,dx$ with the two-point rule. Check with the exact integral.

> Show substitutions, keep units where applicable, and retain digits until the final answer.

[原页截图](assets/c09/slides/slide-072.jpg)
