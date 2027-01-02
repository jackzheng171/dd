---
title: "Class 4 — Nonlinear Equations (continued)"
source_pdf: "Numercial Analysis 1 - Class 4 - R1 - by Mansour.pdf"
slide_count: 71
unit: "(2/8) Nonlinear Equations"
---

# Numerical Analysis I · Class 4 — Nonlinear Equations (continued)

> **来源**：`Numercial Analysis 1 - Class 4 - R1 - by Mansour.pdf` · 71 张幻灯片
> **单元**：(2/8) Nonlinear Equations
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes |
| 4 | What changes in this class? |
| 5 | Lesson route |
| 6 | Recall: what is a root? |
| 7 | Why another root-finding method? |
| 8 | A familiar equation for comparison |
| 9 | Newton’s method: the local straight-line model |
| 10 | A tangent predicts the next estimate |
| 11 | Derivation of Newton’s formula |
| 12 | The connection with Taylor polynomials |
| 13 | What information does Newton require? |
| 14 | Worked example: setup |
| 15 | Worked example: first update |
| 16 | Worked example: second update |
| 17 | Worked example: convergence table |
| 18 | Why the starting value matters |
| 19 | In-class exercise: a square root |
| 20 | Exercise solution: derive the square-root rule |
| 21 | Exercise solution: two updates |
| 22 | A residual is not automatically a root error |
| 23 | Why Newton converges so quickly |
| 24 | A simple root and local convergence |
| 25 | Error derivation: keep the Taylor remainder |
| 26 | Error derivation: identify the Newton update |
| 27 | Connection with fixed-point iteration |
| 28 | Quadratic convergence in numbers |
| 29 | In-class exercise: predict the next error |
| 30 | Exercise solution: quadratic error prediction |
| 31 | Exercise solution: quadratic error prediction |
| 32 | A trigonometric equation |
| 33 | Worked example: cosine iterations |
| 34 | Before trusting Newton’s method |
| 35 | Failure 1: a zero derivative |
| 36 | Failure 2: a cycle |
| 37 | Why the cycle is possible |
| 38 | Failure 3: leaving the function’s domain |
| 39 | In-class diagnosis: what went wrong? |
| 40 | When a derivative is inconvenient |
| 41 | A secant replaces the tangent |
| 42 | Derivation of the secant formula |
| 43 | Worked example: secant setup |
| 44 | Worked example: first secant update |
| 45 | Worked example: second secant update |
| 46 | Worked example: secant convergence table |
| 47 | In-class exercise: secant for √2 |
| 48 | Exercise solution: first secant step |
| 49 | Exercise solution: second secant step |
| 50 | How fast does the secant method converge? |
| 51 | What can go wrong with secant? |
| 52 | A zero-secant denominator |
| 53 | Newton and secant: information and cost |
| 54 | An engineering use: nonlinear spring equilibrium |
| 55 | A nonlinear spring model |
| 56 | The spring residual has a physical meaning |
| 57 | A physical starting estimate |
| 58 | Worked example: Newton’s first spring update |
| 59 | In-class exercise: finish the spring calculation |
| 60 | Exercise solution: spring equilibrium |
| 61 | Exercise solution: what does the error mean? |
| 62 | The same spring solved by secant |
| 63 | Discussion: which spring solver would you choose? |
| 64 | When should we stop? |
| 65 | A practical safeguard: retain a bracket |
| 66 | Method selection across Unit 2 |
| 67 | Do you know? |
| 68 | Key references |
| 69 | Thanks for listening! |
| 70 | Today’s homework |
| 71 | Secant and method comparison |

---

## Slide 1 · Numerical Analysis I

**From Mathematical Theory to Engineering Computation**

Dr. Ahmed Al-Mansour

mansour@buaa.edu.cn | Office: R1(3116)

Hangzhou International Innovation Institute

Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree

Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c04r1/slides/slide-001.jpg)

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

