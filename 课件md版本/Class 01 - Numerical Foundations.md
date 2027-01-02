---
title: "Class 1 — Numerical Foundations"
source_pdf: "Numercial Analysis 1 - Class 1 - by Mansour.pdf"
slide_count: 53
unit: "(1/8) Numerical Foundations"
---

# Numerical Analysis I · Class 1 — Numerical Foundations

> **来源**：`Numercial Analysis 1 - Class 1 - by Mansour.pdf` · 53 张幻灯片
> **单元**：(1/8) Numerical Foundations
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of content |
| 3 | Main References |
| 4 | Assessment |
| 5 | Table of content |
| 6 | Learning outcomes |
| 7 | Is this statement true or false? |
| 8 | The computer is correct — but the numbers are approximate |
| 9 | The real question is reliability |
| 10 | Numerical analysis is the study of reliable approximation solutions |
| 11 | Why do engineers need numerical methods? |
| 12 | The obvious calculation is not always the best one |
| 13 | Method 1 repeats the same powers of x |
| 14 | Method 2 computes each power only once |
| 15 | Method 3 evaluates from the inside out |
| 16 | The same answer can require very different work |
| 17 | A numerical answer passes through several approximations |
| 18 | Why do numerical methods prefer polynomials? |
| 19 | Taylor’s theorem replaces a function with a polynomial |
| 20 | Taylor polynomials form a hierarchy of approximations |
| 21 | Worked example: approximate e^0.2 |
| 22 | Every added term sharply improves e^0.2 |
| 23 | In-class problem: approximate cos(0.2) |
| 24 | Task 1: Approximate |
| 25 | Task 2: Compare with the more accurate value |
| 26 | Task 3: Calculate the absolute error |
| 27 | Task 4: Identify the source of the error |
| 28 | Why is the error approximately 0.00006658? |
| 29 | Absolute and relative error answer different questions |
| 30 | The same absolute error can mean very different things |
| 31 | The same absolute error can mean very different things |
| 32 | Worked example: strain-sensor accuracy |
| 33 | Which prediction is more accurate? |
| 34 | A smaller absolute error can still be relatively worse |
| 35 | In-class problem: A canteen meal and a laptop |
| 36 | 1. Canteen Meal |
| 37 | 2. Laptop |
| 38 | Comparison |
| 39 | Chopping and rounding keep different approximations |
| 40 | 1. Chopping |
| 41 | 2. Rounding |
| 42 | Which Has the Smaller Error? |
| 43 | Machine epsilon measures spacing near 1 |
| 44 | Epsilon could cause a catastrophic error! |
| 45 | Cancellation … |
| 46 | Real-Life Example: Weighing a Small Object |
| 47 | What happened? |
| 48 | Five ideas should now guide every computation |
| 49 | Key references |
| 50 | Thanks for listening! |
| 51 | Today’s homework |
| 52 | Today’s homework |
| 53 | Today’s homework |

---

## Slide 1 · Numerical Analysis I

*From Mathematical Theory to Engineering Computation*

**Dr. Ahmed Al-Mansour**

**mansour@buaa.edu.cn** | Office: R1(3116)

Hangzhou International Innovation Institute  
Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree  
Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c01/slides/slide-001.jpg)

---

## Slide 2 · Table of content

- **(1/8) Numerical Foundations:** numerical errors, conditioning, convergence and stability
- **(2/8) Nonlinear Equations:** bisection, fixed-point iteration, Newton’s method, secant method
- **(3/8) Numerical Interpolation:** polynomial, Hermite, spline interpolations, and interpolation error
- **(4/8) Least-Squares Approximation:** with experimental-data fitting
- **(5/8) Computational Data Fitting:** computer-assisted experimental-data fitting and result evaluation
- **(6/8) Differentiation and Integration:** including composite quadrature and Gaussian quadrature
- **(7/8) Linear Systems:** including Gaussian elimination, LU factorization, Jacobi, and Gauss-Seidel
- **(8/8) Numerical ODEs:** including Euler and Runge-Kutta methods

