---
title: "Class 3 — Nonlinear Equations"
source_pdf: "Numercial Analysis 1 - Class 3 - R2 - by Mansour.pdf"
slide_count: 81
unit: "(2/8) Nonlinear Equations"
---

# Numerical Analysis I · Class 3 — Nonlinear Equations

> **来源**：`Numercial Analysis 1 - Class 3 - R2 - by Mansour.pdf` · 81 张幻灯片
> **单元**：(2/8) Nonlinear Equations
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes |
| 4 | Connection with Class 2 |
| 5 | Nonlinear Equations: What Are We Trying to Solve? |
| 6 | A practical question: water depth |
| 7 | From a physical question to an equation |
| 8 | Now We Have an Equation — What Next? |
| 9 | Roots and intersections |
| 10 | The graph helps us locate a root |
| 11 | The Intermediate Value Theorem |
| 12 | Existence and uniqueness are different |
| 13 | Exception: A sign change can be misleading |
| 14 | Exception: A root need not change the sign |
| 15 | In-class exercise: is a root guaranteed? |
| 16 | Exercise discussion: what the tests establish |
| 17 | Bisection: the central idea |
| 18 | The decision after one midpoint |
| 19 | Worked example: a cubic equation |
| 20 | Bisection step 1 |
| 21 | Bisection step 2 |
| 22 | Bisection step 3 |
| 23 | The first six midpoint calculations |
| 24 | Why the root remains inside |
| 25 | The bisection error bound |
| 26 | A shrinking bound does not mean halving actual error |
| 27 | A numerical check of the bound |
| 28 | How many midpoint evaluations are enough? |
| 29 | Worked iteration count |
| 30 | In-class exercise: bisection for √2 |
| 31 | Exercise solution: the first three steps |
| 32 | Exercise solution: the iteration count |
| 33 | A practical bisection stopping test |
| 34 | Participation exercise: bisection |
| 35 | Bisection as an algorithm |
| 36 | Returning to the spherical tank |
| 37 | The tank has one physically meaningful depth |
| 38 | Tank exercise: two manual iterations |
| 39 | Tank solution: interpreting the signs |
| 40 | Tank solution: the final accuracy statement |
| 41 | What bisection gives us |
| 42 | Fixed-point iteration: a different approach |
| 43 | What is a fixed point? |
| 44 | Equivalent equations, different update rules |
| 45 | An iteration that cycles |
| 46 | Absolute error \|xₙ − √2\| |
| 47 | A graph of the successful iteration |
| 48 | The derivative predicts local error behavior |
| 49 | What the local derivative tells us |
| 50 | The sign explains alternating approximations |
| 51 | A guarantee before we know the root |
| 52 | The fixed-point convergence theorem |
| 53 | One equation, three rearrangements |
| 54 | The derivative predicts local error behavior |
| 55 | Rearrangement A moves away from the root |
| 56 | Two convergent rearrangements: the first updates |
| 57 | A smaller slope magnitude gives faster convergence here |
| 58 | Why the theorem works: existence and uniqueness |
| 59 | Why the theorem works: error contraction |
| 60 | Worked example: Burden’s cubic as a fixed point |
| 61 | Check 1: the interval remains valid |
| 62 | Check 2: a derivative bound |
| 63 | The first three fixed-point updates |
| 64 | The fixed-point sequence and its errors |
| 65 | What does a smaller contraction factor mean? |
| 66 | An error bound before iteration |
| 67 | Worked a priori bound |
| 68 | An error bound from the most recent update |
| 69 | A justified stopping test for the cubic |
| 70 | In-class exercise: a polynomial fixed point |
| 71 | Polynomial fixed point exercise: worked solution |
| 72 | In-class exercise: the cosine fixed point |
| 73 | Cosine exercise: the convergence checks |
| 74 | Cosine exercise: the first four updates |
| 75 | Cosine exercise: are four updates enough? |
| 76 | The geometry of cosine iteration |
| 77 | Bisection and fixed-point iteration compared |
| 78 | Key references |
| 79 | Thanks for listening! |
| 80 | Today’s homework |
| 81 | ② a justified fixed-point iteration |

---

## Slide 1 · Numerical Analysis I

**From Mathematical Theory to Engineering Computation**

**Dr. Ahmed Al-Mansour**

mansour@buaa.edu.cn | Office: R1(3116)

Hangzhou International Innovation Institute  
Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree  
Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c03r2/slides/slide-001.jpg)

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

