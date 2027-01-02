---
title: "Class 7 — Least-Squares Approximation"
source_pdf: "Numercial Analysis 1 - Class 7 - R2 - by Mansour.pdf"
slide_count: 72
unit: "(4/8) Least-Squares Approximation"
---

# Numerical Analysis I · Class 7 — Least-Squares Approximation

> **来源**：`Numercial Analysis 1 - Class 7 - R2 - by Mansour.pdf` · 72 张幻灯片
> **单元**：(4/8) Least-Squares Approximation
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes: |
| 4 | Class 6 review: Hermite interpolation |
| 5 | Class 6 review: cubic splines |
| 6 | Why experimental data need a different goal |
| 7 | The course moves from interpolation to fitting |
| 8 | A laboratory question: calibrating a load sensor |
| 9 | The scatter plot suggests a line |
| 10 | A line has two adjustable coefficients |
| 11 | From measured data to a fitted line |
| 12 | From measured data to a fitted line |
| 13 | A residual is a vertical mismatch |
| 14 | The residuals on the graph |
| 15 | Why adding signed residuals is misleading |
| 16 | Squaring gives a usable fitting objective |
| 17 | A tiny worked example: choosing a constant |
| 18 | Quick exercise: comparing two predictions |
| 19 | Quick exercise: solution |
| 20 | The least-squares line minimizes one function |
| 21 | What ordinary least squares assumes |
| 22 | Calculus finds the stationary point |
| 23 | The derivative with respect to the intercept |
| 24 | The derivative with respect to the slope |
| 25 | Two normal equations determine the line |
| 26 | A direct formula for the coefficients |
| 27 | When the line is uniquely determined |
| 28 | Worked example: the calibration task |
| 29 | Step 1: build the calculation table |
| 30 | Step 2: substitute into the equations |
| 31 | Step 3: solve for the slope |
| 32 | Step 4: solve for the intercept |
| 33 | Step 5: the fitted line on the data |
| 34 | Step 6: predict a signal and interpret it |
| 35 | Step 7: calculate every residual |
| 36 | Two useful arithmetic checks |
| 37 | Does joining the endpoints give the same fit? |
| 38 | In-class exercise: a second calibration |
| 39 | Exercise solution: the sum table |
| 40 | Exercise solution: the two coefficients |
| 41 | Exercise solution: prediction and residuals |
| 42 | Exercise solution: check the result |
| 43 | From finding coefficients to judging the fit |
| 44 | RMSE reports mismatch in the output units |
| 45 | Worked RMSE calculation for the load sensor |
| 46 | In-class check: calculate RMSE |
| 47 | RMSE check: solution |
| 48 | A baseline for comparison: predict the mean |
| 49 | R² measures improvement over the mean |
| 50 | One unusual reading can move the fitted line |
| 51 | What to check before accepting a calibration |
| 52 | Residual plots reveal what one number hides |
| 53 | When a straight-line misses curvature |
| 54 | The quadratic model adds one coefficient |
| 55 | The same derivative idea gives three equations |
| 56 | Worked quadratic: prepare the sums |
| 57 | Worked quadratic: substitute the sums |
| 58 | Worked quadratic: solve and predict |
| 59 | Worked quadratic: residuals and RMSE |
| 60 | The quadratic captures the curved trend |
| 61 | In-class exercise: a quadratic fit |
| 62 | Quadratic exercise: solve the coefficients |
| 63 | Quadratic exercise: residual check |
| 64 | Exact fitting can predict poorly between readings |
| 65 | In-class check: predictions on new measurements |
| 66 | New-data check: solution |
| 67 | A practical fitting workflow |
| 68 | The main ideas to keep |
| 69 | Key references |
| 70 | Thanks for listening! |
| 71 | Today’s homework |
| 72 | Today’s homework |

---

## Slide 1 · Numerical Analysis I

**Numerical Analysis I**

*From Mathematical Theory to Engineering Computation*

**Dr. Ahmed Al-Mansour**

mansour@buaa.edu.cn | Office: R1(3116)

Hangzhou International Innovation Institute
Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree
Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c07r2/slides/slide-001.jpg)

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