[原页截图](assets/c01/slides/slide-002.jpg)

---

## Slide 3 · Main References

**Primary textbooks**

1. Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
2. Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
3. Class PPTs.

**Supplementary references**

1. Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
2. Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
3. Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
4. Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c01/slides/slide-003.jpg)

---

## Slide 4 · Assessment

**Following a balanced 50/50:**

- Class participation: 10%
- Attendance: 10%
- Homework and/or quizzes: 10%
- Mid-term: 20% (Nov.)
- Final exam: 50%

[原页截图](assets/c01/slides/slide-004.jpg)

---

## Slide 5 · Table of content

- **(1/8) Numerical Foundations:** numerical errors, conditioning, convergence and stability
- **(2/8) Nonlinear Equations:** bisection, fixed-point iteration, Newton’s method, secant method
- **(3/8) Numerical Interpolation:** polynomial, Hermite, spline interpolations, and interpolation error
- **(4/8) Least-Squares Approximation:** with experimental-data fitting
- **(5/8) Computational Data Fitting:** computer-assisted experimental-data fitting and result evaluation
- **(6/8) Differentiation and Integration:** including composite quadrature and Gaussian quadrature
- **(7/8) Linear Systems:** including Gaussian elimination, LU factorization, Jacobi, and Gauss-Seidel
- **(8/8) Numerical ODEs:** including Euler and Runge-Kutta methods

[原页截图](assets/c01/slides/slide-005.jpg)

---

## Slide 6 · Learning outcomes

**Learning outcomes:**

- Explain why numerical methods are necessary.
- Distinguish exact and approximate solutions.
- Identify modeling, data, truncation, and round-off errors.
- Calculate absolute and relative errors.
- Explain how computers represent real numbers.
- Recognize loss of precision in floating-point calculations.

[原页截图](assets/c01/slides/slide-006.jpg)

---

## Slide 7 · Is this statement true or false?

```matlab
>> 0.1 + 0.2 == 0.3
```

**Predict before running MATLAB.**

**TRUE** · **FALSE** · **UNSURE**

[原页截图](assets/c01/slides/slide-007.jpg)

---

## Slide 8 · The computer is correct — but the numbers are approximate

| Real-number arithmetic | Floating-point arithmetic |
|---|---|
| $0.1 + 0.2 = 0.3$ | $\operatorname{fl}(0.1) + \operatorname{fl}(0.2) \neq \operatorname{fl}(0.3)$ |
| *How we deal with numbers on paper* | *How computers approximately stores numbers due to limited binary digits* |

> **Real-number arithmetic and floating-point arithmetic are NOT identical.**

[原页截图](assets/c01/slides/slide-008.jpg)

---

## Slide 9 · The real question is reliability

A computer can calculate quickly. Numerical analysis asks:

### Can we trust the result?

| ACCURACY | CONVERGENCE | STABILITY | EFFICIENCY |
|---|---|---|---|
| How close? | Does it improve? | Do errors grow? | At what cost? |

[原页截图](assets/c01/slides/slide-009.jpg)

---

## Slide 10 · Numerical analysis is the study of reliable approximation solutions

> Numerical analysis develops and studies algorithms for obtaining reliable approximate solutions to mathematical problems.

**1 APPROXIMATE → 2 IMPLEMENT → 3 EVALUATE → 4 INTERPRET**

MATLAB supports the analysis; it is NOT the purpose of the course.

[原页截图](assets/c01/slides/slide-010.jpg)

---

## Slide 11 · Why do engineers need numerical methods?

1. **No convenient analytical solution** — Nonlinear equations and many differential equations
2. **Exact evaluation is impractical** — Large models and repeated calculations
3. **The inputs are measured data** — Sensors and experiments contain uncertainty
4. **A decision is needed in real time** — Control, robotics, monitoring, and optimization

[原页截图](assets/c01/slides/slide-011.jpg)

---

## Slide 12 · The obvious calculation is not always the best one