[原页截图](assets/c03r2/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes

- Formulate a scalar equation $f(x) = 0$ and select a meaningful interval.
- Apply **bisection** and justify its error bound.
- Construct a **fixed-point iteration** and test its convergence conditions.
- Use error estimates to stop and interpret a computed result.

[原页截图](assets/c03r2/slides/slide-003.jpg)

---

## Slide 4 · Connection with Class 2

Root error: distance between our approximation and the unknown root.

Residual: how closely our approximation satisfies the equation.

Convergence: approximations approach a root.

Convergence rate: how quickly their errors decrease.

$$\text{Root error} = |x_n - r|; \qquad \text{Residual} = f(x_n)$$

> A small residual alone does NOT guarantee a small root error.

[原页截图](assets/c03r2/slides/slide-004.jpg)

---

## Slide 5 · Nonlinear Equations: What Are We Trying to Solve?

A **nonlinear equation** contains an unknown in a nonlinear form, such as a power, a trigonometric function, or an exponential.

| Example | Equation |
|---|---|
| Polynomial | $x^3 + 4x^2 - 10 = 0$ |
| Trigonometric | $\cos x - x = 0$ |
| Exponential | $e^{-x} - x = 0$ |

Our goal is to find a value $r$, called a **root**, that satisfies:

$$f(r) = 0$$

Many nonlinear equations are difficult or impossible to solve using a convenient explicit formula. **Numerical methods produce successive approximations to a root, with a chosen level of accuracy.**

[原页截图](assets/c03r2/slides/slide-005.jpg)

---

## Slide 6 · A practical question: water depth

A spherical tank has radius $R = 1$ m.

We need to store $V = 1$ m³ of water.

What depth $h$ produces this volume?

The volume formula is available, but $h$ is the unknown.

![Spherical tank of radius R = 1 m with water to depth h measured from the bottom of the tank](assets/c03r2/figures/fig-p006-01.png)

*Diagram: a spherical tank of radius $R = 1$ m with centre $O$; the water depth $h$ is measured from the bottom of the tank ($h = 0$) to the water surface.*

$$V(h) = \pi h^2 (R - h/3), \qquad 0 \le h \le 2R$$

> We will return to this problem after learning bisection.

[原页截图](assets/c03r2/slides/slide-006.jpg)

---

## Slide 7 · From a physical question to an equation

Move the prescribed volume to the left-hand side.

- Positive $f(h)$: the tank contains too much water.
- Negative $f(h)$: the tank contains too little water.

$$f(h) = \pi h^2(1 - h/3) - 1 = 0$$

We need (a) root(s) for the depth that makes the volume mismatch zero.

[原页截图](assets/c03r2/slides/slide-007.jpg)

---

## Slide 8 · Now We Have an Equation — What Next?

Our physical problem has now been converted into a mathematical equation.

Suppose the model gives:   $f(x) = 0$

The numerical task is now:

*Find the value(s) of $x$ for which $f(x) = 0$*

These values are called **roots** or **zeros** of $f$.

Graphically, they are the points where:

$$y = f(x)$$

intersects the **x-axis**.

[原页截图](assets/c03r2/slides/slide-008.jpg)

---

## Slide 9 · Roots and intersections

A root $r$ satisfies $f(r) = 0$.

The equation $A(x) = B(x)$ becomes $f(x) = A(x) - B(x) = 0$.

An intersection of two curves is therefore a root-finding problem.

$$\cos x = x \quad \Leftrightarrow \quad \cos x - x = 0$$

> Use radians in every trigonometric calculation today.

[原页截图](assets/c03r2/slides/slide-009.jpg)

---

## Slide 10 · The graph helps us locate a root

![Graph of f(x) = x³ + 4x² − 10 crossing y = 0 between x = 1 and x = 2](assets/c03r2/figures/fig-p010-01.png)

*Graph of $f(x) = x^3 + 4x^2 - 10$ (blue) and $y = 0$ (gray); the curve crosses $y = 0$ between 1 and 2.*

The curve crosses $y = 0$ between 1 and 2. A graph suggests an interval. A theorem supplies the guarantee.

**In practice**, an initial interval may also come from physical limits, prior estimates, engineering knowledge, or others.

[原页截图](assets/c03r2/slides/slide-010.jpg)

---

## Slide 11 · The Intermediate Value Theorem

Suppose $f$ is continuous on $[a, b]$.

If $f(a)$ and $f(b)$ have opposite signs, at least one root lies inside the interval.

Continuity prevents the graph from jumping over zero.

$$f(a)f(b) < 0 \quad \Rightarrow \quad \text{some } r \in (a, b) \text{ has } f(r) = 0$$

> A sign change plus continuity guarantees existence.

[原页截图](assets/c03r2/slides/slide-011.jpg)

---

## Slide 12 · Existence and uniqueness are different

Again: remember that for a function continuous on $[a, b]$, opposite endpoint signs guarantee at least one root.

A strictly increasing or strictly decreasing function has at most one root.

Together, these facts can establish exactly one root.

$$f(x) = x^3 + 4x^2 - 10; \qquad f'(x) = 3x^2 + 8x > 0 \text{ on } [1, 2]$$

> $f(1) = -5$ and $f(2) = 14$: exactly one root lies in $[1, 2]$.

[原页截图](assets/c03r2/slides/slide-012.jpg)

---

## Slide 13 · Exception: A sign change can be misleading

For $f(x) = 1/x$, the values at $-1$ and $1$ have opposite signs.

Yet $1/x$ never equals zero.

The function is undefined at $x = 0$, so continuity fails on $[-1, 1]$.

$$f(-1) = -1, \qquad f(1) = 1, \qquad \text{but no root exists}$$

> Check the domain before applying a root-existence theorem.

[原页截图](assets/c03r2/slides/slide-013.jpg)

---

## Slide 14 · Exception: A root need not change the sign

![Graph of f(x) = (x − 1)² touching the x-axis at x = 1](assets/c03r2/figures/fig-p014-01.png)

*Graph of $f(x) = (x - 1)^2$: the curve touches the axis at $x = 1$ and turns upward.*

For $f(x) = (x - 1)^2$, the root is $r = 1$.

Both $f(0)$ and $f(2)$ are positive. The curve touches the axis and turns upward.

[原页截图](assets/c03r2/slides/slide-014.jpg)

---

## Slide 15 · In-class exercise: is a root guaranteed?

If a root is guaranteed, can you also establish uniqueness?

| Function and interval | Your decision |
|---|---|
| $x^3 + x - 1$ on $[0, 1]$ | Continuity? Signs? Monotonicity? |
| $1/(x - 1)$ on $[0, 2]$ | Check the domain. |
| $(x - 1)^2$ on $[0, 2]$ | Does the test detect this root? |

> Think about them …

[原页截图](assets/c03r2/slides/slide-015.jpg)

---

## Slide 16 · Exercise discussion: what the tests establish

| Case | Conclusion | Reason |
|---|---|---|
| $x^3 + x - 1$ | Exactly one root | Continuous, opposite signs; $f' = 3x^2 + 1 > 0$ |
| $1/(x - 1)$ | No root | Discontinuous at 1 and never zero |
| $(x - 1)^2$ | Root at 1 | Same endpoint sign; theorem does not detect it |

> A failed sufficient test is NOT proof that a root is absent.

[原页截图](assets/c03r2/slides/slide-016.jpg)

---

## Slide 17 · Bisection: the central idea

- Begin with a continuous function and a bracket $[a, b]$.
- Evaluate the function at the midpoint $c$.
- Keep the half with opposite endpoint signs.
- Repeat until the bracket is sufficiently narrow.

$$c = a + (b - a)/2$$

> Every retained interval still contains at least one root.

[原页截图](assets/c03r2/slides/slide-017.jpg)

---

## Slide 18 · The decision after one midpoint

| What happens? | What do we do? |
|---|---|
| $f(c) = 0$ | $c$ is a root in exact arithmetic; → Stop. |
| $f(a)$ and $f(c)$ have opposite signs | Keep $[a, c]$. |
| $f(c)$ and $f(b)$ have opposite signs | Keep $[c, b]$. |

> Keep a sign-changing interval, not simply the endpoint with smaller $|f|$.

[原页截图](assets/c03r2/slides/slide-018.jpg)

---

## Slide 19 · Worked example: a cubic equation

Find a root of $x^3 + 4x^2 - 10 = 0$ in $[1, 2]$.

Continuity and opposite signs establish existence.

Our goal is absolute root error below 0.001.

$$\text{Find: } f(1) = -5, \quad f(2) = 14$$

> Notation: $c_1$ is the first midpoint. The initial interval is $[a_1, b_1]$.

[原页截图](assets/c03r2/slides/slide-019.jpg)

---

## Slide 20 · Bisection step 1

Initial interval: $[1, 2]$.

Midpoint: $c_1 = (1 + 2)/2 = 1.5$.

$f(1.5) = 1.5^3 + 4(1.5)^2 - 10 = 2.375$.

$f(1) < 0$ and $f(1.5) > 0$, so keep $[1, 1.5]$.

> **New bracket:** $[1, 1.5]$

> The root lies to the left of 1.5.

[原页截图](assets/c03r2/slides/slide-020.jpg)

---

## Slide 21 · Bisection step 2

Current interval: $[1, 1.5]$.

Midpoint: $c_2 = 1.25$.

$f(1.25) = -1.796875$.

Both $f(1)$ and $f(1.25)$ are negative, so keep $[1.25, 1.5]$.

> **New bracket:** $[1.25, 1.5]$

> The root lies to the right of 1.25.

[原页截图](assets/c03r2/slides/slide-021.jpg)

---

## Slide 22 · Bisection step 3

Current interval: $[1.25, 1.5]$.

Midpoint: $c_3 = 1.375$.

$f(1.375) = 0.162109375$.

Opposite signs remain at 1.25 and 1.375.

> **New bracket:** $[1.25, 1.375]$

> We know where the root lies even though we do not know its value.

[原页截图](assets/c03r2/slides/slide-022.jpg)

---

## Slide 23 · The first six midpoint calculations

| $n$ | $a_n$ | $b_n$ | $c_n$ | $f(c_n)$ |
|---:|---:|---:|---:|---:|
| 1 | 1.000000 | 2.000000 | 1.500000 | +2.375000 |
| 2 | 1.000000 | 1.500000 | 1.250000 | -1.796875 |
| 3 | 1.250000 | 1.500000 | 1.375000 | +0.162109 |
| 4 | 1.250000 | 1.375000 | 1.312500 | -0.848389 |
| 5 | 1.312500 | 1.375000 | 1.343750 | -0.350983 |
| 6 | 1.343750 | 1.375000 | 1.359375 | -0.096409 |

> Values shown are rounded for display. Retain calculator precision.

[原页截图](assets/c03r2/slides/slide-023.jpg)

---

## Slide 24 · Why the root remains inside

- Initially, the bracket contains a root by continuity.
- The midpoint divides it into two halves.
- Unless the midpoint is a root, exactly one half retains opposite endpoint signs.
- Applying the same argument preserves a root at every step.

> The preserved sign change is the invariant of the algorithm.

[原页截图](assets/c03r2/slides/slide-024.jpg)

---

## Slide 25 · The bisection error bound

After $n - 1$ interval halvings, the current width is $(b - a)/2^{n-1}$.

The midpoint is at most half that width from a root in the interval.

$$|c_n - r| \le (b_n - a_n)/2 = (b - a)/2^n$$

*The greatest error that our method allows.*

> This bound uses the interval. It does not require the true root.

[原页截图](assets/c03r2/slides/slide-025.jpg)

---

## Slide 26 · A shrinking bound does not mean halving actual error

- The guaranteed error bound halves with each midpoint.
- An individual midpoint can be unusually close to the root.
- The next midpoint may be farther away, while still obeying its smaller bound.

$$\text{Bound: } E_n = (b - a)/2^n$$

> Bisection has a geometric error guarantee. Actual errors need NOT halve.

[原页截图](assets/c03r2/slides/slide-026.jpg)

---

## Slide 27 · A numerical check of the bound

| Midpoint | Approximation | Actual error ≈ | Guaranteed bound |
|---|---:|---:|---:|
| $c_8$ | 1.363281250 | 0.00194876 | 0.003906250 |
| $c_9$ | 1.365234375 | 0.00000436 | 0.001953125 |
| $c_{10}$ | 1.364257812 | 0.00097220 | 0.0009765625 |

> $c_9$ happens to be excellent. The bound remains valid for every row.

[原页截图](assets/c03r2/slides/slide-027.jpg)

---

## Slide 28 · How many midpoint evaluations are enough?

For a requested bound $\le \varepsilon$, require $(b - a)/2^N \le \varepsilon$.

Taking logarithms gives a required integer $N$.

For a strict inequality, check the final bound explicitly.

$$N \ge \log_2((b - a)/\varepsilon)$$

> $N$ counts midpoint evaluations, beginning with $c_1$.

[原页截图](assets/c03r2/slides/slide-028.jpg)

---

## Slide 29 · Worked iteration count

Initial interval $[1, 2]$, so $b - a = 1$.

Required absolute error: less than 0.001.

$N > \log_2(1000) \approx 9.966$. Choose $N = 10$.

$$1/2^{10} = 0.0009765625 < 0.001$$

> Ten midpoint evaluations guarantee the requested accuracy.

[原页截图](assets/c03r2/slides/slide-029.jpg)

---

## Slide 30 · In-class exercise: bisection for √2

Solve $f(x) = x^2 - 2 = 0$ on $[1, 2]$.

1. Compute $c_1$, $c_2$ and $c_3$. State each retained interval.
2. Give the guaranteed error bound for $c_3$.
3. How many midpoint evaluations guarantee error $< 10^{-4}$?

> Work individually for 4 minutes. Do not use $\sqrt{2}$ to run the method.

[原页截图](assets/c03r2/slides/slide-030.jpg)

---

## Slide 31 · Exercise solution: the first three steps

| $n$ | Current interval | $c_n$ | $f(c_n)$ | Retained interval |
|---:|---|---:|---:|---|
| 1 | $[1, 2]$ | 1.5 | +0.25 | $[1, 1.5]$ |
| 2 | $[1, 1.5]$ | 1.25 | -0.4375 | $[1.25, 1.5]$ |
| 3 | $[1.25, 1.5]$ | 1.375 | -0.109375 | $[1.375, 1.5]$ |

> For $c_3 = 1.375$, the bound is $1/2^3 = 0.125$.

[原页截图](assets/c03r2/slides/slide-031.jpg)

---

## Slide 32 · Exercise solution: the iteration count

Require $2^{-N} < 10^{-4}$.

$N > \log_2(10^4) \approx 13.288$.

The smallest integer is $N = 14$.

$$2^{-14} \approx 0.0000610352 < 0.0001$$

> The count depends on initial width and tolerance, not on the polynomial degree.

[原页截图](assets/c03r2/slides/slide-032.jpg)

---

## Slide 33 · A practical bisection stopping test

- At the current midpoint $c$, estimate error using $(b - a)/2$.
- Stop if that bound meets the chosen absolute tolerance.
- Also set a maximum number of iterations.
- Report the midpoint, its bound, and the final bracket.

$$(b - a)/2 \le \varepsilon$$

> A meaningful result includes a number and an accuracy statement.

[原页截图](assets/c03r2/slides/slide-033.jpg)

---

## Slide 34 · Participation exercise: bisection

Solve $f(x) = x^3 - x - 2 = 0$ on $[1, 2]$.

1. Show that a root exists in $[1, 2]$.
2. Perform five bisection iterations. Record the midpoint, its function value, and the interval retained.
3. State the approximate root and its guaranteed maximum absolute error.
4. How many midpoint evaluations guarantee error $< 10^{-6}$?

[原页截图](assets/c03r2/slides/slide-034.jpg)

---

## Slide 35 · Bisection as an algorithm

1. Check continuity, endpoint roots and opposite signs.
2. Compute $c = a + (b - a)/2$ and $f(c)$.
3. Test the error bound or an exact root.
4. Replace the endpoint with the same sign as $f(c)$.
5. Repeat, subject to the iteration limit.

> Each new midpoint needs one new function evaluation.

[原页截图](assets/c03r2/slides/slide-035.jpg)

---

## Slide 36 · Returning to the spherical tank

- $R = 1$ m and the target volume is 1 m³.
- Find $h$ from $f(h) = \pi h^2(1 - h/3) - 1 = 0$.
- Physical domain: $0 \le h \le 2$ m.
- A depth tolerance of 0.001 m means 1 mm.

> The tolerance refers to depth, not volume.

[原页截图](assets/c03r2/slides/slide-036.jpg)

---

## Slide 37 · The tank has one physically meaningful depth

![Plot of V(h) against depth h with the horizontal line for required volume 1 m³](assets/c03r2/figures/fig-p037-01.png)

*Volume $V$ (m³) versus depth $h$ (m): the blue curve is $V(h)$; the orange line is the required volume $1$ m³.*

$f(0) = -1$ and $f(1) = 2\pi/3 - 1 \approx 1.0944$. Thus $[0, 1]$ brackets the required depth.

$V'(h) = \pi h(2 - h) > 0$ for $0 < h < 2$.

> Volume increases with depth, so the physical solution is unique.

[原页截图](assets/c03r2/slides/slide-037.jpg)

---

## Slide 38 · Tank exercise: two manual iterations

Use $[0, 1]$ and $f(h) = \pi h^2(1 - h/3) - 1$.

1. Calculate the first two midpoints and their function values.
2. State the retained interval after each step.
3. Determine the count needed to guarantee depth error < 1 mm.

> Work in pairs for 5 minutes. Use meters throughout.

[原页截图](assets/c03r2/slides/slide-038.jpg)

---

## Slide 39 · Tank solution: interpreting the signs

| $n$ | $h_n$ (m) | $f(h_n)$ (m³) | Interpretation | Retain |
|---:|---:|---:|---|---|
| 1 | 0.500000 | -0.345502 | Too little water | $[0.5, 1]$ |
| 2 | 0.750000 | +0.325359 | Too much water | $[0.5, 0.75]$ |

> Ten midpoint evaluations guarantee a depth error below 0.001 m.

[原页截图](assets/c03r2/slides/slide-039.jpg)

---

## Slide 40 · Tank solution: the final accuracy statement

After 10 midpoint evaluations:

| Quantity | Result |
|---|---|
| Computed depth $h_{10}$ | 0.6357421875 m |
| Bracket used for $h_{10}$ | $[0.6347656250, 0.6367187500]$ m |
| Guaranteed depth error | $\le 0.0009765625$ m |
| Independent reference depth | $\approx 0.635500806$ m |

> The numerical depth uncertainty is below 1 mm.

[原页截图](assets/c03r2/slides/slide-040.jpg)

---

## Slide 41 · What bisection gives us

| Strength | Limitation |
|---|---|
| Guaranteed convergence under its assumptions | Requires a continuous sign-changing bracket |
| A computable root-error bound | Only one bit of interval information per halving |
| No derivative needed | Can miss even-multiplicity roots in a sign scan |
| Simple implementation | Correct signs still depend on reliable arithmetic |

> Bisection is a useful baseline when reliability matters.

[原页截图](assets/c03r2/slides/slide-041.jpg)

---

## Slide 42 · Fixed-point iteration: a different approach

Instead of repeatedly shrinking an interval, repeatedly update a value.

Rewrite the equation in the form $x = g(x)$.

Choose $x_0$ and calculate $x_1, x_2, x_3, \ldots$

$$x_{n+1} = g(x_n)$$

> The choice of $g$ determines whether the iteration succeeds.

[原页截图](assets/c03r2/slides/slide-042.jpg)

---

## Slide 43 · What is a fixed point?

- A fixed-point $r$ remains unchanged when $g$ acts on it.
- If $g(r) = r$, another update returns exactly the same value.
- Graphically, it is an intersection of $y = g(x)$ and $y = x$.

$$g(r) = r$$

> A fixed point of $g$ solves the original equation only if the rearrangement is valid.

[原页截图](assets/c03r2/slides/slide-043.jpg)

---

## Slide 44 · Equivalent equations, different update rules

Consider $x^2 - 2 = 0$ for $x > 0$.

Dividing $x^2 = 2$ by $x$ gives $\mathbf{x = 2/x}$.

Adding $x$ to both sides of $x^2 = 2$ gives $x(x + 1) = x + 2 \to \mathbf{x = (x + 2)/(x + 1)}$.

$$g_1(x) = 2/x \qquad g_2(x) = (x + 2)/(x + 1)$$

> Both have the positive fixed point $\sqrt{2}$. Their iterations behave differently.

[原页截图](assets/c03r2/slides/slide-044.jpg)

---

## Slide 45 · An iteration that cycles

With $g_1(x) = 2/x$ and $x_0 = 1$:

$$x_1 = 2/1 = 2$$

$$x_2 = 2/2 = 1$$

The same two values repeat indefinitely.

$$1, 2, 1, 2, 1, 2, \ldots$$

> An algebraically correct rearrangement can produce a useless iteration.

[原页截图](assets/c03r2/slides/slide-045.jpg)

---

## Slide 46 · Absolute error |xₙ − √2|

With $g_2(x) = \frac{x+2}{x+1}$ and $x_0 = 1$, we get the following:

| $n$ | $x_n$ | $\lvert x_n - \sqrt{2} \rvert$ |
|---:|---:|---:|
| 0 | 1.000000000 | 0.414213562 |
| 1 | 1.500000000 | 0.085786438 |
| 2 | 1.400000000 | 0.014213562 |
| 3 | 1.416666667 | 0.002453104 |
| 4 | 1.413793103 | 0.000420459 |
| 5 | 1.414285714 | 0.000072152 |
| 6 | 1.414201183 | 0.000012379 |

[原页截图](assets/c03r2/slides/slide-046.jpg)

---

## Slide 47 · A graph of the successful iteration

![Staircase iteration path for g(x) = (x + 2)/(x + 1) and y = x, converging to √2](assets/c03r2/figures/fig-p047-01.png)

*Iteration path for $g(x) = (x + 2)/(x + 1)$: vertical motion evaluates $g(x_n)$, horizontal motion transfers the output to $y = x$.*

The intersection occurs at $r = \sqrt{2}$.

Vertical motion evaluates $g(x_n)$.

Horizontal motion transfers that output to the line $y = x$.

> The staircase moves toward the fixed point.

[原页截图](assets/c03r2/slides/slide-047.jpg)

---

## Slide 48 · The derivative predicts local error behavior

Write $x_{n+1} - r = g(x_n) - g(r)$.

For $x_n$ close to $r$, a first-order Taylor approximation gives:

$$x_{n+1} - r \approx g'(r)(x_n - r)$$

> After taking magnitudes: $e_{n+1} \approx |g'(r)| e_n$.

[原页截图](assets/c03r2/slides/slide-048.jpg)

---

## Slide 49 · What the local derivative tells us

| Value of $\lvert g'(r) \rvert$ | Typical local behavior |
|---|---|
| $0 < \lvert g'(r) \rvert < 1$ | Attraction with linear convergence |
| $\lvert g'(r) \rvert > 1$ | Repulsion of nearby errors |
| $\lvert g'(r) \rvert = 1$ | This test alone is inconclusive |
| $g'(r) = 0$ | Potentially faster convergence; higher terms matter |

> Local convergence assumes a sufficiently close starting value.

[原页截图](assets/c03r2/slides/slide-049.jpg)

---

## Slide 50 · The sign explains alternating approximations

If $0 < g'(r) < 1$, nearby signed errors tend to keep their sign.

If $-1 < g'(r) < 0$, nearby signed errors tend to alternate.

In both cases, the magnitude decreases.

$$\text{Signed error} \approx g'(r) \times \text{previous signed error}$$

> Alternation can accompany convergence. It is not itself a failure.

[原页截图](assets/c03r2/slides/slide-050.jpg)

---

## Slide 51 · A guarantee before we know the root

A local test at $r$ is useful, but $r$ is the unknown.

Instead, choose an interval $[a, b]$ and check $g$ throughout it.

Two conditions matter: the iteration stays inside, and $g$ contracts distances, where $q$ is a contraction factor.

$$g([a, b]) \subseteq [a, b] \qquad \text{and} \qquad |g'(x)| \le q < 1$$

> An interval-wide bound provides a usable convergence guarantee.

[原页截图](assets/c03r2/slides/slide-051.jpg)

---

## Slide 52 · The fixed-point convergence theorem

Let $g$ be continuous on $[a, b]$ and differentiable inside it.

Assume $g(x)$ lies in $[a, b]$ for every $x$ in $[a, b]$.

Assume $|g'(x)| \le q < 1$ throughout the interior.

Then there is exactly one fixed point $r$ in $[a, b]$, and every starting value $x_0$ in the interval converges to $r$.

> These are sufficient conditions. Failure of a condition does not automatically imply divergence.

[原页截图](assets/c03r2/slides/slide-052.jpg)

---

## Slide 53 · One equation, three rearrangements

Solve $x^2 + x - 3 = 0$ for $x > 0$. Use the same starting value $x_0 = 1.5$.

| Choice | Algebraic rearrangement | Iteration function |
|:---:|---|---|
| A | $x = 3 - x^2$ | $A(x) = 3 - x^2$ |
| B | $x(x + 1) = 3$ | $B(x) = 3/(x + 1)$ |
| C | $x^2 = 3 - x$ | $C(x) = \sqrt{3 - x}$ |

Reference root: $r = (\sqrt{13} - 1)/2 \approx 1.302775638$.

> If not given, use $x_0$.

> **Question:** Which rearrangement will converge, and which will need fewer updates?

[原页截图](assets/c03r2/slides/slide-053.jpg)

---

## Slide 54 · The derivative predicts local error behavior

Near the fixed point: $e_{n+1} \approx |g'(r)| e_n$, where $e_n = |x_n - r|$.

| Choice | Derivative $g'(x)$ | $\lvert g'(r) \rvert$ | Local prediction |
|:---:|---|---:|---|
| A | $-2x$ | 2.60555 | Errors grow |
| B | $-3/(x + 1)^2$ | 0.56574 | Errors shrink |
| C | $-1/[2\sqrt{3 - x}]$ | 0.38380 | Errors shrink faster |

All three slopes at $r$ are negative. Nearby errors switch sides.

> A smaller derivative magnitude at the root predicts faster local error reduction.

[原页截图](assets/c03r2/slides/slide-054.jpg)

---

## Slide 55 · Rearrangement A moves away from the root

$$x_{n+1} = 3 - x_n^2, \qquad \text{starting from } x_0 = 1.5$$

| $n$ | Calculation | $x_n$ |
|---:|---|---:|
| 0 | Starting value | 1.500000 |
| 1 | $3 - (1.5)^2$ | 0.750000 |
| 2 | $3 - (0.75)^2$ | 2.437500 |
| 3 | $3 - (2.4375)^2$ | -2.941406 |

At the positive root, $|A'(r)| \approx 2.606 > 1$.

> Correct algebra alone does not guarantee a useful fixed-point iteration.

[原页截图](assets/c03r2/slides/slide-055.jpg)

---

## Slide 56 · Two convergent rearrangements: the first updates

Use $x_0 = 1.5$ for both. Each update uses the latest approximation.

| Step | B: $x_{n+1} = 3/(x_n + 1)$ | C: $x_{n+1} = \sqrt{3 - x_n}$ |
|:---:|---|---|
| 1 | $3/(1.5 + 1) = 1.200000000$ | $\sqrt{3 - 1.5} = 1.224744871\ldots$ |
| 2 | $3/(1.2 + 1) \approx 1.363636364$ | $\sqrt{3 - 1.224744871\ldots} \approx 1.332387004\ldots$ |

Both approach $r \approx 1.302775638$. **C** is closer after these two updates.

> The derivative predicts behaviour. The iteration table lets us check that prediction.

[原页截图](assets/c03r2/slides/slide-056.jpg)

---

## Slide 57 · A smaller slope magnitude gives faster convergence here

Actual errors $e_n = |x_n - r|$, using the reference root for comparison.

| Update $n$ | Error for B | Error for C |
|---:|---:|---:|
| 0 | 0.1972244 | 0.1972244 |
| 2 | 0.0608607 | 0.0296114 |
| 4 | 0.0192583 | 0.0043736 |
| 6 | 0.0061416 | 0.0006445 |
| 8 | 0.0019634 | 0.0000949 |
| 10 | 0.0006282 | 0.0000140 |

**First actual error below 0.001:** B needs 10 updates; C needs 6.

> C uses fewer updates here. Overall efficiency also depends on the cost of each update.

[原页截图](assets/c03r2/slides/slide-057.jpg)

---

## Slide 58 · Why the theorem works: existence and uniqueness

Existence: $h(x) = g(x) - x$ satisfies: $h(a) = g(a) - a \ge 0$ and $h(b) = g(b) - b \le 0$.

Continuity gives a zero of $h$, hence a fixed point of $g$ exists.

Uniqueness: if $r$ and $s$ were distinct fixed points, the mean value theorem would give the contradiction below.

$$|r - s| = |g(r) - g(s)| \le q|r - s|$$

> Interval preservation supplies existence. Contraction supplies uniqueness.

[原页截图](assets/c03r2/slides/slide-058.jpg)

---

## Slide 59 · Why the theorem works: error contraction

Because $g$ maps the interval into itself, every iterate stays there.

The mean value theorem gives a point $\xi_n$ between $x_n$ and $r$.

$$e_{n+1} = |g'(\xi_n)| e_n \le q e_n$$

> Repeatedly applying the bound gives $e_n \le q^n e_0$, which tends to zero.

[原页截图](assets/c03r2/slides/slide-059.jpg)

---

## Slide 60 · Worked example: Burden’s cubic as a fixed point

Return to $x^3 + 4x^2 - 10 = 0$ on $[1, 2]$.

Find how many updates we need to reach error below $10^{-5}$.

Factor: $x^2(x + 4) = 10$.

For the positive root, take the positive square root.

$$x = \sqrt{10/(x + 4)}; \qquad g(x) = \sqrt{10/(x + 4)}$$

[原页截图](assets/c03r2/slides/slide-060.jpg)

---

## Slide 61 · Check 1: the interval remains valid

$g$ decreases on $[1, 2]$, so its extreme values occur at the endpoints.

$g(2) = \sqrt{10/6} \approx 1.290994$.

$g(1) = \sqrt{2} \approx 1.414214$.

$$g([1, 2]) = [1.290994\ldots, 1.414214\ldots] \subset [1, 2]$$

> Every update from this interval stays inside it.

[原页截图](assets/c03r2/slides/slide-061.jpg)

---

## Slide 62 · Check 2: a derivative bound

Write $g(x) = \sqrt{10}\,(x + 4)^{-1/2}$.

Then $g'(x) = -\sqrt{10}/[2(x + 4)^{3/2}]$.

The largest magnitude on $[1, 2]$ occurs at $x = 1$.

> Chosen as an upper bound for this example, slightly greater than the calculated value.

$$|g'(x)| \le \sqrt{10}/(2 \cdot 5^{3/2}) \approx 0.141421 < 1/7$$

> Use $q = 1/7$ as a simple valid contraction bound.

[原页截图](assets/c03r2/slides/slide-062.jpg)

---

## Slide 63 · The first three fixed-point updates

Start at $x_0 = 1.5$

$$x_1 = \sqrt{10/5.5} \approx 1.348399725$$

$$x_2 = \sqrt{10/5.348399725\ldots} \approx 1.367376372$$

$$x_3 = \sqrt{10/5.367376372\ldots} \approx 1.364957015$$

> Keep full precision between steps. The displayed values are rounded.

[原页截图](assets/c03r2/slides/slide-063.jpg)

---

## Slide 64 · The fixed-point sequence and its errors

| $n$ | $x_n$ | Actual error ≈ | $e_{n+1}/e_n \approx$ |
|---:|---:|---:|---:|
| 0 | 1.500000000 | 0.134769987 | — |
| 1 | 1.348399725 | 0.016830288 | 0.124882 |
| 2 | 1.367376372 | 0.002146359 | 0.127530 |
| 3 | 1.364957015 | 0.000272998 | 0.127191 |
| 4 | 1.365264748 | 0.000034735 | 0.127234 |
| 5 | 1.365225594 | 0.000004419 | 0.127229 |

> The error ratio approaches $|g'(r)| \approx 0.12723$.

[原页截图](assets/c03r2/slides/slide-064.jpg)

---

## Slide 65 · What does a smaller contraction factor mean?

![Log-scale plot of q^n against the number of updates n for q = 0.2 and q = 0.9](assets/c03r2/figures/fig-p065-01.png)

*$\log_{10}(q^n)$ versus the number of updates $n$: the blue line is $q = 0.2$ and the orange line is $q = 0.9$.*

- A bound $q = 0.2$ keeps at most one fifth of the current error.
- A bound $q = 0.9$ may retain almost all of it.
- The verified bound is $q = 1/7 \approx 0.142857$. The observed error ratios approach 0.12723. Good start!
- The guarantee $e_{n+1} \le q^n e_n$ becomes much weaker as $q$ approaches 1.

> A convergent iteration can still be too slow for practical use.

[原页截图](assets/c03r2/slides/slide-065.jpg)

---

## Slide 66 · An error bound before iteration

Since $r$ lies in $[a, b]$, the starting error obeys $e_0 \le \max(x_0 - a, b - x_0)$.

Combine this fact with $e_n \le q^n e_0$.

$$e_n \le q^n \max(x_0 - a, b - x_0)$$

> An a priori bound predicts accuracy before running the iteration.

[原页截图](assets/c03r2/slides/slide-066.jpg)

---

## Slide 67 · Worked a priori bound

For our cubic: $q = 1/7$ and $x_0 = 1.5$ on $[1, 2]$.

Therefore $e_n \le 0.5(1/7)^n$.

At $n = 6$, the bound is about $4.25 \times 10^{-6}$.

$$e_6 \le 0.5/7^6 \approx 0.00000425 < 0.00001$$

> Six updates are sufficient to guarantee error below $10^{-5}$.

[原页截图](assets/c03r2/slides/slide-067.jpg)

---

## Slide 68 · An error bound from the most recent update

Let $d_n = |x_n - x_{n-1}|$. Future steps are at most $q$ times the previous step.

The remaining distance to the limit is at most their sum, and $g$ reduces distance by a factor of at most $q$, we can reach an equation where:

$$e_n \le [q/(1 - q)] d_n$$

> Keep in mind that a small step is useful evidence of accuracy, only when we interpret it using a justified error bound.

[原页截图](assets/c03r2/slides/slide-068.jpg)

---

## Slide 69 · A justified stopping test for the cubic

Here $q = 1/7$, so $q/(1 - q) = 1/6$.

The fifth update gives $x_5 \approx 1.365225594$.

$d_5 = |x_5 - x_4| \approx 0.000039154$.

$$e_5 \le d_5/6 \approx 0.000006526 < 10^{-5}$$

> Even five updates certify the target, using the observed step size.

[原页截图](assets/c03r2/slides/slide-069.jpg)

---

## Slide 70 · In-class exercise: a polynomial fixed point

Consider:

$$x^2 + x - 3 = 0 \qquad x \in [1, 1.5]$$

1. Rearrange the equation as $x = f(x)$.
2. Show that $g(x) = f(x)$ maps $[1, 1.5]$ into itself.
3. Show that $q = 0.5$ is a valid contraction bound.
4. Starting at $x_0 = 1$, calculate four updates.
5. Estimate the error at $x_4$ using the a posteriori bound.

[原页截图](assets/c03r2/slides/slide-070.jpg)

---

## Slide 71 · Polynomial fixed point exercise: worked solution

**Step 1: Rearrange the equation**

*A little math to find the iteration rule:* $x = \sqrt{3 - x}$

**Step 2: Check the interval**

$$\sqrt{1.5} \le g(x) \le \sqrt{2}$$

**Step 3: Check the derivative**

$$|g'(x)| \le \frac{1}{2\sqrt{1.5}}$$

**Step 4: Calculate four updates**

| Step $n$ | Calculation | Approximation $x_n$ |
|---:|---|---:|
| 0 | Starting value | 1.000000000 |
| 1 | $\sqrt{3 - x_0}$ | 1.414213562 |
| 2 | $\sqrt{3 - x_1}$ | 1.259280127 |
| 3 | $\sqrt{3 - x_2}$ | 1.319363435 |
| 4 | $\sqrt{3 - x_3}$ | 1.296393677 |

**Step 5: Calculate the error bound**

$$\frac{q}{1 - q} = \frac{0.5}{0.5} = 1.0, \qquad \text{therefore: } |x_4 - r| \le |x_4 - x_3|$$

[原页截图](assets/c03r2/slides/slide-071.jpg)

---

## Slide 72 · In-class exercise: the cosine fixed point

Solve $x = \cos x$ using $x_0 = 0.5$, in radians.

1. Show that $g(x) = \cos x$ maps $[0.5, 1]$ into itself.
2. Verify that $q = 0.85$ bounds $|g'(x)|$ on this interval.
3. Compute $x_1$ through $x_4$.
4. Does the a posteriori bound certify error $< 0.001$ at $x_4$?

> Work individually for 6 minutes. Calculate before viewing the solution.

[原页截图](assets/c03r2/slides/slide-072.jpg)

---

## Slide 73 · Cosine exercise: the convergence checks

On $[0.5, 1]$, cosine decreases.

$$g([0.5, 1]) = [\cos 1, \cos 0.5] \approx [0.540302, 0.877583]$$

This interval lies inside $[0.5, 1]$.

$$|g'(x)| = \sin x \le \sin 1 \approx 0.841471 < 0.85$$

Using the largest derivative magnitude over the whole interval—not just its value at one endpoint.

> The theorem guarantees convergence from every $x_0$ in $[0.5, 1]$.

[原页截图](assets/c03r2/slides/slide-073.jpg)

---

## Slide 74 · Cosine exercise: the first four updates

| $n$ | Calculation | $x_n$ |
|---:|---|---:|
| 0 | Starting value | 0.500000000 |
| 1 | $\cos(0.5)$ | 0.877582562 |
| 2 | $\cos(0.877582562\ldots)$ | 0.639012494 |
| 3 | $\cos(0.639012494\ldots)$ | 0.802685101 |
| 4 | $\cos(0.802685101\ldots)$ | 0.694778027 |

> The iterates alternate around $r \approx 0.739085133$.

[原页截图](assets/c03r2/slides/slide-074.jpg)

---

## Slide 75 · Cosine exercise: are four updates enough?

$d_4 = |0.694778027 - 0.802685101| \approx 0.107907074$.

$q/(1 - q) = 0.85/0.15 \approx 5.666667$.

The resulting bound is about 0.61147.

$$e_4 \le [0.85/(1 - 0.85)]d_4 \approx 0.61147$$

> This bound does not certify 0.001 accuracy. More updates are needed.

[原页截图](assets/c03r2/slides/slide-075.jpg)

---

## Slide 76 · The geometry of cosine iteration

![Cobweb diagram of g(x) = cos x and y = x converging to the fixed point](assets/c03r2/figures/fig-p076-01.png)

*Cosine iteration path: $g(x) = \cos x$ and $y = x$ intersect once in this interval; the negative slope produces alternating approximations.*

The curve $y = \cos x$ crosses the line $y = x$ once in this interval.

The negative slope produces alternating approximations.

Its magnitude below 1 pulls nearby steps toward the intersection.

[原页截图](assets/c03r2/slides/slide-076.jpg)

---

## Slide 77 · Bisection and fixed-point iteration compared

| Question | Bisection | Fixed-point iteration |
|---|---|---|
| What must we choose? | A sign-changing bracket | An update rule and starting value |
| Main guarantee | Continuity and opposite signs | Invariant interval and contraction |
| Error information | Half the current interval width | Bounds using $q$ and step size |
| Main limitation | Predictable but slow refinement | A poor rearrangement can fail |

> The best method depends on what you can justify about the problem.

[原页截图](assets/c03r2/slides/slide-077.jpg)

---

## Slide 78 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
- Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. Applied Numerical Methods with MATLAB for Engineers and Scientists. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
- Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
- Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c03r2/slides/slide-078.jpg)

---

## Slide 79 · Thanks for listening!

**Thanks for listening!**

**Q&A**

The class is over… but the numerical work continues — in your homework!

[原页截图](assets/c03r2/slides/slide-079.jpg)

---

## Slide 80 · Today’s homework

**① a certified bisection result**

Use $f(x) = x^3 + x - 1$ on $[0, 1]$.

Show that exactly one root lies in the interval.

Calculate the first four midpoints and retained intervals.

Find the count that guarantees absolute error $< 10^{-4}$.

State the error bound for your fourth midpoint.

> Submit a clear calculation table and your stopping argument.

[原页截图](assets/c03r2/slides/slide-080.jpg)

---

## Slide 81 · ② a justified fixed-point iteration

**② a justified fixed-point iteration**

Solve $x = e^{-x}$ on $[0.49, 0.7]$, starting from $x_0 = 0.5$.

Show that $g$ maps this interval into itself.

Verify that $q = 0.62$ is a valid derivative bound.

Calculate four updates and estimate $e_4$ using the latest step.

Continue until the a posteriori bound is below 0.001.

> Keep full precision during iteration. Round only the table display.

[原页截图](assets/c03r2/slides/slide-081.jpg)