[原页截图](assets/c07r2/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes:

- Fit a straight line and interpret its coefficients and units.
- Calculate residuals, $SSE$, $RMSE$ and $R^2$.
- Fit a quadratic using the same least-squares idea.
- Check a model using residual plots and new measurements.

> Every calculation should end with an interpretation of the experimental result.

[原页截图](assets/c07r2/slides/slide-003.jpg)

---

## Slide 4 · Class 6 review: Hermite interpolation

- Hermite matches supplied values and slopes.
- Two endpoint values and two slopes determine a polynomial of degree at most 3.
- For position versus time, the supplied slopes are velocities.

$$H(x_i) = y_i, \qquad H'(x_i) = m_i$$

> The measurements and derivative conditions are matched exactly.

[原页截图](assets/c07r2/slides/slide-004.jpg)

---

## Slide 5 · Class 6 review: cubic splines

- A cubic spline joins low-degree polynomial pieces.
- At each interior knot, values and first and second derivatives match.
- A natural spline has zero second derivative at its outer endpoints.

> A smooth interpolating spline still passes through every supplied data value.

[原页截图](assets/c07r2/slides/slide-005.jpg)

---

## Slide 6 · Why experimental data need a different goal

- Repeated measurements usually show some scatter.
- Interpolation follows every measured value, including its measurement error.
- A simple fitted curve can describe the overall trend without matching every point.

> Today we choose a model and allow small mismatches to the measurements.

[原页截图](assets/c07r2/slides/slide-006.jpg)

---

## Slide 7 · The course moves from interpolation to fitting

| Completed | Today | Next |
|---|---|---|
| Numerical foundations | Least-squares approximation | Computer-assisted data fitting |
| Nonlinear equations | Experimental-data evaluation | Larger datasets processing |
| Polynomial, Hermite and spline interpolation | Lines and quadratic curves | Reporting numerical results |

> The next practical session can reuse today’s datasets and calculations.

[原页截图](assets/c07r2/slides/slide-007.jpg)

---

## Slide 8 · A laboratory question: calibrating a load sensor

- Apply known loads $x$ and record the sensor signal $y$.
- We want a formula that predicts signal from load.
- A straight-line trend is plausible over this working range.

| Load $x$ (kN) | 0 | 1 | 2 | 3 | 4 |
|---:|---:|---:|---:|---:|---:|
| Signal $y$ (mV) | 1 | 2 | 4 | 4 | 6 |

> Illustrative calibration data. The scatter makes exact agreement with one line impossible.

[原页截图](assets/c07r2/slides/slide-008.jpg)

---

## Slide 9 · The scatter plot suggests a line

- Each dot is one measurement.
- The signal generally increases with load.
- Our task is to choose the position and slope of one ‘representative’ line.

![Scatter plot of signal y (mV) against load x (kN), with five measurement points](assets/c07r2/figures/fig-p009-01.png)

*Scatter plot: Signal $y$ (mV) vs. Load $x$ (kN); legend: Measurements.*

> Plot the data before choosing a fitting model.

[原页截图](assets/c07r2/slides/slide-009.jpg)

---

## Slide 10 · A line has two adjustable coefficients

- Use $\hat{y} = a + bx$; $\hat{y}$ read “y-hat”
- $a$ is the intercept: predicted signal at $x = 0$.
- $b$ is the slope: change in predicted signal per unit increase in $x$.

$$\hat{y} = a + bx$$

> The hat identifies a model prediction. The measured value remains $y$.

[原页截图](assets/c07r2/slides/slide-010.jpg)

---

## Slide 11 · From measured data to a fitted line

**Our goal:** find a straight line that describes the overall relationship between load and signal:

$$\hat{y} = a + bx$$

Here, $a$ and $b$ are the two unknown coefficients we will calculate. $\hat{y}$ means the signal **predicted by the line**. To apply this, we write:

$$\hat{y}_i = a + bx_i, \qquad i = 1, 2, \ldots, n$$

| Measurement number | Load $x$ (kN) | Measured signal $y$ (mV) |
|---:|---:|---:|
| 1 | 0 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 4 |
| 4 | 3 | 4 |
| 5 | 4 | 6 |

[原页截图](assets/c07r2/slides/slide-011.jpg)

---

## Slide 12 · From measured data to a fitted line

| Symbol | Meaning in this class |
|---|---|
| $n$ | Number of measured pairs |
| $i$ | Row number, from $1$ to $n$ |
| $x_i;\ y_i$ | Input and measured output in row $i$ |
| $\hat{y}_i = a + bx_i$ | Predicted output at the same input |
| $r_i = y_i - \hat{y}_i$ | Residual: measured output minus predicted output |

[原页截图](assets/c07r2/slides/slide-012.jpg)

---

## Slide 13 · A residual is a vertical mismatch

- At a measured input $x_i$, compare $y_i$ with the line’s prediction $\hat{y}_i$.
- A positive residual means the point lies above the line.
- A negative residual means the point lies below the line.

$$r_i = y_i - (a + bx_i)$$

> This residual compares a prediction with a measurement, not with an unknown true value.

[原页截图](assets/c07r2/slides/slide-013.jpg)

---

## Slide 14 · The residuals on the graph

- For illustration, use $\hat{y} = 1 + 1.2x$
- At $x = 2$: $r = 4 - 3.4 = +0.6$ mV
- At $x = 3$: $r = 4 - 4.6 = -0.6$ mV

![Signal y (mV) versus load x (kN), with the line y-hat = 1 + 1.2x and red vertical residual segments](assets/c07r2/figures/fig-p014-01.png)

*Signal $y$ (mV) vs. Load $x$ (kN): the line $\hat{y} = 1 + 1.2x$ with the residuals at $x = 2$ and $x = 3$ shown as red vertical segments.*

> The red vertical segments show the residual sizes. We will derive this line shortly.

[原页截图](assets/c07r2/slides/slide-014.jpg)

---

## Slide 15 · Why adding signed residuals is misleading

- Three readings are 2, 3 and 4. Try the constant prediction $\hat{y} = 3$.
- Residuals are −1, 0 and +1. Their sum is *zero*.
- The prediction misses two readings even though the signed total is *zero*.

$$(-1) + 0 + 1 = 0, \qquad \text{but} \qquad (-1)^2 + 0^2 + 1^2 = 2$$

> Positive and negative mismatches can cancel in a signed sum. Thus, we use the squared to judge its fit.

[原页截图](assets/c07r2/slides/slide-015.jpg)

---

## Slide 16 · Squaring gives a usable fitting objective

- Square each residual so every contribution is nonnegative.
- Add the squared residuals across all $n$ measurements.
- $SSE$ means *sum of squared errors*, using residuals here.

$$SSE = r_1^2 + r_2^2 + \cdots + r_n^2 = \sum r_i^2$$

> $\Sigma$ means “add over all observations,” with $I$ running from $1$ to $n$.

[原页截图](assets/c07r2/slides/slide-016.jpg)

---

## Slide 17 · A tiny worked example: choosing a constant

| Readings: 2, 3, 4 | Predictions | Residuals | SSE |
|---|---|---|---|
| Candidate A: $\hat{y} = 2$ | 2, 2, 2 | 0, 1, 2 | $0 + 1 + 4 = 5$ |
| Candidate B: $\hat{y} = 3$ | 3, 3, 3 | −1, 0, 1 | $1 + 0 + 1 = 2$ |

> Candidate $B$ has the smaller $SSE$. Least squares searches for the smallest possible $SSE$.

[原页截图](assets/c07r2/slides/slide-017.jpg)

---

## Slide 18 · Quick exercise: comparing two predictions

- Measurements are 1, 2 and 3.
- Candidate $A$ predicts 2, 2 and 2. Candidate $B$ predicts 1, 1 and 1.
- Calculate the residuals and $SSE$ for each candidate. Which has the smaller $SSE$?

> Work for 1 minute. Use measured minus predicted before squaring.

[原页截图](assets/c07r2/slides/slide-018.jpg)

---

## Slide 19 · Quick exercise: solution

| Candidate | Residuals | Squared residuals | SSE |
|---:|---:|---:|---:|
| A | −1, 0, 1 | 1, 0, 1 | 2 |
| B | 0, 1, 2 | 0, 1, 4 | 5 |

> A is better by this criterion. Next, we find the best $a$ and $b$ without guessing.

[原页截图](assets/c07r2/slides/slide-019.jpg)

---

## Slide 20 · The least-squares line minimizes one function

- For fixed measurements, $SSE$ depends only on the unknown $a$ and $b$.
- Moving the line changes $a$. Tilting it changes $b$.
- We seek the pair that makes the total squared mismatch smallest.

$$S(a, b) = \sum [y_i - a - bx_i]^2$$

> “Best” means minimum $SSE$ within the chosen family of straight lines.

[原页截图](assets/c07r2/slides/slide-020.jpg)

---

## Slide 21 · What ordinary least squares assumes

- Treat the $x$-values as sufficiently accurate for this fit.
- Give every observation equal weight in the objective.
- For a statistical interpretation, zero-mean errors with similar variance are a common model.

> If input errors or measurement uncertainties differ greatly, this simple model needs review.

[原页截图](assets/c07r2/slides/slide-021.jpg)

---

## Slide 22 · Calculus finds the stationary point

- We already use derivatives to find how a quantity changes.
- Here $\partial S/\partial a$ means differentiate with respect to $a$ while holding $b$ fixed.
- Similarly, $\partial S/\partial b$ changes $b$ while holding $a$ fixed.

$$\text{Set}\quad \frac{\partial S}{\partial a} = 0 \quad\text{and}\quad \frac{\partial S}{\partial b} = 0$$

> These are partial derivatives because $S$ depends on two unknown coefficients.

[原页截图](assets/c07r2/slides/slide-022.jpg)

---

## Slide 23 · The derivative with respect to the intercept

- For one term: $\frac{\partial [y_i - a - bx_i]^2}{\partial a} = -2[y_i - a - bx_i]$.
- Add over all rows and set the result to zero.
- Rearrange: $\sum y_i - na - b\sum x_i = 0$.

$$na + b\sum x_i = \sum y_i$$

> The constant $a$ appears $n$ times, so its sum is $na$.

[原页截图](assets/c07r2/slides/slide-023.jpg)

---

## Slide 24 · The derivative with respect to the slope

- For one term: $\frac{\partial [y_i - a - bx_i]^2}{\partial b} = -2x_i[y_i - a - bx_i]$.
- Add over all rows and set the result to zero.
- Rearrange: $\sum x_iy_i - a\sum x_i - b\sum x_i^2 = 0$.

$$a\sum x_i + b\sum x_i^2 = \sum x_i y_i$$

> The extra factor $x_i$ comes from differentiating $bx_i$ with respect to $b$.

[原页截图](assets/c07r2/slides/slide-024.jpg)

---

## Slide 25 · Two normal equations determine the line

- These two equations are called the *normal equations*.
- All sums come from the measured data. Only $a$ and $b$ are unknown.
- Solve them by substitution or elimination, as with ordinary simultaneous equations.

$$na + b\sum x_i = \sum y_i$$

$$a\sum x_i + b\sum x_i^2 = \sum x_i y_i$$

> The equations describe the least-squares fit, even when no line matches every point.

[原页截图](assets/c07r2/slides/slide-025.jpg)

---

## Slide 26 · A direct formula for the coefficients

- Define $\bar{x} = \sum x_i/n$ and $\bar{y} = \sum y_i/n$, the sample means.
- Eliminating $a$ from the two equations gives $b$.
- Then substitute $b$ into the first equation to calculate $a$.

$$b = \frac{n\sum x_i y_i - (\sum x_i)(\sum y_i)}{n\sum x_i^2 - (\sum x_i)^2}$$

$$a = \bar{y} - b\bar{x}$$

> Use either the two equations or these formulas. They give the same line.

[原页截图](assets/c07r2/slides/slide-026.jpg)

---

## Slide 27 · When the line is uniquely determined

- The denominator equals $n\sum (x_i - \bar{x})^2$.
- It is positive if at least two input values differ.
- Then the squared-error objective has one global minimum in $a$ and $b$.

**If every $x_i$ is identical, the slope cannot be determined uniquely.**

> An experiment needs a range of inputs to estimate a slope.

[原页截图](assets/c07r2/slides/slide-027.jpg)

---

## Slide 28 · Worked example: the calibration task

- Fit the five sensor measurements with $\hat{y} = a + bx$.
- Estimate the signal at a load of 2.5 kN.
- Calculate the residuals and the total squared mismatch.

| $x$ (kN) | 0 | 1 | 2 | 3 | 4 |
|---:|---:|---:|---:|---:|---:|
| $y$ (mV) | 1 | 2 | 4 | 4 | 6 |

> We now apply the formulas to the dataset introduced at the start.

[原页截图](assets/c07r2/slides/slide-028.jpg)

---

## Slide 29 · Step 1: build the calculation table

| $x_i$ | $y_i$ | $x_i^2$ | $x_i y_i$ |
|---:|---:|---:|---:|
| 0 | 1 | 0 | 0 |
| 1 | 2 | 1 | 2 |
| 2 | 4 | 4 | 8 |
| 3 | 4 | 9 | 12 |
| 4 | 6 | 16 | 24 |
| Sum | 17 | 30 | 46 |

> $\sum x_i = 10$ and $n = 5$. Each product uses values from the same row.

[原页截图](assets/c07r2/slides/slide-029.jpg)

---

## Slide 30 · Step 2: substitute into the equations

- From the table: $n = 5$, $\sum x = 10$, $\sum y = 17$, $\sum x^2 = 30$, $\sum xy = 46$.
- First equation: $5a + 10b = 17$.
- Second equation: $10a + 30b = 46$.

$$5a + 10b = 17$$

$$10a + 30b = 46$$

> Five observations have produced two equations for two unknown coefficients.

[原页截图](assets/c07r2/slides/slide-030.jpg)

---

## Slide 31 · Step 3: solve for the slope

- Double the first equation: $10a + 20b = 34$.
- Subtract it from $10a + 30b = 46$.
- The intercept terms cancel, leaving $10b = 12$.

$$b = 1.2\ \text{mV/kN}$$

> For each additional **kN**, the fitted signal increases by **1.2 mV**.

[原页截图](assets/c07r2/slides/slide-031.jpg)

---

## Slide 32 · Step 4: solve for the intercept

- Substitute $b = 1.2$ into $5a + 10b = 17$.
- $5a + 12 = 17$, so $5a = 5$ and $a = 1$.
- The fitted intercept represents a 1 mV zero-load offset in this model.

$$\hat{y} = 1 + 1.2x$$

> Keeping an intercept allows the sensor’s baseline signal to be nonzero.

[原页截图](assets/c07r2/slides/slide-032.jpg)

---

## Slide 33 · Step 5: the fitted line on the data

- The line follows the increasing trend.
- Some readings lie above it and some below it.
- The fitted line uses all five observations.

![Signal y (mV) versus load x (kN): five measurements and the fitted line y-hat = 1 + 1.2x](assets/c07r2/figures/fig-p033-01.png)

*Signal $y$ (mV) vs. Load $x$ (kN); legend: Measurements, Fitted line.*

> Least squares does not require the line to pass through the first and last readings.

[原页截图](assets/c07r2/slides/slide-033.jpg)

---

## Slide 34 · Step 6: predict a signal and interpret it

- At $x = 2.5$ kN, substitute into the fitted equation.
- $\hat{y}(2.5) = 1 + 1.2(2.5) = 4.0$ mV.
- This is an estimate from the fitted model, not a new measurement.

**At 2.5 kN, the predicted signal is 4.0 mV.**

> **2.5** lies within the measured range **0–4 kN**.

[原页截图](assets/c07r2/slides/slide-034.jpg)

---

## Slide 35 · Step 7: calculate every residual

| $x$ | Measured $y$ | Predicted $\hat{y}$ | $r = y - \hat{y}$ | $r^2$ |
|---:|---:|---:|---:|---:|
| 0 | 1 | 1.0 | 0.0 | 0.00 |
| 1 | 2 | 2.2 | −0.2 | 0.04 |
| 2 | 4 | 3.4 | +0.6 | 0.36 |
| 3 | 4 | 4.6 | −0.6 | 0.36 |
| 4 | 6 | 5.8 | +0.2 | 0.04 |

> $SSE = 0 + 0.04 + 0.36 + 0.36 + 0.04 = 0.80$ mV².

[原页截图](assets/c07r2/slides/slide-035.jpg)

---

## Slide 36 · Two useful arithmetic checks

- The residuals sum to 0: $0 - 0.2 + 0.6 - 0.6 + 0.2 = 0$.
- The fitted line passes through the means: $\bar{x} = 2$ and $\bar{y} = 3.4$.
- Indeed, $\hat{y}(2) = 1 + 1.2(2) = 3.4$.

> These checks apply to an ordinary least-squares line with a freely fitted intercept.

[原页截图](assets/c07r2/slides/slide-036.jpg)

---

## Slide 37 · Does joining the endpoints give the same fit?

- The endpoint line is $\hat{y} = 1 + 1.25x$.
- Its residuals are 0, −0.25, +0.50, −0.75 and 0.
- Its SSE is $0.0625 + 0.25 + 0.5625 = 0.875$ mV².

**Least-squares $SSE$ = 0.800 < endpoint-line $SSE$ = 0.875**

> A fit based on all readings can outperform a line fixed by only two readings.

[原页截图](assets/c07r2/slides/slide-037.jpg)

---

## Slide 38 · In-class exercise: a second calibration

Fit $\hat{y} = a + bx$ to the data below.

1. Build the sum table and calculate $a$ and $b$.
2. Predict $y$ at $x = 2.5$. Calculate all residuals and $SSE$.

| $x$ | 0 | 1 | 2 | 3 |
|---:|---:|---:|---:|---:|
| $y$ | 2 | 4 | 5 | 7 |

> Work for 5 minutes. Keep full precision until the final results.

[原页截图](assets/c07r2/slides/slide-038.jpg)

---

## Slide 39 · Exercise solution: the sum table

| $x$ | $y$ | $x^2$ | $xy$ |
|---:|---:|---:|---:|
| 0 | 2 | 0 | 0 |
| 1 | 4 | 1 | 4 |
| 2 | 5 | 4 | 10 |
| 3 | 7 | 9 | 21 |
| Sum | 18 | 14 | 35 |

> $n = 4$ and $\sum x = 6$. The remaining sums are 18, 14 and 35.

[原页截图](assets/c07r2/slides/slide-039.jpg)

---

## Slide 40 · Exercise solution: the two coefficients

- $4a + 6b = 18$ and $6a + 14b = 35$.
- Multiply the first equation by 1.5: $6a + 9b = 27$.
- Subtract: $5b = 8$, so $b = 1.6$. Then $a = (18 - 9.6)/4 = 2.1$.

$$\hat{y} = 2.1 + 1.6x$$

> The fitted intercept need not equal the measured y-value at $x = 0$.

[原页截图](assets/c07r2/slides/slide-040.jpg)

---

## Slide 41 · Exercise solution: prediction and residuals

| $x$ | $y$ | $\hat{y}$ | $r$ | $r^2$ |
|---:|---:|---:|---:|---:|
| 0 | 2 | 2.1 | −0.1 | 0.01 |
| 1 | 4 | 3.7 | +0.3 | 0.09 |
| 2 | 5 | 5.3 | −0.3 | 0.09 |
| 3 | 7 | 6.9 | +0.1 | 0.01 |

> At $x = 2.5$, $\hat{y} = 2.1 + 1.6(2.5) = 6.1$. Then $SSE = 0.20$.

[原页截图](assets/c07r2/slides/slide-041.jpg)

---

## Slide 42 · Exercise solution: check the result

- Residual sum: $-0.1 + 0.3 - 0.3 + 0.1 = 0$.
- The means are $\bar{x} = 1.5$ and $\bar{y} = 4.5$.
- The fitted line gives: $\hat{y}(1.5) = 2.1 + 1.6(1.5) = 4.5$.

![Output y versus input x: the four data points and the fitted line](assets/c07r2/figures/fig-p042-01.png)

*Output $y$ vs. Input $x$; legend: Data, Fit.*

> A quick check can catch a sign error or an incorrect column sum.

[原页截图](assets/c07r2/slides/slide-042.jpg)

---

## Slide 43 · From finding coefficients to judging the fit

- We can now calculate a least-squares line.
- But a small-looking $SSE$ is hard to interpret without its units and the dataset size.
- Next, we measure the residual size and inspect its pattern.

> The next question is whether the model is useful for the experimental purpose.

[原页截图](assets/c07r2/slides/slide-043.jpg)

---

## Slide 44 · RMSE reports mismatch in the output units

- $SSE$ has squared output units.
- Divide $SSE$ by $n$ to obtain the mean squared residual.
- Take the square root: *root mean squared error*, abbreviated $RMSE$.

$$RMSE = \sqrt{SSE/n}$$

> $RMSE$ uses the same units as $y$. It is not a guaranteed maximum error.

[原页截图](assets/c07r2/slides/slide-044.jpg)

---

## Slide 45 · Worked RMSE calculation for the load sensor

- We found $SSE = 0.80$ mV² using $n = 5$ observations.
- $RMSE = \sqrt{0.80/5} = \sqrt{0.16} = 0.40$ mV.
- The largest absolute residual is 0.60 mV.

$$RMSE = 0.40\ \text{mV}, \qquad \max |r_i| = 0.60\ \text{mV}$$

> Typical residual size and the worst observed mismatch answer different questions.

[原页截图](assets/c07r2/slides/slide-045.jpg)

---

## Slide 46 · In-class check: calculate RMSE

- For the second calibration, $n = 4$ and $SSE = 0.20$.
- Calculate the $RMSE$. Then compare it with the largest residual magnitude 0.30.
- Does every residual have to be smaller than $RMSE$?

> Work for 1 minute. Square root comes after dividing by $n$.

[原页截图](assets/c07r2/slides/slide-046.jpg)

---

## Slide 47 · RMSE check: solution

$$RMSE = \sqrt{0.20/4} = \sqrt{0.05} \approx 0.223607.$$

- The largest residual magnitude is 0.30, which is larger than $RMSE$.
- No. $RMSE$ summarizes all squared residuals and does not bound each one.

> Report the units of the measured output whenever they are given.

[原页截图](assets/c07r2/slides/slide-047.jpg)

---

## Slide 48 · A baseline for comparison: predict the mean

- For the main sensor dataset, $\bar{y} = 17/5 = 3.4$ mV.
- If we ignored load, we could predict 3.4 mV for every observation.
- $SST$ is the *total sum of squared* deviations from this mean prediction.

$$SST = \sum (y_i - \bar{y})^2 = 15.20\ \text{mV}^2$$

> $SST$ supplies a baseline against which to compare the fitted model.

[原页截图](assets/c07r2/slides/slide-048.jpg)

---

## Slide 49 · R² measures improvement over the mean

- $R^2$ is read “$R$ squared,” the coefficient of determination.
- For our fitted line: $R^2 = 1 - 0.80/15.20 \approx 0.94737$.
- The line removes about 94.7% of the squared deviation left by the mean-only prediction.

$$R^2 = 1 - SSE/SST \qquad (\text{when } SST > 0)$$

> $R^2 = 0.947$ does not mean that every prediction is 94.7% accurate.

[原页截图](assets/c07r2/slides/slide-049.jpg)

---

## Slide 50 · One unusual reading can move the fitted line

- Change only the last signal from 6 to 10 mV.
- Original fit: $\hat{y} = 1 + 1.2x$. New fit: $\hat{y} = 0.2 + 2x$.
- The slope changes substantially because a large residual is squared.

![Signal y (mV) versus load x (kN): original readings, changed reading, original fit, and changed fit](assets/c07r2/figures/fig-p050-01.png)

*Signal $y$ (mV) vs. Load $x$ (kN); legend: Original readings, Changed reading, Original fit, Changed fit.*

> Investigate an unusual reading. Do not remove it just because it worsens the fit.

[原页截图](assets/c07r2/slides/slide-050.jpg)

---

## Slide 51 · What to check before accepting a calibration

- Check units, transcription and instrument settings. Repeat a suspicious measurement if possible.
- A zero-load offset can be real: do not force the line through the origin without a reason.
- Use predictions mainly within the calibrated range. Outside it, the model has not been checked.

> A numerical best fit still needs experimental judgment.

[原页截图](assets/c07r2/slides/slide-051.jpg)

---

## Slide 52 · Residual plots reveal what one number hides

- Plot $r_i$ against $x_i$, with a horizontal reference at *zero*.
- A curve-shaped pattern suggests that a line misses systematic curvature.
- Even a high $R^2$ should be checked against residual patterns and the application.

![Residual (mV) versus displacement x (mm), showing a curved pattern around the horizontal zero line](assets/c07r2/figures/fig-p052-01.png)

*Residual (mV) vs. Displacement $x$ (mm), with a horizontal reference at zero.*

> For a suitable model, we generally hope to see residuals scattered above and below zero without a clear pattern → check out the example we are doing in the class.

[原页截图](assets/c07r2/slides/slide-052.jpg)

---

## Slide 53 · When a straight-line misses curvature

- Consider a displacement sensor tested on both sides of its center.
- $x$ is signed displacement in mm. $y$ is measured signal in mV.
- The signal is lowest near the center and rises toward both ends.

| $x$ (mm) | −2 | −1 | 0 | 1 | 2 |
|---:|---:|---:|---:|---:|---:|
| $y$ (mV) | 6.05 | 2.80 | 2.30 | 2.80 | 6.05 |

> Illustrative laboratory data. We keep the same least-squares objective and change the model.

[原页截图](assets/c07r2/slides/slide-053.jpg)

---

## Slide 54 · The quadratic model adds one coefficient

- Use $\hat{y} = a + bx + cx^2$. The coefficient $c$ controls the quadratic term.
- $a$, $b$ and $c$ are unknown constants. $x$, $x^2$ and the measurements are known.
- Three coefficients allow curvature while keeping the model simple.

$$S(a, b, c) = \sum [y_i - a - bx_i - cx_i^2]^2$$

> This is still linear least squares: the unknown coefficients enter without products or powers.

[原页截图](assets/c07r2/slides/slide-054.jpg)

---

## Slide 55 · The same derivative idea gives three equations

- Set the derivatives with respect to $a$, $b$ and $c$ to zero.
- The three conditions are $\sum r_i = 0$, $\sum x_i r_i = 0$ and $\sum x_i^2 r_i = 0$.
- Substitute $r_i = y_i - a - bx_i - cx_i^2$ and collect terms.

$$na + b\sum x + c\sum x^2 = \sum y$$

$$a\sum x + b\sum x^2 + c\sum x^3 = \sum xy$$

$$a\sum x^2 + b\sum x^3 + c\sum x^4 = \sum x^2y$$

> These are the line’s two equations extended by one additional condition.

[原页截图](assets/c07r2/slides/slide-055.jpg)

---

## Slide 56 · Worked quadratic: prepare the sums

| $x$ | $y$ | $x^2$ | $x^3$ | $x^4$ | $xy$ | $x^2y$ |
|---:|---:|---:|---:|---:|---:|---:|
| −2 | 6.05 | 4 | −8 | 16 | −12.10 | 24.20 |
| −1 | 2.80 | 1 | −1 | 1 | −2.80 | 2.80 |
| 0 | 2.30 | 0 | 0 | 0 | 0 | 0 |
| 1 | 2.80 | 1 | 1 | 1 | 2.80 | 2.80 |
| 2 | 6.05 | 4 | 8 | 16 | 12.10 | 24.20 |
| Sum | 20 | 10 | 0 | 34 | 0 | 54 |

> $n = 5$ and $\sum x = 0$. Positive and negative $x$-values simplify this example.

[原页截图](assets/c07r2/slides/slide-056.jpg)

---

## Slide 57 · Worked quadratic: substitute the sums

- The first normal equation becomes $5a + 10c = 20$.
- The second becomes $10b = 0$, hence $b = 0$.
- The third becomes $10a + 34c = 54$.

$$5a + 10c = 20$$

$$10a + 34c = 54$$

> The data are symmetric. The fitted model has no linear term in this example.

[原页截图](assets/c07r2/slides/slide-057.jpg)

---

## Slide 58 · Worked quadratic: solve and predict

- Double the first equation: $10a + 20c = 40$.
- Subtract from $10a + 34c = 54$: $14c = 14$, so $c = 1$.
- Then $5a + 10 = 20$ gives $a = 2$. At $x = 0.5$, $\hat{y} = 2.25$ mV.

$$\hat{y} = 2 + x^2$$

> We used ordinary elimination, the same algebra used for the fitted line.

[原页截图](assets/c07r2/slides/slide-058.jpg)

---

## Slide 59 · Worked quadratic: residuals and RMSE

| $x$ | Measured $y$ | Predicted $\hat{y}$ | Residual $r$ | $r^2$ |
|---:|---:|---:|---:|---:|
| −2 | 6.05 | 6 | +0.05 | 0.0025 |
| −1 | 2.80 | 3 | −0.20 | 0.0400 |
| 0 | 2.30 | 2 | +0.30 | 0.0900 |
| 1 | 2.80 | 3 | −0.20 | 0.0400 |
| 2 | 6.05 | 6 | +0.05 | 0.0025 |

> $SSE = 0.175$ mV². $RMSE = \sqrt{0.175/5} \approx 0.187083$ mV.

[原页截图](assets/c07r2/slides/slide-059.jpg)

---

## Slide 60 · The quadratic captures the curved trend

- For these symmetric data, the best line is $\hat{y} = 4$.
- Line $SSE = 14.175$ mV². Quadratic $SSE = 0.175$ mV².
- The quadratic captures the visible curvature. We still need to check new data.

![Signal y (mV) versus displacement x (mm): data, quadratic, and best line](assets/c07r2/figures/fig-p060-01.png)

*Signal $y$ (mV) vs. Displacement $x$ (mm); legend: Data, Quadratic, Best line.*

> Compare models on the same observations and in the same output units.

[原页截图](assets/c07r2/slides/slide-060.jpg)

---

## Slide 61 · In-class exercise: a quadratic fit

- Fit $\hat{y} = a + bx + cx^2$ to the data below.
- Use $n = 5$, $\sum x = \sum x^3 = \sum xy = 0$, $\sum x^2 = 10$ and $\sum x^4 = 34$.
- Calculate $\sum y$ and $\sum x^2y$, solve for $a$, $b$ and $c$, then predict at $x = 0.5$ and find $SSE$.

| $x$ | −2 | −1 | 0 | 1 | 2 |
|---:|---:|---:|---:|---:|---:|
| $y$ | 9.1 | 2.6 | 1.6 | 2.6 | 9.1 |

> Work for 5 minutes. Use the same three equations and elimination steps.

[原页截图](assets/c07r2/slides/slide-061.jpg)

---

## Slide 62 · Quadratic exercise: solve the coefficients

- $\sum y = 9.1 + 2.6 + 1.6 + 2.6 + 9.1 = 25$.
- $\sum x^2y = 4(9.1) + 2.6 + 0 + 2.6 + 4(9.1) = 78$.
- $5a + 10c = 25$, $10b = 0$, $10a + 34c = 78$.
- Subtract twice the first equation from the third: $14c = 28$.

$$c = 2, \qquad b = 0, \qquad a = 1; \qquad \hat{y} = 1 + 2x^2$$

> At $x = 0.5$, $\hat{y} = 1 + 2(0.25) = 1.5$.

[原页截图](assets/c07r2/slides/slide-062.jpg)

---

## Slide 63 · Quadratic exercise: residual check

| $x$ | $y$ | $\hat{y}$ | $r$ | $r^2$ |
|---:|---:|---:|---:|---:|
| −2 | 9.1 | 9 | +0.1 | 0.01 |
| −1 | 2.6 | 3 | −0.4 | 0.16 |
| 0 | 1.6 | 1 | +0.6 | 0.36 |
| 1 | 2.6 | 3 | −0.4 | 0.16 |
| 2 | 9.1 | 9 | +0.1 | 0.01 |

> $SSE = 0.70$. As an extra check, $RMSE = \sqrt{0.70/5} \approx 0.374166$.

[原页截图](assets/c07r2/slides/slide-063.jpg)

---

## Slide 64 · Exact fitting can predict poorly between readings

- Return to the five load-sensor measurements.
- A degree-4 interpolating polynomial matches every reading: training $SSE = 0$.
- Overfitting means following the training data so closely that predictions on new data can even worsen.

![Signal y (mV) versus load x (kN): measurements, fitted line, and degree-4 interpolant](assets/c07r2/figures/fig-p064-01.png)

*Signal $y$ (mV) vs. Load $x$ (kN); legend: Measurements, Fitted line, Degree-4 interpolant.*

> A smaller training $SSE$ alone is NOT enough to select the model.

[原页截图](assets/c07r2/slides/slide-064.jpg)

---

## Slide 65 · In-class check: predictions on new measurements

- These three readings were not used to fit either model.
- Calculate each residual and its square for the two supplied predictions.
- Which model has the smaller $RMSE$ on these new observations?

| Load $x$ | New measured $y$ | Line prediction | Degree-4 prediction |
|---:|---:|---:|---:|
| 0.5 | 1.7 | 1.6 | 0.9140625 |
| 2.5 | 3.9 | 4.0 | 4.1640625 |
| 3.5 | 5.3 | 5.2 | 4.2265625 |

> Work for 2 minutes. Here $n = 3$. Do not refit either model using these readings.

[原页截图](assets/c07r2/slides/slide-065.jpg)

---

## Slide 66 · New-data check: solution

| Model | Residuals | $SSE$ | $RMSE$ |
|---|---|---:|---:|
| Line | 0.1, −0.1, 0.1 | 0.030000 | 0.100000 |
| Degree 4 | 0.7859375, −0.2640625, 1.0734375 | 1.839695 | 0.783091 |

> The line predicts these new measurements better, despite its larger training $SSE$.

[原页截图](assets/c07r2/slides/slide-066.jpg)

---

## Slide 67 · A practical fitting workflow

- Plot the measurements and choose a physically plausible line or quadratic.
- Calculate coefficients, residuals and $RMSE$. Inspect the residual pattern.
- Check separate measurements and report the model’s valid input range.
- Software can perform the arithmetic, but the model choice and interpretation remain yours.

> Keep units and enough working digits. Avoid high-degree fits merely to reduce training error.

[原页截图](assets/c07r2/slides/slide-067.jpg)

---

## Slide 68 · The main ideas to keep

- Least squares chooses coefficients that minimize the sum of squared residuals.
- A line uses two coefficients. A quadratic uses three.
- $RMSE$ describes mismatch in output units. $R^2$ compares with a mean-only prediction.
- Residual patterns and new measurements help decide whether a fit is useful.

> A useful fitted model combines a numerical calculation with experimental judgment.

[原页截图](assets/c07r2/slides/slide-068.jpg)

---

## Slide 69 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. *Numerical Analysis*. 9th or 10th Ed. Cengage Learning.
- Sauer, T. *Numerical Analysis*. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. *Applied Numerical Methods with MATLAB for Engineers and Scientists*. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. *Numerical Methods for Engineers*. McGraw-Hill.
- Atkinson, K. E. *An Introduction to Numerical Analysis*. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. *Numerical Mathematics*. Springer.
- Trefethen, L. N., and Bau, D. *Numerical Linear Algebra*. SIAM.

[原页截图](assets/c07r2/slides/slide-069.jpg)

---

## Slide 70 · Thanks for listening!

**Thanks for listening!**

**Q&A**

The class is over… but the numerical work continues — in your homework!

[原页截图](assets/c07r2/slides/slide-070.jpg)

---

## Slide 71 · Today’s homework

**① Homework 1: Fit, calculate and check**

1. Fit a line to (0,1), (1,3), (2,4), (3,6). Predict $y$ at $x = 1.5$.
2. Calculate the residuals, $SSE$ and $RMSE$. Then calculate $R^2$ using $SST = 13$.
3. A new measurement is (2.5, 5.2). Calculate the prediction and residual.
4. For the quadratic exercise, evaluate $\hat{y} = 1 + 2x^2$ at $x = 1.5$. A new reading is 5.7. Find its residual.

> Show the sum table and substitutions. State which measurements are used for fitting.

[原页截图](assets/c07r2/slides/slide-071.jpg)

---

## Slide 72 · Today’s homework

**② Homework 2: Quadratic fitting of sensor data**

| $X$ (mm) | −2 | −1 | 0 | 1 | 2 |
|---:|---:|---:|---:|---:|---:|
| $y$ | 3.1 | 1.6 | 3.6 | 5.6 | 11.1 |

1. Fit a fit curve, then, predict $y$ at $x = 0.5$ mm.
2. Calculate the residuals, $SSE$ and $RMSE$.

> Show the sum table and substitutions. State which measurements are used for fitting.

[原页截图](assets/c07r2/slides/slide-072.jpg)