Evaluate at $x = 1/2$

$$P(x) = 2x^4 + 3x^3 - 3x^2 + 5x - 1$$

Every approach gives the same mathematical value:

$$P(1/2) = 5/4 = 1.25$$

> **The numerical question: how many additions and multiplications are required?**

[原页截图](assets/c01/slides/slide-012.jpg)

---

## Slide 13 · Method 1 repeats the same powers of x

Substitute $x = 1/2$ directly into every term

$$2\left(\tfrac{1}{2}\cdot\tfrac{1}{2}\cdot\tfrac{1}{2}\cdot\tfrac{1}{2}\right) + 3\left(\tfrac{1}{2}\cdot\tfrac{1}{2}\cdot\tfrac{1}{2}\right) - 3\left(\tfrac{1}{2}\cdot\tfrac{1}{2}\right) + 5\left(\tfrac{1}{2}\right) - 1$$

| Term | Multiplications |
|:---|---:|
| $2x^4$ | 4 |
| $3x^3$ | 3 |
| $-3x^2$ | 2 |
| $5x$ | 1 |

**10 MULTIPLICATIONS** · **4 ADDITIONS**

[原页截图](assets/c01/slides/slide-013.jpg)

---

## Slide 14 · Method 2 computes each power only once

**Step 1 • Build the powers sequentially**

- $x^2 = x\cdot x$ → 0.25
- $x^3 = x^2\cdot x$ → 0.125
- $x^4 = x^3\cdot x$ → 0.0625

**3 multiplications**

**Step 2 • Reuse the stored powers**

$$2x^4 + 3x^3 - 3x^2 + 5x - 1$$

4 coefficient multiplications + 4 additions

The repeated work disappears, but the polynomial still has the same value.

**7 MULTIPLICATIONS** · **4 ADDITIONS**

[原页截图](assets/c01/slides/slide-014.jpg)

---

## Slide 15 · Method 3 evaluates from the inside out

Rewrite the same polynomial in *nested* form

$$P(x) = -1 + x[5 + x(-3 + x(3 + 2x))]$$

| Step | Operation | Value |
|---|---:|---:|
| START | | 2 |
| → | × ½, + 3 | 4 |
| → | × ½, − 3 | −1 |
| → | × ½, + 5 | 9/2 |
| → | × ½, − 1 | 5/4 |

Each stage uses exactly one multiplication and one addition.

**4 MULTIPLICATIONS** · **4 ADDITIONS**