[原页截图](assets/c04r1/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes

**Learning outcomes:**

- Derive Newton’s and secant formulas and calculate their iterations.
- Explain local convergence and the role of a simple root.
- Diagnose poor starting values and small denominators.
- Choose a method and justify a stopping decision for an engineering problem.

[原页截图](assets/c04r1/slides/slide-003.jpg)

---

## Slide 4 · What changes in this class?

Class 3: keep a root inside a bracket, or choose a convergent fixed-point iteration.

Class 4: use local slope information to choose the next approximation.

**Our question:** can we gain speed while keeping the answer trustworthy?

> The equation stays the same. The rule for choosing the next approximation changes.

[原页截图](assets/c04r1/slides/slide-004.jpg)

---

## Slide 5 · Lesson route

| Part | Purpose |
|---|---|
| Newton’s method | Derivation, calculation and error analysis |
| Failure and repeated roots | When fast convergence is lost |
| Secant method | Approximate a derivative using two values |
| Engineering application | Compute, check and interpret a displacement |

> Each main topic includes a worked example followed by student practice.

[原页截图](assets/c04r1/slides/slide-005.jpg)

---

## Slide 6 · Recall: what is a root?

A root $r$ satisfies $f(r) = 0$.

For $A(x) = B(x)$, define

$$f(x) = A(x) - B(x).$$

Graphically, $r$ is the horizontal coordinate where the two curves intersect.

After rearranging, it is where the graph of f reaches the horizontal axis.

![The curves A: y = cos x and B: y = x intersecting at r](assets/c04r1/figures/fig-p006-01.png)

*Figure: $A: y = \cos x$ (blue), $B: y = x$ (orange), intersection $\cos r = r$; the horizontal axis is $x$ and the vertical axis is $y$.*

$$A(r) = B(r) \iff f(r) = 0$$

[原页截图](assets/c04r1/slides/slide-006.jpg)

---

## Slide 7 · Why another root-finding method?

Bisection is dependable when a continuous function has *opposite signs* at the endpoints.

Its guaranteed *error bound* decreases by a factor of two per midpoint.

Fixed-point iteration can be faster or slower, *depending on the chosen g(x)*.

A derivative tells us how $f$ changes locally. Can that information give a better step?

> Newton’s method uses the slope to predict where the function reaches zero.

[原页截图](assets/c04r1/slides/slide-007.jpg)

---

## Slide 8 · A familiar equation for comparison

We return to the Class 3 equation $f(x) = x^3 + 4x^2 - 10$.

On $[1, 2]$, $f(1) = -5$ and $f(2) = 14$, so a root exists.

Also, $f'(x) = 3x^2 + 8x > 0$ on this interval, so the root is unique.

Use $x_0 = 1.5$ as our first estimate.

> **Goal:** improve $x_0 = 1.5$ without repeatedly halving the interval.

[原页截图](assets/c04r1/slides/slide-008.jpg)

---

## Slide 9 · Newton’s method: the local straight-line model

Near the current estimate $x_n$, a smooth curve can be approximated by its tangent.

The tangent passes through $(x_n, f(x_n))$ and has slope $f'(x_n)$.

Its horizontal-axis intersection becomes the next approximation.

$$L_n(x) = f(x_n) + f'(x_n)(x - x_n)$$

> We solve the local linear model, then build a new model at the new estimate.

[原页截图](assets/c04r1/slides/slide-009.jpg)

---

## Slide 10 · A tangent predicts the next estimate

![Graph of f(x) = x² − 2 and its tangent at x₀ = 1.5](assets/c04r1/figures/fig-p010-01.png)

*Figure: $f(x) = x^2 - 2$ (blue), tangent at $x_0 = 1.5$ (orange), and $y = 0$ (grey); the axes are $x$ and $f(x)$.*

Example shown: $f(x) = x^2 - 2$.

At $x_0 = 1.5$, the tangent has slope 3.

Next step $x_1$ can be found as:

$$x_1 = x_0 - \frac{f(x_0)}{f'(x_0)} = 2 - \frac{0.25}{3} = 1.416$$

The tangent reaches zero at $x_n = 1.416667$.

> The tangent’s root approximates the curve’s root.

[原页截图](assets/c04r1/slides/slide-010.jpg)

---

## Slide 11 · Derivation of Newton’s formula

At the next approximation, set the tangent value equal to zero.

$$0 = f(x_n) + f'(x_n)(x_{n+1} - x_n)$$

Divide by $f'(x_n)$, assuming it is nonzero, and rearrange.

$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$

> The correction is $-f(x_n)/f'(x_n)$. Its sign determines the direction of the step.

[原页截图](assets/c04r1/slides/slide-011.jpg)

---

## Slide 12 · The connection with Taylor polynomials

Class 1 used Taylor polynomials to approximate functions.

Here we expand around the current estimate $x_n$, rather than always around zero.

For a nearby root $r$:

$$0 = f(r) \approx f(x_n) + f'(x_n)(r - x_n).$$

Solving this approximate equation for $r$ gives Newton’s update.

> The expansion point changes at every iteration.

[原页截图](assets/c04r1/slides/slide-012.jpg)

---

## Slide 13 · What information does Newton require?

| Quantity | Meaning |
|---|---|
| $f(x)$ | The equation written as $f(x) = 0$ |
| $f'(x)$ | The local slope |
| $x_0$ | An initial estimate near the desired root |
| Tolerances and iteration limit | Accuracy targets and a limit on computation |

> Check the function’s domain and the derivative before calculating a step.

[原页截图](assets/c04r1/slides/slide-013.jpg)

---

## Slide 14 · Worked example: setup

Solve $x^3 + 4x^2 - 10 = 0$, starting from $x_0 = 1.5$.

Differentiate: $f'(x) = 3x^2 + 8x$.

Insert both expressions into the general formula.

$$x_{n+1} = x_n - \frac{x_n^3 + 4x_n^2 - 10}{3x_n^2 + 8x_n}$$

> Keep several extra digits during calculation. Round only displayed results.

[原页截图](assets/c04r1/slides/slide-014.jpg)

---

## Slide 15 · Worked example: first update

At $x_0 = 1.5$: $f(x_0) = 2.375$.

The slope is $f'(x_0) = 3(1.5)^2 + 8(1.5) = 18.75$.

The correction is $-2.375/18.75 \approx -0.126666667$.

$$x_1 = 1.5 - 2.375/18.75 \approx 1.373333333$$

> The positive residual and positive slope tell us to move left.

[原页截图](assets/c04r1/slides/slide-015.jpg)

---

## Slide 16 · Worked example: second update

At $x_1 \approx 1.373333333$, $f(x_1) \approx 0.134345481$.

The slope is $f'(x_1) \approx 16.644800000$.

Use these new values, rather than the slope from the previous step.

$$x_2 \approx 1.373333333 - 0.008071318 = 1.365262015$$

> Newton rebuilds the tangent at every update.

[原页截图](assets/c04r1/slides/slide-016.jpg)

---

## Slide 17 · Worked example: convergence table

Reference root for comparison: $r \approx 1.365230013414$.

| $n$ | $x_n$ | $\lvert f(x_n)\rvert$ | $\lvert x_n - r\rvert$ |
|---:|---:|---:|---:|
| 0 | 1.5000000000 | $2.375 \times 10^{0}$ | $1.348 \times 10^{-1}$ |
| 1 | 1.3733333333 | $1.343 \times 10^{-1}$ | $8.103 \times 10^{-3}$ |
| 2 | 1.3652620149 | $5.285 \times 10^{-4}$ | $3.200 \times 10^{-5}$ |
| 3 | 1.3652300139 | $8.291 \times 10^{-9}$ | $5.020 \times 10^{-10}$ |

> The reference root helps us study errors. It is not available in a usual solve.

[原页截图](assets/c04r1/slides/slide-017.jpg)

---

## Slide 18 · Why the starting value matters

A tangent is a local approximation to a curve.

Near a simple root, the tangent usually gives an effective correction.

Far away, curvature can make the predicted intercept misleading.

A graph, physical limits or a bisection bracket can help choose $x_0$.

> Fast local convergence does not mean convergence from every starting value.

[原页截图](assets/c04r1/slides/slide-018.jpg)

---

## Slide 19 · In-class exercise: a square root

Find the positive root of $f(x) = x^2 - 2$ using Newton’s method.

1. Find $f'(x)$ and simplify the update formula.
2. Starting at $x_0 = 1.5$, calculate $x_1$ and $x_2$.
3. Compare the residuals $|x_1^2 - 2|$ and $|x_2^2 - 2|$.

> Student work: 4 minutes. Keep at least eight digits on the calculator.

[原页截图](assets/c04r1/slides/slide-019.jpg)

---

## Slide 20 · Exercise solution: derive the square-root rule

$f(x) = x^2 - 2$, so $f'(x) = 2x$.

$$x_{n+1} = x_n - (x_n^2 - 2)/(2x_n)$$

Combine terms to obtain the familiar square-root iteration.

$$x_{n+1} = \frac{1}{2}\left(x_n + \frac{2}{x_n}\right)$$

> This rule is Newton’s method applied to a specific equation.

[原页截图](assets/c04r1/slides/slide-020.jpg)

---

## Slide 21 · Exercise solution: two updates

$x_1 = \frac{1}{2}(1.5 + 2/1.5) \approx 1.416666667$.

$x_2 = \frac{1}{2}(1.416666667 + 2/1.416666667) \approx 1.414215686$.

| Estimate | Value | Residual $\lvert x^2 - 2\rvert$ |
|---|---:|---:|
| $x_0$ | 1.500000000 | 0.25 |
| $x_1$ | 1.416666667 | 0.00694444 |
| $x_2$ | 1.414215686 | 0.00000601 |

> A small residual means the equation is nearly satisfied.

[原页截图](assets/c04r1/slides/slide-021.jpg)

---

## Slide 22 · A residual is not automatically a root error

Residual: $|f(x)|$ measures how well the equation is satisfied.

Forward error: $|x - r|$ measures distance from the exact root.

If $|f'(t)| \ge m > 0$ between $x$ and $r$, and $m$ as a positive lower bound on $|f'(x)|$ throughout the relevant interval.

For $\sqrt{2}$ on $[1, 1.5]$, $f'(t) = 2t \ge 2$.

$$|x - r| \le \frac{|f(x)|}{m}$$

> For $x_2$, the root error is at most $6.0073 \times 10^{-6} / 2 \approx 3.004 \times 10^{-6}$.

[原页截图](assets/c04r1/slides/slide-022.jpg)

---

## Slide 23 · Why Newton converges so quickly

We observed rapid improvement. Now we connect it to Class 2 error analysis.

Define the absolute error $e_n = |x_n - r|$.

For a sufficiently close start at a smooth simple root, the leading error is quadratic.

$$e_{n+1} \approx C e_n^2$$

*Which comes from Talyor’s polynomial equation*

> The next error is proportional to the square of the current error.

[原页截图](assets/c04r1/slides/slide-023.jpg)

---

## Slide 24 · A simple root and local convergence

A simple root satisfies $f(r) = 0$ and $f'(r) \ne 0$.

Assume $f$ has a continuous second derivative near $r$.

For an initial value sufficiently close to $r$, Newton’s iterates converge to $r$.

The convergence is at least quadratic. If $f''(r) \ne 0$, its order is two. And $C$ can be found from Taylor’s polynomial equation as:

$$C = \left|\frac{f''(r)}{2f'(r)}\right|$$

*$C$ is $\approx$ a fixed factor*

> “Local” is a condition on the starting value, not a guarantee from anywhere.

[原页截图](assets/c04r1/slides/slide-024.jpg)

---

## Slide 25 · Error derivation: keep the Taylor remainder

Expand $f(r)$ around $x_n$, including the quadratic remainder.

The point $\xi_n$ lies somewhere between $x_n$ and $r$.

Since $r$ is a root, the left-hand side is zero.

$$0 = f(x_n) + f'(x_n)(r - x_n) + \frac{1}{2}f''(\xi_n)(r - x_n)^2$$

[原页截图](assets/c04r1/slides/slide-025.jpg)

---

## Slide 26 · Error derivation: identify the Newton update

Divide the Taylor equation by $f'(x_n)$ and rearrange.

The expression $x_n - f(x_n)/f'(x_n)$ is exactly $x_{n+1}$.

Taking absolute values gives the quadratic error relation.

$$e_{n+1} = \left|\frac{f''(\xi_n)}{2f'(x_n)}\right| e_n^2$$

> As $x_n$ approaches $r$, the factor approaches $C = |f''(r)/(2f'(r))|$.

[原页截图](assets/c04r1/slides/slide-026.jpg)

---

## Slide 27 · Connection with fixed-point iteration

Newton is a particular fixed-point iteration: $g(x) = x - f(x)/f'(x)$.

Differentiating gives $g'(x) = f(x)f''(x)/[f'(x)]^2$.

At a simple root, $f(r) = 0$, so $g'(r) = 0$.

The first-order error term vanishes. The next term explains the faster rate.

$$g'(r) = 0$$

> Newton chooses a fixed-point function with zero slope at a simple root.

[原页截图](assets/c04r1/slides/slide-027.jpg)

---

## Slide 28 · Quadratic convergence in numbers

For $f(x) = x^2 - 2$, $r = \sqrt{2}$ and $C = 1/(2\sqrt{2}) \approx 0.353553$.

| $n$ | Error $e_n$ | $e_{n+1}/e_n^2$ |
|---:|---:|---:|
| 0 | $8.578644 \times 10^{-2}$ | 0.333333 |
| 1 | $2.453104 \times 10^{-3}$ | 0.352941 |
| 2 | $2.123901 \times 10^{-6}$ | 0.353553 |

> The ratios approach the predicted constant before roundoff dominates.

[原页截图](assets/c04r1/slides/slide-028.jpg)

---

## Slide 29 · In-class exercise: predict the next error

For Newton’s method on $f(x) = x^2 - 9$, consider the root $r = 3$.

1. Compute $C = |f''(r)/(2f'(r))|$.
2. Suppose $x_n = 3.01$, so $e_n = 0.01$ and the local regime has been reached, estimate $e_{n+1}$.
3. Is this a prediction or a rigorous error bound?

> Student work: 2 minutes. Use the convergence formula rather than calculating an iterate.

[原页截图](assets/c04r1/slides/slide-029.jpg)

---

## Slide 30 · Exercise solution: quadratic error prediction

$$x_1 = x_0 - \frac{f(x_0)}{f'(x_0)} = 3.01 - \frac{3.01^2 - 9}{2(3.01)} \approx 3.0000166113$$

Now use the known root to check the improvement:

$$e_0 = |3.01 - 3| = 0.01$$

$$e_1 = |3.0000166113 - 3| \approx 0.0000166113$$

So, one update reduced the error from **0.01** to approximately **0.0000166**.

[原页截图](assets/c04r1/slides/slide-030.jpg)

---

## Slide 31 · Exercise solution: quadratic error prediction

$f'(x) = 2x$ and $f''(x) = 2$.

If we keep going and find $r = 3$, then $C = 2/(2 \times 6) = 1/6$.

$$e_{n+1} \approx (1/6)(0.01)^2 = 1.6667 \times 10^{-5}.$$

This is an asymptotic prediction. A guaranteed bound needs bounds on derivatives.

The formula defines the limiting constant at the exact root. when the root is unknown, a sufficiently accurate approximation can estimate this constant. We do not need $C$ to perform Newton’s updates.

**An error of $10^{-2}$ becomes approximately $1.67 \times 10^{-5}$.**

> $C$ is a constant describing the error reduction. We do not need to calculate it to perform Newton’s method.

[原页截图](assets/c04r1/slides/slide-031.jpg)

---

## Slide 32 · A trigonometric equation

Solve $\cos x = x$, using radians.

Write $f(x) = \cos x - x$ and $f'(x) = -\sin x - 1$.

On $[0, 1]$, the function changes sign and is strictly decreasing.

Start at $x_0 = 0.5$.

$$x_{n+1} = x_n + \frac{\cos x_n - x_n}{1 + \sin x_n}$$

> The same derivation applies to polynomial and nonpolynomial equations.

[原页截图](assets/c04r1/slides/slide-032.jpg)

---

## Slide 33 · Worked example: cosine iterations

At $x_0 = 0.5$, $f(x_0) \approx 0.377582562$ and $f'(x_0) \approx -1.479425539$.

| $n$ | $x_n$ | $\lvert \cos x_n - x_n\rvert$ |
|---:|---:|---:|
| 0 | 0.5000000000 | $3.776 \times 10^{-1}$ |
| 1 | 0.7552224171 | $2.710 \times 10^{-2}$ |
| 2 | 0.7391416661 | $9.462 \times 10^{-5}$ |
| 3 | 0.7390851339 | $1.181 \times 10^{-9}$ |

> The negative derivative makes the first Newton correction positive.

[原页截图](assets/c04r1/slides/slide-033.jpg)

---

## Slide 34 · Before trusting Newton’s method

So far, the starting values and slopes have been favorable.

The formula can also encounter a zero derivative, *a cycle or a forbidden input*.

We now study these failures so that we can recognize them in practice.

> A convergence theorem is useful only when its assumptions apply.

[原页截图](assets/c04r1/slides/slide-034.jpg)

---

## Slide 35 · Failure 1: a zero derivative

For $f(x) = x^3 - 1$, choose $x_0 = 0$.

Then $f(0) = -1$ but $f'(0) = 0$.

Newton’s formula would divide by zero. The tangent is horizontal.

A different starting value, such as $x_0 = 1.5$, avoids this immediate failure.

$$x_1 = 0 - (-1)/0 \text{ is undefined.}$$

> Check for a satisfied root before attempting the division.

[原页截图](assets/c04r1/slides/slide-035.jpg)

---

## Slide 36 · Failure 2: a cycle

Consider $f(x) = x^3 - 2x + 2$, starting at $x_0 = 0$.

At $x_0 = 0$: $f = 2$ and $f' = -2$, so $x_1 = 1$.

At $x_1 = 1$: $f = 1$ and $f' = 1$, so $x_2 = 0$.

The iterates repeat $0, 1, 0, 1, \dots$ and do not approach a root.

> A well-defined iteration can still fail to converge.

[原页截图](assets/c04r1/slides/slide-036.jpg)

---

## Slide 37 · Why the cycle is possible

![Graph of f(x) = x³ − 2x + 2 with tangents at 0 and 1](assets/c04r1/figures/fig-p037-01.png)

*Figure: $f(x) = x^3 - 2x + 2$ (blue), tangent at 0 (orange), tangent at 1 (magenta), and $y = 0$ (grey); the axes are $x$ and $f(x)$.*

The curve has a real root between $-2$ and $-1$.

The tangents at 0 and 1 point to one another.

The initial estimate lies outside the region of successful local convergence.

> The graph explains the failure that the formula alone can hide.

[原页截图](assets/c04r1/slides/slide-037.jpg)

---

## Slide 38 · Failure 3: leaving the function’s domain

Solve $\ln x = 0$. The real-valued function requires $x > 0$.

Newton gives $x_{n+1} = x_n - x_n \ln x_n$.

Starting at $x_0 = 3$ gives $x_1 = 3(1 - \ln 3) \approx -0.295837$.

The next logarithm is undefined over the real numbers.

> Physical and mathematical domain restrictions must be checked at every step.

[原页截图](assets/c04r1/slides/slide-038.jpg)

---

## Slide 39 · In-class diagnosis: what went wrong?

| Observation | Your diagnosis |
|---|---|
| $f(x_n) \ne 0$ and $f'(x_n) = 0$ | Can the next Newton step be calculated? |
| $0, 1, 0, 1, \dots$ | Has the method converged? |
| $\ln x$ receives $x < 0$ | Is the next function evaluation valid? |

[原页截图](assets/c04r1/slides/slide-039.jpg)

---

## Slide 40 · When a derivative is inconvenient

Newton needs $f'(x)$, but a function may come from a numerical model or a measurement fit.

We may be able to evaluate $f$ at two nearby inputs more easily than differentiate it.

A secant line estimates the slope from two function values.

$$\text{Slope} \approx \frac{f(x_n) - f(x_{n-1})}{x_n - x_{n-1}}$$

> This motivates the secant method.

[原页截图](assets/c04r1/slides/slide-040.jpg)

---

## Slide 41 · A secant replaces the tangent

![Graph of f(x) = x² − 2 with the secant through x₀ = 1 and x₁ = 2](assets/c04r1/figures/fig-p041-01.png)

*Figure: $f(x) = x^2 - 2$ (blue), secant through $x_0 = 1$, $x_1 = 2$ (orange), and $y = 0$ (grey); the axes are $x$ and $f(x)$.*

The line passes through two points on the curve.

Its horizontal-axis intersection becomes the next approximation.

After the update, keep the newest two estimates.

> Newton uses a derivative. Secant uses a slope calculated from two values.

[原页截图](assets/c04r1/slides/slide-041.jpg)

---

## Slide 42 · Derivation of the secant formula

Begin with Newton: $x_{n+1} = x_n - f(x_n)/f'(x_n)$.

Replace $f'(x_n)$ by the difference quotient from the previous slide.

This requires distinct points and unequal function values.

$$x_{n+1} = x_n - \frac{f(x_n)(x_n - x_{n-1})}{f(x_n) - f(x_{n-1})}$$

$$x_{n+1} = x_n - \frac{f(x_n)}{\text{slope}}$$

> Two starting values are required, but no explicit derivative is needed.

[原页截图](assets/c04r1/slides/slide-042.jpg)

---

## Slide 43 · Worked example: secant setup

Return to $f(x) = x^3 + 4x^2 - 10$.

Choose $x_0 = 1$ and $x_1 = 2$.

Evaluate $f(x_0) = -5$ and $f(x_1) = 14$.

The first new estimate will be $x_2$.

> Indexing matters: secant starts with two supplied estimates.

[原页截图](assets/c04r1/slides/slide-043.jpg)

---

## Slide 44 · Worked example: first secant update

The secant slope is $[14 - (-5)]/(2 - 1) = 19$.

Use the most recent point $x_1 = 2$ and subtract $f(x_1)/19$.

The straight line reaches zero inside the initial interval.

$$x_2 = 2 - \frac{14(2 - 1)}{14 + 5} \approx 1.263157895$$

> An initial sign change is helpful (NOT a must), but secant does not preserve a bracket.

[原页截图](assets/c04r1/slides/slide-044.jpg)

---

## Slide 45 · Worked example: second secant update

Now use $x_1 = 2$ and $x_2 \approx 1.263157895$.

The function values are 14 and $f(x_2) \approx -1.602274384$.

Secant slope $\approx [-1.602274384 - 14]/(1.263157895 - 2) \approx 21.174515$.

$$x_3 \approx 1.338827839$$

> We keep the newest two points, regardless of their signs.

[原页截图](assets/c04r1/slides/slide-045.jpg)

---

## Slide 46 · Worked example: secant convergence table

Reference root: $r \approx 1.365230013414$.

| $n$ | $x_n$ | $f(x_n)$ |
|---:|---:|---:|
| 1 | 2.0000000000 | $1.400 \times 10^{1}$ |
| 2 | 1.2631578947 | $-1.602 \times 10^{0}$ |
| 3 | 1.3388278388 | $-4.304 \times 10^{-1}$ |
| 4 | 1.3666163947 | $2.291 \times 10^{-2}$ |
| 5 | 1.3652119026 | $-2.991 \times 10^{-4}$ |
| 6 | 1.3652300011 | $-2.032 \times 10^{-7}$ |

> The sign can stay the same for consecutive points. Secant is not bisection.

[原页截图](assets/c04r1/slides/slide-046.jpg)

---

## Slide 47 · In-class exercise: secant for √2

For $f(x) = x^2 - 2$, choose $x_0 = 1$ and $x_1 = 2$.

1. Calculate $f(x_0)$ and $f(x_1)$.
2. Calculate $x_2$ and then $x_3$.
3. Check the residual at $x_3$ and compare it with the residual at $x_2$.

> Student work: 4 minutes. Keep fractions where possible.

[原页截图](assets/c04r1/slides/slide-047.jpg)

---

## Slide 48 · Exercise solution: first secant step

$f(1) = -1$ and $f(2) = 2$.

$$x_2 = 2 - 2(2 - 1)/[2 - (-1)].$$

Therefore, $x_2 = 2 - 2/3 = 4/3$.

The new function value is $f(4/3) = 16/9 - 2 = -2/9$.

$$x_2 = 4/3 \approx 1.333333333$$

[原页截图](assets/c04r1/slides/slide-048.jpg)

---

## Slide 49 · Exercise solution: second secant step

Use $x_1 = 2$ and $x_2 = 4/3$.

$$x_3 = 4/3 - \frac{(-2/9)(4/3 - 2)}{(-2/9) - 2}.$$

This simplifies to $x_3 = 7/5 = 1.4$.

The residual decreases from $2/9 \approx 0.222222$ to $|1.4^2 - 2| = 0.04$.

> The secant method improves the estimate using function values alone.

[原页截图](assets/c04r1/slides/slide-049.jpg)

---

## Slide 50 · How fast does the secant method converge?

For sufficiently close starting values at a smooth simple root, secant converges locally.

In the usual nondegenerate case, its order is $p = (1 + \sqrt{5})/2 \approx 1.618$.

This is superlinear: faster asymptotically than a fixed linear factor.

It is generally slower per update than quadratic Newton, but each update can cost less.

$$e_{n+1} \approx C e_n^p, \qquad p \approx 1.618$$

> Convergence order alone does not determine total computational cost.

[原页截图](assets/c04r1/slides/slide-050.jpg)

---

## Slide 51 · What can go wrong with secant?

If $f(x_n) = f(x_{n-1})$, the formula divides by zero.

If the difference is small relative to the function values, the next step may be unreliable.

The iterates can leave the allowed domain or move away from the desired root.

No explicit derivative is needed, but convergence still depends on local behavior.

> A derivative-free method still needs safeguards.

[原页截图](assets/c04r1/slides/slide-051.jpg)

---

## Slide 52 · A zero-secant denominator

Consider $f(x) = x^2 - 2$ with $x_0 = -1$ and $x_1 = 1$.

Both function values equal $-1$.

The secant line is horizontal and has no horizontal-axis intersection.

Choose a more informative pair, such as 1 and 2.

$$f(x_1) - f(x_0) = -1 - (-1) = 0$$

> Distinct input values do not guarantee a nonzero secant denominator.

[原页截图](assets/c04r1/slides/slide-052.jpg)

---

## Slide 53 · Newton and secant: information and cost

| Property | Newton | Secant |
|---|---|---|
| Starting data | One estimate | Two estimates |
| New work per update | $f$ and $f'$ | One new $f$ value\* |
| Usual local order | 2 | $\approx 1.618$ |
| Bracket preserved? | No | No |

> \*After initialization, store and reuse the previous function value.

[原页截图](assets/c04r1/slides/slide-053.jpg)

---

## Slide 54 · An engineering use: nonlinear spring equilibrium

A spring resists displacement $u$ with force $F_r(u) = ku + \alpha u^3$.

Here $k = 1000$ N/m and $\alpha = 100$ N/m³; linear and nonlinear stiffness coefficients, respectively.

A static applied load of $1000$ N must balance the resisting force.

We need the displacement, rather than the force at a known displacement.

$$1000u + 100u^3 = 1000$$

> This idealized hardening spring links root finding with nonlinear structural analysis.

[原页截图](assets/c04r1/slides/slide-054.jpg)

---

## Slide 55 · A nonlinear spring model

![Nonlinear spring diagram: fixed support, load point, restoring force F_r(u), applied force F_applied, and displacement u](assets/c04r1/figures/fig-p055-01.png)

*Figure: A spring attached to a fixed support and a load point. Restoring force $F_r(u)$ points left; applied force $F_{\text{applied}}$ points right; $u$ is measured from the unloaded position ($u = 0$) to the displaced position.*

$$F_r(u) = ku + \alpha u^3$$

$$k = 1000\ \text{N/m} \qquad \alpha = 100\ \text{N/m}^3$$

$$\text{Equilibrium: } F_{\text{applied}} = F_r(u)$$

*u is displacement from the unloaded position (m). Forces shown are magnitudes for u > 0.*

[原页截图](assets/c04r1/slides/slide-055.jpg)

---

## Slide 56 · The spring residual has a physical meaning

Define $R(u) = 1000u + 100u^3 - 1000$, measured in newtons.

$R(u) < 0$: resistance is smaller than the applied load.

$R(u) > 0$: resistance exceeds the applied load.

Equilibrium occurs when $R(u) = 0$.

$$R'(u) = 1000 + 300u^2 > 0$$

> The increasing resistance gives one real equilibrium displacement.

[原页截图](assets/c04r1/slides/slide-056.jpg)

---

## Slide 57 · A physical starting estimate

![Resistance curve ku + αu³ and applied load 1000 N versus displacement u](assets/c04r1/figures/fig-p057-01.png)

*Figure: Resistance $ku + \alpha u^3$ (blue) and applied load = 1000 N (orange), with displacement $u$ (m) on the horizontal axis and force (N) on the vertical axis.*

Ignoring the cubic term gives the linear estimate $u_0 = F/k = 1$ m.

At $u = 1$ m, the full model resists 1100 N, so the displacement is too large.

At $u = 0.9$ m, resistance is 972.9 N, so the displacement is too small.

> The physical model supplies both an initial estimate and a bracket [0.9, 1] m.

[原页截图](assets/c04r1/slides/slide-057.jpg)

---

## Slide 58 · Worked example: Newton’s first spring update

At $u_0 = 1$ m, $R(u_0) = 100$ N.

The tangent stiffness is $R'(u_0) = 1300$ N/m.

The displacement correction is $-100/1300$ m.

$$u_1 = 1 - 100/1300 \approx 0.923076923\ \text{m}$$

> Force imbalance divided by stiffness gives a displacement correction.

[原页截图](assets/c04r1/slides/slide-058.jpg)

---

## Slide 59 · In-class exercise: finish the spring calculation

1. Evaluate $R(u_1)$ and $R'(u_1)$, using $u_1 = 0.923076923$ m.
2. Calculate the next Newton estimate $u_2$.
3. Check whether $|R(u_2)| \le 10^{-1}$ N.
4. Use $R'(u) \ge 1000$ N/m to bound the displacement error.

> Student work: 4 minutes. Keep units in the error bound.

[原页截图](assets/c04r1/slides/slide-059.jpg)

---

## Slide 60 · Exercise solution: spring equilibrium

$R(u_1) \approx 1.729631315$ N and $R'(u_1) \approx 1255.621302$ N/m.

$$u_2 = u_1 - R(u_1)/R'(u_1) \approx 0.9216994127\ \text{m}.$$

The remaining force imbalance is $|R(u_2)| \approx 0.000525$ N.

This satisfies the requested $10^{-1}$ N force tolerance.

What if $10^{-5}$ N is required?

> Report the displacement together with its residual or error bound.

[原页截图](assets/c04r1/slides/slide-060.jpg)

---

## Slide 61 · Exercise solution: what does the error mean?

At $u_2$, $|R(u_2)| \approx 0.000525$ N.

Since the tangent stiffness is at least $1000$ N/m:

$$|u_2 - r| \le |R(u_2)|/1000 \approx 5.252 \times 10^{-7}\ \text{m}.$$

*Displacement = force/stiffness.*

This bounds the numerical error in solving the idealized model.

It means $u_2$ is extremely close to the **exact solution of our mathematical equation**.

$$\text{Displacement error} \le 5.252 \times 10^{-4}\ \text{mm}$$

> Uncertainty in load, stiffness and the model itself is a separate question.

[原页截图](assets/c04r1/slides/slide-061.jpg)

---

## Slide 62 · The same spring solved by secant

Start with the physical bracket endpoints $u_0 = 0.9$ m and $u_1 = 1$ m.

| $n$ | $u_n$ (m) | $R(u_n)$ (N) |
|---:|---:|---:|
| 0 | 0.900000000 | -27.100000 |
| 1 | 1.000000000 | 100.000000 |
| 2 | 0.921321794 | -0.473294 |
| 3 | 0.921692419 | -0.008251 |
| 4 | 0.921698995 | 0.000001 |

> Both methods solve the same model. Their updates use different slope information.

[原页截图](assets/c04r1/slides/slide-062.jpg)

---

## Slide 63 · Discussion: which spring solver would you choose?

Here the derivative $R'(u) = 1000 + 300u^2$ is easy and 'inexpensive'.

Newton is a natural choice with the physical starting estimate.

If $R$ came from a costly simulation with no convenient derivative, secant could be attractive.

If convergence is uncertain, retain a sign-changing bracket as a safeguard.

> Method choice depends on information, cost and reliability.

[原页截图](assets/c04r1/slides/slide-063.jpg)

---

## Slide 64 · When should we stop?

| Check | Meaning |
|---|---|
| Error bound below tolerance | Accuracy is certified under the bound’s assumptions |
| Small change in $x$ | The iteration is nearly stationary |
| Small scaled residual | The equation is nearly satisfied |
| Iteration limit or invalid step | Stop and report that convergence was not confirmed |

> A small step alone can mean stagnation. A small residual alone can hide sensitivity.

[原页截图](assets/c04r1/slides/slide-064.jpg)

---

## Slide 65 · A practical safeguard: retain a bracket

Begin with continuous $f$ and a sign-changing interval $[a, b]$.

Try a Newton or secant step when its denominator and domain are acceptable.

If the proposed step is unsafe or outside the bracket, use the midpoint.

Update the sign-changing bracket after evaluating the new point.

> Force bisection periodically, or require sufficient bracket reduction, to guarantee progress.

[原页截图](assets/c04r1/slides/slide-065.jpg)

---

## Slide 66 · Method selection across Unit 2

| Situation | Reasonable choice |
|---|---|
| Continuous $f$, bracket $[a, b]$ | Bisection for a dependable bound |
| A contraction g(x) | Fixed-point iteration |
| Cheap $f'$, close initial value | Newton |
| Two estimates, no easy $f'$ | Secant |
| Speed and reliability | A bracketed method with safeguarded fast steps |

> Convergence order is one part of the decision.

[原页截图](assets/c04r1/slides/slide-066.jpg)

---

## Slide 67 · Do you know?

1. Why does Newton divide the residual by a derivative?
2. What does “local quadratic convergence” assume?
3. Why can secant take a step outside its initial interval?
4. What extra information turns a small residual into an error bound?

> Think well; then explain your answers.

[原页截图](assets/c04r1/slides/slide-067.jpg)

---

## Slide 68 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
- Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. Applied Numerical Methods with MATLAB for Engineers and Scientists. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
- Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
- Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c04r1/slides/slide-068.jpg)

---

## Slide 69 · Thanks for listening!

**Thanks for listening!**

**Q&A**

The class is over… but the numerical work continues — in your homework!

[原页截图](assets/c04r1/slides/slide-069.jpg)

---

## Slide 70 · Today’s homework

**Homework 1: Newton with an exponential**

Solve $f(x) = e^{-x} - x = 0$, starting with $x_0 = 0.5$.

Derive Newton’s update and calculate three updates.

Make a table of $n$, $x_n$ and $|f(x_n)|$. Use unrounded values internally.

On $[0, 1]$, justify uniqueness and bound $|x_3 - r|$ using the residual.

> Keep extra digits during iteration. No programming is required.

[原页截图](assets/c04r1/slides/slide-070.jpg)

---

## Slide 71 · Secant and method comparison

For $f(x) = x^3 + x - 1$, use secant with $x_0 = 0$ and $x_1 = 1$.

Calculate $x_2, x_3, x_4$ and $x_5$, and tabulate their residuals.

Use Newton from $x_0 = 0.5$ for three updates on the same equation.

Compare accuracy and evaluation counts. Explain why order alone is insufficient.

> Count two initial $f$ evaluations for secant, then one new $f$ value per update.

[原页截图](assets/c04r1/slides/slide-071.jpg)