![Horner's method stage diagram](assets/c01/figures/fig-p015-01.png)

*Figure: START 2 → × ½, + 3 → 4 → × ½, − 3 → −1 → × ½, + 5 → 9/2 → × ½, − 1 → 5/4.*

[原页截图](assets/c01/slides/slide-015.jpg)

---

## Slide 16 · The same answer can require very different work

| Approach | Multiplications | Additions | Total operations |
|---|---:|---:|---:|
| 1 Direct evaluation | 10 | 4 | 14 |
| 2 Store powers | 7 | 4 | 11 |
| 3 Horner’s method | 4 | 4 | 8 |

> **GENERAL DEGREE d**
>
> Horner requires **d multiplications + d additions**
>
> *What do you learn?*

> Eight instead of fourteen operations matters when $P(x)$ is evaluated millions of times or in real time; *efficiency factor, NOT final exact answer.*

[原页截图](assets/c01/slides/slide-016.jpg)

---

## Slide 17 · A numerical answer passes through several approximations

**Physical system → Mathematical model → Numerical method → Computer result → Engineering decision**

- **Physical system** — Reality ≠ model → *Modelling errors*
- **Mathematical model** — Parameters uncertain → *Data errors*
- **Numerical method** — Method truncated → *Truncation errors*
- **Computer result** — Finite arithmetic → *Round-off errors*
- **Engineering decision**

> Error or uncertainty can enter at every stage.

> An excellent system can still inherit errors from the model and data.

[原页截图](assets/c01/slides/slide-017.jpg)

---

## Slide 18 · Why do numerical methods prefer polynomials?

Functions such as $e^x$, $\sin x$, $\cos x$, and $\ln x$ are essential—but computers ultimately execute simple arithmetic.

**DIFFICULT FUNCTION** $f(x)$ → **TAYLOR POLYNOMIAL** $P_n(x)$ ($+, -, \times, \div$) → **COMPUTED VALUE** (fast + controlled)

> Taylor’s theorem provides both the polynomial and a remainder that estimates what was omitted.

[原页截图](assets/c01/slides/slide-018.jpg)

---

## Slide 19 · Taylor’s theorem replaces a function with a polynomial

$$f(x) = f(a) + f'(a)(x-a) + \frac{f''(a)(x-a)^2}{2!} + \cdots + R_n(x)$$

> $R_n(x)$ is the remainder — the truncation error.

![Plot of e^x, 1+x, and 1+x+x^2/2 over -1 to 1](assets/c01/figures/fig-p019-01.png)

*Figure: $e^x$ (blue), $1+x$ (red), and $1+x+x^2/2$ (green) for $-1 \le x \le 1$; the vertical axis runs from 0.0 to 3.0.*

[原页截图](assets/c01/slides/slide-019.jpg)

---

## Slide 20 · Taylor polynomials form a hierarchy of approximations

Around $x = a$

| Taylor polynomial | Expression | Type |
|---|---|---|
| $P_0(x)$ | $f(a)$ | constant |
| $P_1(x)$ | $f(a) + f'(a)(x-a)$ | linear |
| $P_2(x)$ | $P_1(x) + \dfrac{f''(a)(x-a)^2}{2!}$ | quadratic |
| $P_3(x)$ | $P_2(x) + \dfrac{f'''(a)(x-a)^3}{3!}$ | cubic |

> Each new term uses another derivative and captures more local behavior of $f(x)$.

[原页截图](assets/c01/slides/slide-020.jpg)

---

## Slide 21 · Worked example: approximate e^0.2

**Use the quadratic Taylor approximation**

$$e^x \approx 1 + x + \frac{x^2}{2}$$

$$e^{0.2} \approx 1 + 0.2 + \frac{0.2^2}{2} = 1.22$$

**Reference value**

$$e^{0.2} \approx 1.22140276$$

**Absolute difference**

$$\lvert 1.22140276 - 1.22\rvert \approx 1.40276 \times 10^{-3}$$

> The arithmetic is correct; stopping the series creates the error.

[原页截图](assets/c01/slides/slide-021.jpg)

---

## Slide 22 · Every added term sharply improves e^0.2

Expansion about $a = 0$ • Reference value $e^{0.2} = 1.221402758\ldots$

| Polynomial | Approximation at $x = 0.2$ | Absolute error |
|---|---:|---:|
| $P_0 = 1$ | 1.000000000 | $2.214 \times 10^{-1}$ |
| $P_1 = 1 + x$ | 1.200000000 | $2.140 \times 10^{-2}$ |
| $P_2 = 1 + x + x^2/2!$ | 1.220000000 | $1.403 \times 10^{-3}$ |
| $P_3 = P_2 + x^3/3!$ | 1.221333333 | $6.943 \times 10^{-5}$ |
| $P_4 = P_3 + x^4/4!$ | 1.221400000 | $2.758 \times 10^{-6}$ |

0 terms beyond the constant → four additional terms → **≈ 80,000× smaller error**

[原页截图](assets/c01/slides/slide-022.jpg)

---

## Slide 23 · In-class problem: approximate cos(0.2)

$$\cos x \approx 1 - \frac{x^2}{2}$$

1. Approximate $\cos(0.2)$.
2. Compare it with 0.98006658.
3. Calculate the absolute error.
4. Identify the source of the error.

> **Hint: remember the derivatives:**
>
> - $\cos x$ @ 0 → 1
> - $-\sin x$ → 0
> - $-\cos x$ → −1
> - and so on …

**Work individually …**

[原页截图](assets/c01/slides/slide-023.jpg)

---

## Slide 24 · Task 1: Approximate

Start with:

$$\cos x \approx 1 - \frac{x^2}{2}$$

Substitute $x = 0.2$:

First, calculate the square:

$$(0.2)^2 = 0.04$$

Divide by 2:

$$\frac{0.04}{2} = 0.02$$

Subtract from 1:

$$1 - 0.02 = 0.98$$

Therefore:

$$\cos(0.2) \approx 0.98$$

[原页截图](assets/c01/slides/slide-024.jpg)

---

## Slide 25 · Task 2: Compare with the more accurate value

The more accurate value is:

$$\cos(0.2) \approx 0.98006658$$

Comparison:

| Result | Value |
|---|---:|
| Taylor approximation | 0.98000000 |
| More accurate value | 0.98006658 |

The Taylor approximation is slightly smaller than the more accurate value.

[原页截图](assets/c01/slides/slide-025.jpg)

---

## Slide 26 · Task 3: Calculate the absolute error

The absolute error is:

$$E_{\mathrm{abs}} = \lvert \text{true value} - \text{approximate value}\rvert$$

Substitute the values:

$$E_{\mathrm{abs}} = \lvert 0.98006658 - 0.98\rvert$$

Write both values with the same number of decimal places:

$$E_{\mathrm{abs}} = \lvert 0.98006658 - 0.98000000\rvert$$

Therefore:

$$E_{\mathrm{abs}} = 0.00006658$$

Using scientific notation:

$$\boxed{E_{\mathrm{abs}} = 6.658 \times 10^{-5}}$$

*Is this a small error?*

[原页截图](assets/c01/slides/slide-026.jpg)

---

## Slide 27 · Task 4: Identify the source of the error

The complete Taylor series for cosine is:

$$\cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \cdots$$

However, we used only:

$$\cos x \approx 1 - \frac{x^2}{2}$$

We omitted the terms:

$$\frac{x^4}{4!} - \frac{x^6}{6!} + \cdots$$

Therefore, the main source of error is:

> **Taylor–series *truncation error***

“Truncation” means stopping an infinite series after only a few terms.

[原页截图](assets/c01/slides/slide-027.jpg)

---

## Slide 28 · Why is the error approximately 0.00006658?

The first omitted term is:

$$\frac{x^4}{4!}$$

For $x = 0.2$:

$$\frac{(0.2)^4}{24} = \frac{0.0016}{24} \approx 0.00006667$$

This is very close to the actual error:

$$0.00006658$$

This happens because the first omitted term usually provides a good estimate of the truncation error when $x$ is small.

If we include this term:

$$\cos(0.2) \approx 1 - \frac{(0.2)^2}{2} + \frac{(0.2)^4}{24} \to \cos(0.2) \approx 0.98 + 0.00006667 \approx 0.98006667$$

This is much closer to: 0.98006658

**Main Idea**

*More Taylor terms generally produce a more accurate approximation.*

[原页截图](assets/c01/slides/slide-028.jpg)

---

## Slide 29 · Absolute and relative error answer different questions

Exact value: $p$ · Approximation: $p^*$

| ABSOLUTE ERROR | RELATIVE ERROR | PERCENTAGE ERROR |
|---|---|---|
| $E_{\mathrm{abs}} = \lvert p - p^*\rvert$ | $E_{\mathrm{rel}} = \lvert p - p^*\rvert / \lvert p\rvert$ | $E_{\%} = 100\,E_{\mathrm{rel}}$ |
| How large is the difference? | How large relative to $p$? | Relative error as a percent |

*Relative error is undefined when $p = 0$; use an appropriate absolute scale instead.*

[原页截图](assets/c01/slides/slide-029.jpg)

---

## Slide 30 · The same absolute error can mean very different things

| Quantity | Reference | Approximation | Absolute error | Percentage error |
|---|---:|---:|---:|---:|
| Runway distance | 1000 m | 999 m | 1 m | ? |
| Obstacle clearance | 10 m | 9 m | 1 m | ? |

> **Calculate the percentage errors?**

[原页截图](assets/c01/slides/slide-030.jpg)

---

## Slide 31 · The same absolute error can mean very different things

| Quantity | Reference | Approximation | Absolute error | Percentage error |
|---|---:|---:|---:|---:|
| Runway distance | 1000 m | 999 m | 1 m | 0.1% |
| Obstacle clearance | 10 m | 9 m | 1 m | 10% |

> Interpret error relative to the **scale**, **tolerance**, and **consequences** of the problem.

[原页截图](assets/c01/slides/slide-031.jpg)

---

## Slide 32 · Worked example: strain-sensor accuracy

| REFERENCE | COMPUTED |
|---|---|
| $p = 0.00250$ | $p^* = 0.00243$ |

*strain is dimensionless*

$$E_{\mathrm{abs}} = \lvert 0.00250 - 0.00243\rvert = 0.00007 = 7 \times 10^{-5}$$

$$E_{\mathrm{rel}} = 0.00007 / 0.00250 = 0.028 = 2.8\%\ (E\%)$$

> **Is 2.8% sufficient? The answer requires an engineering tolerance — not mathematics alone.**

[原页截图](assets/c01/slides/slide-032.jpg)

---

## Slide 33 · Which prediction is more accurate?

| Model | Reference displacement | Predicted displacement |
|---|---:|---:|
| A | 20.5 mm | 20.0 mm |
| B | 0.50 mm | 0.60 mm |

**Calculate for each model:**

1. Absolute error
2. Relative error
3. Percentage error

> **Which model is relatively more accurate?**

[原页截图](assets/c01/slides/slide-033.jpg)

---

## Slide 34 · A smaller absolute error can still be relatively worse

| | MODEL A | MODEL B |
|---|---:|---:|
| $E_{\mathrm{abs}}$ | 0.5 mm | 0.10 mm |
| $E_{\mathrm{rel}}$ | $0.5 / 20.5 \approx 2.44\%$ | $0.10 / 0.50 = 20\%$ |

**Model B has the smaller absolute error; Model A has much better relative accuracy.**

[原页截图](assets/c01/slides/slide-034.jpg)

---

## Slide 35 · In-class problem: A canteen meal and a laptop

Two students receive incorrect prices:

| Purchase | Correct price | Recorded price |
|---|---:|---:|
| Canteen meal | ¥10.00 | ¥10.50 |
| Laptop | ¥5,000 | ¥5,030 |

**Which price error is worse?**

[原页截图](assets/c01/slides/slide-035.jpg)

---

## Slide 36 · 1. Canteen Meal

**Absolute error**

$$E_{\mathrm{abs}} = \lvert \text{recorded price} - \text{correct price}\rvert$$

$$E_{\mathrm{abs}} = \lvert 10.50 - 10.00\rvert = \text{¥}0.50$$

**Relative error**

$$E_{\mathrm{rel}} = \frac{E_{\mathrm{abs}}}{\lvert \text{correct value}\rvert}$$

$$E_{\mathrm{rel}} = \frac{0.50}{10.00} = 0.05$$

**Percentage error**

$$E_{\%} = 0.05 \times 100\% = 5\%$$

Therefore: **Meal error: ¥0.50 or 5%**

[原页截图](assets/c01/slides/slide-036.jpg)

---

## Slide 37 · 2. Laptop

**Absolute error**

$$E_{\mathrm{abs}} = \lvert 5010 - 5000\rvert = \text{¥}30$$

**Relative error**

$$E_{\mathrm{rel}} = \frac{30}{5000} = 0.006$$

**Percentage error**

$$E_{\%} = 0.006 \times 100\% = 0.6\%$$

Therefore: **Laptop error: ¥30 or 0.6%**

[原页截图](assets/c01/slides/slide-037.jpg)

---

## Slide 38 · Comparison

| Purchase | Absolute error | Percentage error |
|---|---:|---:|
| Canteen meal | ¥0.50 | 5% |
| Laptop | ¥30.00 | 0.6% |

The meal has a much smaller absolute error:

$$\text{¥}0.50 < \text{¥}10$$

However, it has a much larger relative error:

$$5\% > 0.6\%$$

In fact:

$$\frac{5\%}{0.6\%} = 8.333$$

The meal error is relatively 8.333 times worse than the laptop error.

**Main Lesson**

> The *size of an error* must be compared with the *size of the original value*.

[原页截图](assets/c01/slides/slide-038.jpg)

---

## Slide 39 · Chopping and rounding keep different approximations

$$\pi = 3.14159265\ldots$$

| CHOPPING | ROUNDING |
|---|---|
| Keep the first five digits | Use the next digit to decide |
| **3.1415** | **3.1416** |

> **Which representation has the smaller error?**

[原页截图](assets/c01/slides/slide-039.jpg)

---

## Slide 40 · 1. Chopping

Chopping means keeping the allowed digits and simply deleting everything after them.

Keep the first five significant digits:

$$3.141\boxed{5}9265\ldots$$

Therefore:

$$\pi_{\mathrm{chop}} = 3.1415$$

Its absolute error is:

$$E_{\mathrm{chop}} = \lvert \pi - 3.1415\rvert$$

$$= \lvert 3.14159265\ldots - 3.1415\rvert$$

$$\boxed{E_{\mathrm{chop}} \approx 0.00009265}$$

or:

$$E_{\mathrm{chop}} \approx 9.265 \times 10^{-5}$$

[原页截图](assets/c01/slides/slide-040.jpg)

---

## Slide 41 · 2. Rounding

For rounding, keep five significant digits but examine the next digit:

$$3.141\boxed{5}\underline{9}265\ldots$$

The next digit is 9. Because $9 \ge 5$, increase the last retained digit from 5 to 6:

$$\pi_{\mathrm{round}} = 3.1416$$

Its absolute error is:

$$E_{\mathrm{round}} = \lvert 3.14159265\ldots - 3.1416\rvert$$

$$\boxed{E_{\mathrm{round}} \approx 0.00000735}$$

or:

$$E_{\mathrm{round}} \approx 7.35 \times 10^{-6}$$

[原页截图](assets/c01/slides/slide-041.jpg)

---

## Slide 42 · Which Has the Smaller Error?

| Method | Representation | Absolute error |
|---|---:|---:|
| Chopping | 3.1415 | 0.00009265 |
| Rounding | 3.1416 | 0.00000735 |

Because:

$$0.00000735 < 0.00009265$$

we conclude:

> The *rounded representation* 3.1416 *has the smaller error.*

In this example, rounding is:

$$\frac{0.00009265}{0.00000735} \approx 12.6$$

times more accurate than chopping.

[原页截图](assets/c01/slides/slide-042.jpg)

---

## Slide 43 · Machine epsilon measures spacing near 1

$$\varepsilon_{\mathrm{mach}} \approx 2.220446049250313 \times 10^{-16}$$

**previous float** — **1** — **next float**

distance = $\varepsilon_{\mathrm{mach}}$

```matlab
>> eps
```

**Clear?**

*Spacing changes with magnitude; epsilon is defined locally near 1.*

[原页截图](assets/c01/slides/slide-043.jpg)

---

## Slide 44 · Epsilon could cause a catastrophic error!

### Floating-point addition is not always associative

Let $a = 10^{16}$, $b = -10^{16}$, $c = 1$.

| $(a + b) + c$ | $a + (b + c)$ |
|---|---|
| $= (10^{16} - 10^{16}) + 1$ | $\approx 10^{16} + (-10^{16})$ |
| $= 1$ | $= 0$ |

> Mathematically equivalent evaluation orders can produce different computer results.

[原页截图](assets/c01/slides/slide-044.jpg)

---

## Slide 45 · Cancellation …

*Subtracting nearly equal numbers destroys information*

$$p = 0.54617 \qquad q = 0.54601$$

Exact difference: $p - q = 0.00016$

**Four-digit rounding**

$$0.5462 - 0.5460 = 0.0002$$

**Relative error = 25%**

**WHERE THIS APPEARS**

- Small displacement from large coordinates
- Strain from nearly equal measurements
- Derivatives from closely spaced data
- Small residuals in iterative methods

**CATASTROPHIC DECISION**

[原页截图](assets/c01/slides/slide-045.jpg)

---

## Slide 46 · Real-Life Example: Weighing a Small Object

Suppose a student tries to find the mass of a small object using a bathroom scale. The actual measurements are:

| Measurement | Value |
|---|---:|
| Student holding the object | 70.04 kg |
| Student without the object | 70.00 kg |

The object’s mass is calculated by subtraction: $70.04 - 70.00 = 0.04\ \text{kg} = 40\ \text{g}$

However, suppose the scale displays only one decimal place. It stores both measurements as:

$$70.04 \to 70.0$$

$$70.00 \to 70.0$$

The computer then calculates:

$$70.0 - 70.0 = 0.0\ \text{kg}$$

It incorrectly suggests that the object has no mass.

[原页截图](assets/c01/slides/slide-046.jpg)

---

## Slide 47 · What happened?

The two measurements were nearly equal. When they were subtracted, their common digits cancelled:

$$70.0 - 70.0$$

The useful information was contained in the small digits that had already been removed by rounding.

> Subtracting *nearly equal numbers* can destroy the information contained in their difference.

The better solution is to weigh the small object directly using a more sensitive scale.

[原页截图](assets/c01/slides/slide-047.jpg)

---

## Slide 48 · Five ideas should now guide every computation

- **01** Numerical methods produce approximations.
- **02** Error can enter through the model, data, method, or computer.
- **03** Absolute and relative errors answer different questions.
- **04** Most real numbers cannot be stored exactly in finite binary.
- **05** Algebraically equivalent formulas may behave differently on a computer.

[原页截图](assets/c01/slides/slide-048.jpg)

---

## Slide 49 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
- Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. Applied Numerical Methods with MATLAB for Engineers and Scientists. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
- Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
- Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c01/slides/slide-049.jpg)

---

## Slide 50 · Thanks for listening!

**Q&A**

The class is over… but the numerical errors continue —  
in your homework!

[原页截图](assets/c01/slides/slide-050.jpg)

---

## Slide 51 · Today’s homework

> **①** Using Taylor’s polynomial for: $\sin(x) \approx x - \dfrac{x^3}{6}$

1. Approximate $\sin(0.2)$.
2. Compare it with 0.1986693308.
3. Calculate the absolute error.
4. Identify the source of the error.

**Show all calculation steps**

[原页截图](assets/c01/slides/slide-051.jpg)

---

## Slide 52 · Today’s homework

> **②** A new student estimated several expenses before checking the actual prices. Complete the table.

| Expense | Estimated price $p^*$ | Actual price $p$ | Absolute error | Relative error | Percentage error |
|---|---:|---:|---:|---:|---:|
| Metro trip | ¥5 | ¥2 | | | |
| Lunch | ¥30 | ¥14 | | | |
| SIM package | ¥30 | ¥60 | | | |
| Rice cooker | ¥140 | ¥120 | | | |

**Find:**

1. Absolute error
2. Relative error
3. Percentage error
4. Largest error

[原页截图](assets/c01/slides/slide-052.jpg)

---

## Slide 53 · Today’s homework

**③**

```matlab
format long

0.1 + 0.2 == 0.3

(1e16 + (-1e16)) + 1

1e16 + ((-1e16) + 1)

eps
```

**FOR EACH LINE**

1. Predict the output
2. Run the command
3. Explain the result
4. Name the numerical issue

[原页截图](assets/c01/slides/slide-053.jpg)
