---
title: "Class 2 — Numerical Foundations (continued)"
source_pdf: "Numercial Analysis 1 - Class 2 - R1 - by Mansour.pdf"
slide_count: 64
unit: "(1/8) Numerical Foundations"
---

# Numerical Analysis I · Class 2 — Numerical Foundations (continued)

> **来源**：`Numercial Analysis 1 - Class 2 - R1 - by Mansour.pdf` · 64 张幻灯片
> **单元**：(1/8) Numerical Foundations
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes |
| 4 | Two equal formulas — try it now … will a computer agree? |
| 5 | Algebra proves equality; arithmetic decides reliability |
| 6 | What does that require? |
| 7 | Remember that errors enter at different stages and behave differently |
| 8 | Small errors in opposite directions |
| 9 | Mathematically, the displacement error is the second measurement error minus the first measurement error |
| 10 | What is being lost? |
| 11 | The maximum allowed error in each measurement |
| 12 | Tiny input errors become a 20% error in the movement |
| 13 | What we learn here? |
| 14 | What is the conjugate? |
| 15 | Why can it improve accuracy? |
| 16 | Worked example: a tiny difference between large numbers |
| 17 | The direct calculation returns zero |
| 18 | A conjugate avoids subtracting nearly equal values |
| 19 | Remember: When subtracting two nearly equal numbers, important digits may be lost |
| 20 | which formula survives near zero? |
| 21 | Cancel symbolically — before evaluating |
| 22 | E₁ and E₂ near zero |
| 23 | The lesson is: |
| 24 | Why does E₁ lose accuracy? |
| 25 | Solving a Quadratic Equation Numerically (correct vs. safe) |
| 26 | A More Reliable Way to Compute Both Roots |
| 27 | Let’s look at this example |
| 28 | Rounding controls the tiny difference that remains |
| 29 | Relative error of the directly computed small root |
| 30 | A correct formula is not always a safe calculation |
| 31 | First calculate the root that the computer can determine accurately |
| 32 | Step 1: Calculate the accurate root — Step 2: Recover the other root |
| 33 | Conditioning vs stability |
| 34 | Conditioning measures input-to-output sensitivity |
| 35 | Conditioning vs Stability—Two Different Questions |
| 36 | Conditioning vs Stability—Two Different Questions |
| 37 | Conditioning — What If the Input Is Slightly Wrong? |
| 38 | Relative condition number |
| 39 | A derivative predicts local relative sensitivity |
| 40 | Example: How does an error in a square’s side length affect its area? |
| 41 | Check the prediction |
| 42 | Square root reduces relative input error by ~ half |
| 43 | Worked square-root example |
| 44 | Why half? The derivative predicts it. |
| 45 | In-class problem: how sensitive is a power law? |
| 46 | Step 1: Differentiate |
| 47 | What does this mean? |
| 48 | Forward and backward error inspect opposite sides |
| 49 | Elaboration |
| 50 | Worked example (forward): A tiny residual |
| 51 | Step 1: Calculate the root error |
| 52 | Step 2: Calculate the residual |
| 53 | Step 3: Compare the results |
| 54 | A tiny residual does not guarantee an accurate root |
| 55 | Trust requires a good problem and a good algorithm |
| 56 | Does a tiny error shrink, remain small, or grow? |
| 57 | If we slightly change a starting value, will repeated calculations keep the error small — or make it grow? |
| 58 | Step 1: Calculate the next value |
| 59 | Step 2: Continue the recurrence |
| 60 | Why Does This Happen? |
| 61 | Four questions should guide every numerical result |
| 62 | Key references |
| 63 | Thanks for listening! |
| 64 | Today’s homework |

---

## Slide 1 · Numerical Analysis I

**From Mathematical Theory to Engineering Computation**

**Dr. Ahmed Al-Mansour**  
mansour@buaa.edu.cn | Office: R1(3116)

Hangzhou International Innovation Institute  
Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree  
Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c02/slides/slide-001.jpg)

---

## Slide 2 · Table of contents

- **(1/8) Numerical Foundations**: numerical errors, conditioning, convergence and stability
- **(2/8)** Nonlinear Equations: bisection, fixed-point iteration, Newton’s method, secant method
- **(3/8)** Numerical Interpolation: polynomial, Hermite, spline interpolations, and interpolation error
- **(4/8)** Least-Squares Approximation: with experimental-data fitting
- **(5/8)** Computational Data Fitting: computer-assisted experimental-data fitting and result evaluation
- **(6/8)** Differentiation and Integration: including composite quadrature and Gaussian quadrature
- **(7/8)** Linear Systems: including Gaussian elimination, LU factorization, Jacobi, and Gauss-Seidel
- **(8/8)** Numerical ODEs: including Euler and Runge-Kutta methods

[原页截图](assets/c02/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes

- Diagnose loss of significance and reformulate a fragile calculation.
- Distinguish problem conditioning from algorithm stability.
- Interpret forward error, backward error, and residuals.
- Estimate error growth and identify unstable computations.

[原页截图](assets/c02/slides/slide-003.jpg)

---

## Slide 4 · Two equal formulas — try it now … will a computer agree?

For $x = 10^{-8}$, compare

$$E_1 = \frac{1 - \cos x}{\sin^2 x} \qquad E_2 = \frac{1}{1 + \cos x}$$

> **Predict:** equal, slightly different, or completely different?

[原页截图](assets/c02/slides/slide-004.jpg)

---

## Slide 5 · Algebra proves equality; arithmetic decides reliability

$$\sin^2 x = (1 - \cos x)(1 + \cos x)$$

Therefore,

$$\frac{1 - \cos x}{\sin^2 x} = \frac{1}{1 + \cos x}$$

> **Mathematical equivalence does not guarantee numerical equivalence.**

[原页截图](assets/c02/slides/slide-005.jpg)

---

## Slide 6 · What does that require?

For any kind of automated process, there is:

| 1 REPRESENT | 2 OPERATE | 3 MAGNIFY | 4 JUDGE |
|---|---|---|---|
| A real number becomes $\operatorname{fl}(x)$ | Rounding enters each step | Problem and algorithm reshape error | Accuracy must be interpreted |

> **Reliability is a chain: one weak link can dominate the final answer.**

[原页截图](assets/c02/slides/slide-006.jpg)

---

## Slide 7 · Remember that errors enter at different stages and behave differently

- **INPUT** — Measured or rounded data — *Conditioning*
- **MODEL** — Simplified physical description — *Modeling error*
- **METHOD** — Approximation or discretization — *Truncation + convergence*
- **COMPUTER** — Finite arithmetic — *Round-off + stability*

[原页截图](assets/c02/slides/slide-007.jpg)

---

## Slide 8 · Small errors in opposite directions

A laser sensor records a robot stage at two moments

| Quantity | True value | Measurement value |
|---|---|---:|
| Starting position | 100.00 mm | 99.99 mm |
| Final position | 100.10 mm | 100.11 mm |

> **The motion is real—but much smaller than either absolute position.**

[原页截图](assets/c02/slides/slide-008.jpg)

---

## Slide 9 · Mathematically, the displacement error is the second measurement error minus the first measurement error

For any measured values $x_1$ and $x_2$:

$$\tilde d - d = \delta_2 - \delta_1$$

Here $\tilde d - d$ is the displacement error, $\delta_2$ is the second measurement error, and $\delta_1$ is the first measurement error.

![Diagram of the displacement error: d̃ − d = δ₂ − δ₁](assets/c02/figures/fig-p009-01.png)

[原页截图](assets/c02/slides/slide-009.jpg)

---

## Slide 10 · What is being lost?

**True displacement:**

$$d = 100.10 - 100.00 = 0.10\ \text{mm}$$

**Measured displacement:**

$$\tilde d = 100.11 - 99.99 = 0.12\ \text{mm}$$

**Absolute displacement error:**

$$|\tilde d - d| = |0.12 - 0.10| = 0.02\ \text{mm}$$

The starting position was measured too low, and the final position too high, so the measured distance became too large.

**Amplifying**

[原页截图](assets/c02/slides/slide-010.jpg)

---

## Slide 11 · The maximum allowed error in each measurement

The maximum allowed error in each measurement here is $\eta = 0.01\ \text{mm}$.

In other words: $|\delta_1| \le \eta$; $|\delta_2| \le \eta$.

In the worst case, the two errors act in opposite directions, as in our example.

Their magnitudes add: $|\tilde d - d| \le |\delta_1| + |\delta_2| \le 2\eta$.

So, maximum displacement error $\le 2(0.01) = 0.02$.

Although each position error is only 0.01 mm, the displacement error can reach:

$$\frac{0.02}{0.10} \times 100\% = 20\%$$

[原页截图](assets/c02/slides/slide-011.jpg)

---

## Slide 12 · Tiny input errors become a 20% error in the movement

**Both positions look accurate**

**True:** $d = 0.10$ mm  
**Measured:** $\tilde d = 0.12$

| Quantity | True value | Measured value | Absolute error |
|---|---:|---:|---:|
| $x_1$ | 100.00 | 99.99 | 0.01 mm |
| $x_2$ | 100.10 | 100.11 | 0.01 mm |
| $\Delta x$ | 0.10 | 0.12 | 0.02 mm |

[原页截图](assets/c02/slides/slide-012.jpg)

---

## Slide 13 · What we learn here?

1. Keep enough significant digits to preserve the difference between readings.
2. When possible, measure displacement directly with an incremental sensor.
3. Cancellation does not create the input error — it reveals and magnifies it.

www.wunc.org/

[原页截图](assets/c02/slides/slide-013.jpg)

---

## Slide 14 · What is the conjugate?

For a two-term expression involving a square root, change the sign between the terms:

$$\sqrt{x} - a \longleftrightarrow \sqrt{x} + a$$

**How does the method work?**

Multiply by the conjugate divided by itself. This equals 1, so the mathematical value remains unchanged:

$$\sqrt{x} - a = \frac{(\sqrt{x} - a)(\sqrt{x} + a)}{\sqrt{x} + a} = \frac{x - a^2}{\sqrt{x} + a}$$

This uses the identity $(A - B)(A + B) = A^2 - B^2$, with $\sqrt{x} + a \ne 0$.

[原页截图](assets/c02/slides/slide-014.jpg)

---

## Slide 15 · Why can it improve accuracy?

- When $\sqrt{x} \approx a$, direct subtraction produces a small result from two larger quantities.
- Rounding error already present in the computed square root can become large **relative to this small result**.
- For $x \ge 0$ and $a > 0$, the rewritten denominator adds positive quantities, avoiding cancellation.

**When should we use it?**

Consider this reformulation when subtracting nearly equal terms involving square roots. Its benefit depends on how accurately the numerator $(x - a^2)$ can be computed. Important distinction: Conjugate reformulation can reduce computational error; it cannot remove uncertainty already present in the input data.

[原页截图](assets/c02/slides/slide-015.jpg)

---

## Slide 16 · Worked example: a tiny difference between large numbers

Evaluate on **three-significant-digit** computer calculation steps

$$\sqrt{9.01} - 3$$

**Reference value** — 0.0016662…

**Expected machine accuracy** — ≈ 3 significant digits

Use: $\sqrt{9.01} = 3.001666203\ldots$

> **Can the obvious calculation retain those three digits?**

[原页截图](assets/c02/slides/slide-016.jpg)

---

## Slide 17 · The direct calculation returns zero

1. **Compute** $\sqrt{9.01}$ → 3.001666…
2. **Round to three digits** → 3.00
3. **Subtract 3.00** → 0.00

> **All significant digits are lost before the final subtraction.**

[原页截图](assets/c02/slides/slide-017.jpg)

---

## Slide 18 · A conjugate avoids subtracting nearly equal values

$$\sqrt{9.01} - 3 = \frac{9.01 - 9}{\sqrt{9.01} + 3}$$

**On a three-digit computer**

$$0.01/(3.00 + 3.00) = 0.01/6.00 = 0.00167$$

> **Same mathematics. Better sequence of operations. Three correct digits recovered.**

[原页截图](assets/c02/slides/slide-018.jpg)

---

## Slide 19 · Remember: When subtracting two nearly equal numbers, important digits may be lost

**Remember:** When subtracting two nearly equal numbers, important digits may be lost. An algebraically equivalent formula, often obtained using a conjugate, can produce a much more accurate result.

| Approach | Machine result | Absolute error | Useful digits |
|---|---:|---:|---:|
| Direct subtraction | 0.00 | $\approx 1.666 \times 10^{-3}$ | 0 |
| Conjugate form | 0.00167 | $\approx 3.8 \times 10^{-6}$ | 3 |

> **A stable formula protects information already present in the data.**

[原页截图](assets/c02/slides/slide-019.jpg)

---

## Slide 20 · which formula survives near zero?

For $x = 10^{-8}$, evaluate

$$E_1 = (1 - \cos x)/\sin^2 x \qquad \text{and} \qquad E_2 = 1/(1 + \cos x)$$

1. Show algebraically that $E_1 = E_2$.
2. Predict which expression is numerically safer.
3. Estimate the correct value as $x \to 0$.

*Work individually*

[原页截图](assets/c02/slides/slide-020.jpg)

---

## Slide 21 · Cancel symbolically — before evaluating

Start with

$$\sin^2 x = (1 - \cos x)(1 + \cos x)$$

**Cancel symbolically — before evaluating**

$$\frac{1 - \cos x}{\sin^2 x} = \frac{1}{1 + \cos x}$$

As $x \to 0$: $E_2 \to 1/(1 + 1) = 1/2$

[原页截图](assets/c02/slides/slide-021.jpg)

---

## Slide 22 · E₁ and E₂ near zero

| $x$ | $E_1 = (1 - \cos x)/\sin^2 x$ | $E_2 = 1/(1 + \cos x)$ |
|---:|---:|---:|
| $10^{-2}$ | 0.5000125002 | 0.5000125002 |
| $10^{-4}$ | 0.4999999986 | 0.5000000013 |
| $10^{-6}$ | 0.5000444503 | 0.5000000000 |
| $10^{-8}$ | 0.0000000000 | 0.5000000000 |

> When $\cos x$ rounds to 1, the numerator $1 - \cos x$ becomes exactly zero.

[原页截图](assets/c02/slides/slide-022.jpg)

---

## Slide 23 · The lesson is:

Mathematically equivalent formulas may have very different numerical accuracy. Choose the formula that avoids subtracting nearly equal numbers.

| Expression | Calculation near $x = 0$ | Numerical behavior |
|---|---|---|
| $E_1 = \dfrac{1 - \cos x}{\sin^2 x}$ | Subtracts $1 - \cos x$ | Unstable; loses digits |
| $E_2 = \dfrac{1}{1 + \cos x}$ | Adds $1 + \cos x$ | Stable and accurate |

[原页截图](assets/c02/slides/slide-023.jpg)

---

## Slide 24 · Why does E₁ lose accuracy?

**Why does $E_1$ lose accuracy?**

For small $x$, $\cos x$ is extremely close to 1. The subtraction $1 - \cos x$ suffers from cancellation, making rounding errors large relative to the tiny numerator. The computed cosine may even round to exactly 1, giving a zero numerator.

**Why does $E_2$ work better?**

Its denominator adds two numbers close to 1:

$$1 + \cos x \approx 2 \ \Rightarrow\ E_2 \approx \frac{1}{2}$$

There is no subtraction of nearly equal numbers.

**At exactly $x = 0$:** $E_1$ is undefined (0/0), while $E_2 = 1/2$, matching the limit of $E_1$.

[原页截图](assets/c02/slides/slide-024.jpg)

---

## Slide 25 · Solving a Quadratic Equation Numerically (correct vs. safe)

For a quadratic equation:

$$ax^2 + bx + c = 0, \qquad a \ne 0$$

the familiar quadratic formula gives:

$$x_1 = \frac{-b + \sqrt{b^2 - 4ac}}{2a}, \qquad x_2 = \frac{-b - \sqrt{b^2 - 4ac}}{2a}$$

**Can a correct formula produce an inaccurate computed answer?**

Yes. A computer stores and calculates with limited precision. When the numerator subtracts nearly equal numbers, rounding errors can become large relative to the result. If $b > 0$ and $b^2$ is much larger than $4|ac|$, then:

$$\sqrt{b^2 - 4ac} \approx b$$

Therefore, the numerator $-b + \sqrt{b^2 - 4ac}$ subtracts nearly equal quantities and is vulnerable to **cancellation**.

[原页截图](assets/c02/slides/slide-025.jpg)

---

## Slide 26 · A More Reliable Way to Compute Both Roots

**Step 1 — Compute the root that avoids cancellation.**

For $b > 0$ and real roots, use:

$$x_1 = \frac{-b - \sqrt{b^2 - 4ac}}{2a}$$

The numerator combines two negative quantities, avoiding subtraction of nearly equal magnitudes.

**Step 2 — Recover the other root using their product.**

Factoring the quadratic gives:

$$a(x - x_1)(x - x_2) = ax^2 + bx + c$$

Comparing constant terms:

$$ax_1x_2 = c \quad\Rightarrow\quad x_2 = \frac{c}{ax_1}; \qquad \text{of course, } x_1 \ne 0$$

[原页截图](assets/c02/slides/slide-026.jpg)

---

## Slide 27 · Let’s look at this example

$$x^2 + 10^8x + 1 = 0$$

$$x = \frac{-10^8 \pm \sqrt{10^{16} - 4}}{2}$$

- **SAFE:** $\dfrac{-10^8 - \sqrt{10^{16} - 4}}{2}$
- **RISK:** $\dfrac{-10^8 + \sqrt{10^{16} - 4}}{2}$

> **The equation is fine — the evaluation path creates the danger.**

[原页截图](assets/c02/slides/slide-027.jpg)

---

## Slide 28 · Rounding controls the tiny difference that remains

1. **Compute the square root in double precision** — 99,999,999.999999985
2. **Subtract nearly equal magnitudes** — $\approx -1.49012 \times 10^{-8}$
3. **Divide the remaining difference by 2** — $\approx -7.45058 \times 10^{-9}$

> **The small answer is built entirely from the least reliable digits.**

[原页截图](assets/c02/slides/slide-028.jpg)

---

## Slide 29 · Relative error of the directly computed small root

| Calculation | Computed value |
|---|---:|
| Large root, direct formula | $-1.000000000 \times 10^{8}$ |
| Small root, direct formula | $-7.450580597 \times 10^{-9}$ |
| Small root, product relation | $\approx -1.000000000 \times 10^{-8}$ |

**Relative error of the directly computed small root ≈ 25.5%**

[原页截图](assets/c02/slides/slide-029.jpg)

---

## Slide 30 · A correct formula is not always a safe calculation

1. The equation is well defined; the direct small-root evaluation is unstable.
2. Cancellation occurs in $-10^8 + \sqrt{10^{16} - 4}$ where the magnitudes are nearly equal.
3. Compute the well-resolved root first; recover the other from $x_1x_2 = c/a$. **HOW!**

> In vibration and control, an inaccurate small root can distort slow modes or long-time scales.

[原页截图](assets/c02/slides/slide-030.jpg)

---

## Slide 31 · First calculate the root that the computer can determine accurately

First calculate the root that the computer can determine accurately, then use it to calculate the difficult root indirectly.

For a general quadratic equation: $ax^2 + bx + c = 0$, the two roots always satisfy:

$$x_1x_2 = \frac{c}{a}$$

This is one of Vieta’s formulas. For our equation: $x^2 + 10^8x + 1 = 0$, we have:

$$a = 1,\quad c = 1.$$

Therefore:

$$x_1x_2 = 1/1 = 1.$$

[原页截图](assets/c02/slides/slide-031.jpg)

---

## Slide 32 · Step 1: Calculate the accurate root — Step 2: Recover the other root

**Step 1: Calculate the accurate root**

Use the safe branch of the quadratic formula:

$$x_1 = \frac{-10^8 - \sqrt{10^{16} - 4}}{2}.$$

Here, two negative numbers are added, so there is no dangerous cancellation:

$$x_1 \approx -10^8.$$

This is the **well-resolved root**: the large root that the computer calculates accurately.

**Step 2: Recover the other root**

Because $x_1x_2 = 1$, divide both sides by $x_1$:

$$x_2 = \frac{1}{x_1}.$$

Therefore:

$$x_2 \approx \frac{1}{-10^8} = -10^{-8}.$$

So:

$$x_2 \approx -0.00000001$$

[原页截图](assets/c02/slides/slide-032.jpg)

---

## Slide 33 · Conditioning vs stability

- **CONDITIONING** — If the input changes slightly, how much can the exact solution change? *Property of the mathematical problem.*
- **STABILITY** — Does the algorithm magnify the errors it encounters? *Property of the computational method.*

> **Changing the algorithm cannot cure an inherently ill-conditioned problem.**

[原页截图](assets/c02/slides/slide-033.jpg)

---

## Slide 34 · Conditioning measures input-to-output sensitivity

**Input** $x$ → **Problem** $f$ → **Output** $y = f(x)$

Small relative change $\Delta x/x$ → How large is $\Delta y/y$?

> **A condition number is an error-magnification factor for the problem itself.**

[原页截图](assets/c02/slides/slide-034.jpg)

---

## Slide 35 · Conditioning vs Stability—Two Different Questions

A numerical result depends on both the **input data** and the **calculation method**.

| Concept | Question it answers | What we examine |
|---|---|---|
| **Conditioning** | If the input changes slightly, how much does the exact answer change? | The mathematical problem |
| **Stability** | Does the calculation method keep rounding errors under control? | The numerical algorithm |

[原页截图](assets/c02/slides/slide-035.jpg)

---

## Slide 36 · Conditioning vs Stability—Two Different Questions

**Remember:**

- A **well-conditioned problem** has a relatively small output change when the input changes slightly.
- An **ill-conditioned problem** can amplify a small input change into a large output change.
- A **stable algorithm** controls errors introduced during computation.

**Key distinction:** We assess conditioning by changing the input; we assess stability by examining how we compute the answer.

[原页截图](assets/c02/slides/slide-036.jpg)

---

## Slide 37 · Conditioning — What If the Input Is Slightly Wrong?

Suppose we calculate: $f(x) = \dfrac{1}{1 - x}$

Compare two nearby inputs:

| Input | Exact output |
|---|---:|
| $x = 0.9900$ | $f(x) = 100$ |
| $\tilde x = 0.9901$ | $f(\tilde x) = 101.0101\ldots$ |

**Relative input change:**

$$\frac{|0.9901 - 0.9900|}{0.9900} \times 100\% \approx 0.0101\%$$

**Relative output change:**

$$\frac{|101.0101 - 100|}{100} \times 100\% \approx 1.0101\%$$

The relative change has been amplified by approximately **100 times**.

**What does this show?**

The problem is sensitive near $x = 1$. This happens **even with exact arithmetic**, so it is a conditioning issue.

[原页截图](assets/c02/slides/slide-037.jpg)

---

## Slide 38 · Relative condition number

We have distinguished sensitivity of the problem from reliability of the algorithm. Now we focus on conditioning: can we predict how strongly an input error will affect the answer?

For a small input change $\Delta x$:

$$\Delta f \approx f'(x)\Delta x$$

Dividing by the size of the output gives:

$$\underbrace{\frac{|\Delta f|}{|f(x)|}}_{\text{relative output change}} \approx \underbrace{\frac{|x f'(x)|}{|f(x)|}}_{\text{relative condition number }\kappa(x)} \underbrace{\frac{|\Delta x|}{|x|}}_{\text{relative input change}}$$

This applies locally when $f$ is differentiable and $x$ and $f(x)$ are nonzero.

[原页截图](assets/c02/slides/slide-038.jpg)

---

## Slide 39 · A derivative predicts local relative sensitivity

For $y = f(x)$, with $x \ne 0$ and $f(x) \ne 0$

$$\kappa(x) = \left|\frac{x f'(x)}{f(x)}\right|$$

**For a small perturbation**

$$\text{relative output error} \approx \kappa(x) \times \text{relative input error}$$

- $\kappa$ near 1: modest sensitivity
- $\kappa \gg 1$: strong sensitivity

The derivative helps measure conditioning; it does not, by itself, tell us whether an algorithm is stable.

[原页截图](assets/c02/slides/slide-039.jpg)

---

## Slide 40 · Example: How does an error in a square’s side length affect its area?

The area of a square is: $A(L) = L^2$

Suppose the true side length is **10 cm**, but the measurement is **10.1 cm**.

**1. Calculate the relative input error**

$$\frac{|\Delta L|}{L} = \frac{0.1}{10} = 0.01 = \boxed{1\%}$$

**2. Use the derivative to predict the area error**

The derivative is:

$$A'(L) = 2L$$

For a small change in side length:

$$\Delta A \approx A'(L)\Delta L = 2(10)(0.1) = 2\ \text{cm}^2$$

Since the true area is $10^2 = 100\ \text{cm}^2$, the predicted relative output error is:

$$\frac{|\Delta A|}{A} \approx 2/100 = 2\%$$

[原页截图](assets/c02/slides/slide-040.jpg)

---

## Slide 41 · Check the prediction

**Check the prediction:**

Using the measured side length:

$$\tilde A = 10.1^2 = 102.01\ \text{cm}^2$$

Actual relative area error:

$$\frac{|102.01 - 100|}{100} \times 100\% = \boxed{2.01\%}$$

The derivative predicted **2%**, very close to the actual **2.01%**.

**Connection to the condition number:**

$$\kappa(L) = \left|\frac{L A'(L)}{A(L)}\right| = \frac{L(2L)}{L^2} = \boxed{2}$$

Therefore:

Relative area error $\approx 2 \times$ relative side-length error

[原页截图](assets/c02/slides/slide-041.jpg)

---

## Slide 42 · Square root reduces relative input error by ~ half

$$f(x) = \sqrt{x} \qquad f'(x) = 1/(2\sqrt{x})$$

If the input of the square-root function has a small relative error, the output will have approximately half that relative error.

**Condition number**

$$\kappa(x) = \left|x \cdot [1/(2\sqrt{x})] / \sqrt{x}\right| = 1/2$$

> **1% relative error in x → approximately 0.5% relative error in √x**

[原页截图](assets/c02/slides/slide-042.jpg)

---

## Slide 43 · Worked square-root example

Consider: $f(x) = \sqrt{x}$, $x = 100$.

The exact output is: $f(100) = 10$.

Suppose the input contains a 1% error: $\tilde x = 101$.

The calculated output becomes: $f(101) = \sqrt{101} \approx 10.04988$.

The output relative error is:

$$\frac{|10.04988 - 10|}{10} \approx 0.004988 = 0.4988\%.$$

Therefore: **1% input error → 0.5% output error.**

[原页截图](assets/c02/slides/slide-043.jpg)

---

## Slide 44 · Why half? The derivative predicts it.

For $f(x) = \sqrt{x}$:

$$f'(x) = \frac{1}{2\sqrt{x}}$$

Therefore, the relative condition number is:

$$\kappa(x) = \left|\frac{x f'(x)}{f(x)}\right| = \frac{x}{2\sqrt{x}\sqrt{x}} = \boxed{\frac{1}{2}}, \quad x > 0$$

So, for small input errors:

$$\boxed{\text{Relative output error} \approx \frac{1}{2} \times \text{relative input error}}$$

**predicted error = 0.5%; actual error ≈ 0.4988%.**

[原页截图](assets/c02/slides/slide-044.jpg)

---

## Slide 45 · In-class problem: how sensitive is a power law?

$$f(x) = x^n, \qquad x > 0$$

1. Derive $\kappa(x) = |x f'(x)/f(x)|$.
2. If $n = 8$ and $x$ has 0.2% relative error, estimate the relative error in $x^8$.
3. Is sensitivity determined by $x$ or by $n$?

*Work individually*

[原页截图](assets/c02/slides/slide-045.jpg)

---

## Slide 46 · Step 1: Differentiate

**Step 1: Differentiate**

$$f(x) = x^n$$

$$f'(x) = n x^{n-1}$$

**Step 2: Calculate the relative condition number**

$$\kappa(x) = \left|\frac{x f'(x)}{f(x)}\right|$$

Substitute $f(x)$ and $f'(x)$:

$$\kappa(x) = \left|\frac{x(n x^{n-1})}{x^n}\right| = \left|\frac{n x^n}{x^n}\right| = |n|$$

Therefore,

$$\kappa(x) = |n|$$

[原页截图](assets/c02/slides/slide-046.jpg)

---

## Slide 47 · What does this mean?

The function $x^n$ magnifies the relative input error by approximately $n$:

$$\text{Relative output error} \approx |n| \times \text{relative input error}$$

For example, if

$$f(x) = x^5$$

and $x$ has a relative error of 1%, then:

Expected relative output error $\approx 5 \times 1\% = 5\%$

**Numerical check**

Let $|n| = 8$

Can you get 1.6%?

[原页截图](assets/c02/slides/slide-047.jpg)

---

## Slide 48 · Forward and backward error inspect opposite sides

**Problem data** → **Algorithm** → **Approximate result**

**BACKWARD ERROR** — How much must the input change to make the computed answer exact?

**FORWARD ERROR** — How far is the computed answer from the true answer?

[原页截图](assets/c02/slides/slide-048.jpg)

---

## Slide 49 · Elaboration

We want $\sqrt{4} = 2$, but an algorithm returns 2.01.

**Forward error:** $|2.01 - 2| = 0.01$.

Since $2.01^2 = 4.0401$, the answer is exact for the nearby input 4.0401.

**Absolute backward error:** $|4.0401 - 4| = 0.0401$.

![Diagram: exact paths from x and x + Δx to f(x) and ŷ, the computed path from x to ŷ, and the backward and forward error intervals](assets/c02/figures/fig-p049-01.png)

*Diagram: exact paths from $x$ and $x + \Delta x$ to $f(x)$ and $\hat y$, the computed path from $x$ to $\hat y$, and the backward and forward error intervals.*

[原页截图](assets/c02/slides/slide-049.jpg)

---

## Slide 50 · Worked example (forward): A tiny residual

$$f(x) = \sin x - x$$

We want to solve: $\sin x - x = 0$

We know that the exact root is: $x^* = 0$

A numerical method gives (proposed approximation): $x_a = 0.001$

Suppose the required accuracy is $10^{-6}$.

**Determine:**

1. How far is $x_a$ from the true root?
2. How well does $x_a$ satisfy the equation?
3. Is $x_a$ an accurate root?

[原页截图](assets/c02/slides/slide-050.jpg)

---

## Slide 51 · Step 1: Calculate the root error

The forward error measures the distance from the approximate root to the true root:

$$E_{\text{forward}} = |x_a - x^*| = |0.001 - 0| = 0.001 = 10^{-3}$$

Because:

$$10^{-3} > 10^{-6}$$

the approximate root does NOT satisfy the required root accuracy.

[原页截图](assets/c02/slides/slide-051.jpg)

---

## Slide 52 · Step 2: Calculate the residual

The residual measures how close the equation is to zero:

Using:

$$\sin x \approx x - \frac{x^3}{6} \qquad \text{(from Taylor’s polynomial)}$$

We obtain:

$$r = f(x_a) = \sin(x_a) - x_a \approx -x_a^3/6$$

Therefore:

$$r \approx -\frac{10^{-9}}{6} = -1.67 \times 10^{-10}$$

Thus:

$$|r| \approx 1.67 \times 10^{-10}$$

This residual is extremely small. For the forward error, compare the approximate root with the exact root. For the residual, put the approximate root into the original function.

[原页截图](assets/c02/slides/slide-052.jpg)

---

## Slide 53 · Step 3: Compare the results

| Measurement | Result | Conclusion |
|---|---:|---|
| Root error | $10^{-3}$ | Too large |
| Residual | $1.67 \times 10^{-10}$ | Extremely small |

**Is $x_a = 0.001$ a good root?** No, not if the required root accuracy is $10^{-6}$.

The residual is tiny, but the approximate root is still 0.001 away from the true root.

**What do we learn?**

Near $x = 0$,

$$\sin x - x \approx -\frac{x^3}{6}$$

The function is very flat there. Therefore, moving away from the root produces only a very small change in $f(x)$. **A tiny residual does not always mean a highly accurate root.**

[原页截图](assets/c02/slides/slide-053.jpg)

---

## Slide 54 · A tiny residual does not guarantee an accurate root

$f(x) = \sin x - x$  |  Exact root $x^* = 0$  |  Proposed root $x_a = 0.001$ (radians)

![Two charts: the function is very flat near zero, and the root error is still too large](assets/c02/figures/fig-p054-01.png)

**1. The function is very flat near zero**

The plot shows function value $f(x)$ (in units of $10^{-10}$) against input $x$ from 0 to 0.001. The exact root is at $x = 0$. At $x_a = 0.001$, the tiny vertical mismatch is $|f(x_a)| \approx 1.67 \times 10^{-10}$.

**2. The root error is still too large**

On a logarithmic scale of absolute root error: actual root error $|x_a - x^*| = 10^{-3}$ versus allowed error $10^{-6}$.

The root error is 1,000 times the tolerance. The proposed root fails the accuracy requirement.

**Residual:** how well does the point satisfy the equation?

**Forward error:** how far is the proposed root from the true root?

[原页截图](assets/c02/slides/slide-054.jpg)

---

## Slide 55 · Trust requires a good problem and a good algorithm

| | **Stable algorithm** — BEST CASE | **Unstable algorithm** — DANGER |
|---|---|---|
| **Well-conditioned problem** | Reliable result expected | Algorithm may spoil accuracy |
| **Ill-conditioned problem** | Best attainable result, but sensitive | Highest risk of failure |

*A stable algorithm cannot create information the input problem does not contain.*

[原页截图](assets/c02/slides/slide-055.jpg)

---

## Slide 56 · Does a tiny error shrink, remain small, or grow?

We have seen how input uncertainty affects an answer. Now let us examine the calculation process itself. When we repeat a calculation many times, **does a tiny error shrink, remain small, or grow?**

[原页截图](assets/c02/slides/slide-056.jpg)

---

## Slide 57 · If we slightly change a starting value, will repeated calculations keep the error small — or make it grow?

The exact sequence is supposed to be:

$$p_n = \left(\frac{1}{2}\right)^n$$

Therefore:

$$1,\ 0.5,\ 0.25,\ 0.125,\ \ldots$$

It should approach zero.

We calculate it using:

$$p_n = 2.5p_{n-1} - p_{n-2}$$

with: $p_0 = 1$, $p_1 = 0.5$.

**An imposed small starting perturbation**

To investigate error growth, suppose the starting value is perturbed from 0.5 to 0.500001.

[原页截图](assets/c02/slides/slide-057.jpg)

---

## Slide 58 · Step 1: Calculate the next value

We deliberately change only the second starting value:

$$0.500001 - 0.5 = 0.000001 = 10^{-6}$$

This appears harmless, right?

**Step 1: Calculate the next value**

$$\hat p_2 = 2.5(0.500001) - 1$$

$$\hat p_2 = 0.2500025$$

The correct value is:

$$p_2 = \left(\frac{1}{2}\right)^2 = 0.25$$

Therefore, the error has already increased:

$$|0.2500025 - 0.25| = 0.0000025$$

[原页截图](assets/c02/slides/slide-058.jpg)

---

## Slide 59 · Step 2: Continue the recurrence

| $n$ | Correct value $(1/2)^n$ | Computed value | Approximate error |
|---:|---:|---:|---:|
| 0 | 1.000000 | 1.000000 | 0 |
| 1 | 0.500000 | 0.500001 | $10^{-6}$ |
| 5 | 0.031250 | 0.031271 | $2.13 \times 10^{-5}$ |
| 10 | 0.000977 | 0.001659 | $6.83 \times 10^{-4}$ |
| 15 | 0.0000305 | 0.021876 | $2.18 \times 10^{-2}$ |
| 20 | 0.000000954 | 0.699052 | Approximately 0.699 |

*The correct answer approaches zero, but the computed answer eventually grows.*

[原页截图](assets/c02/slides/slide-059.jpg)

---

## Slide 60 · Why Does This Happen?

The recurrence has two possible behaviors:

$$\left(\frac{1}{2}\right)^n \quad \text{and} \quad 2^n$$

- $\left(\frac{1}{2}\right)^n$ decreases toward zero.
- $2^n$ grows rapidly.

The exact initial values produce only the decreasing behavior. However, the tiny error in $p_1$ activates a small amount of the growing behavior:

$$\text{error} \approx \frac{2}{3}(10^{-6})2^n$$

At $n = 20$:

$$\text{error} \approx \frac{2}{3}(10^{-6})(2^{20}) \approx 0.699$$

Thus, an initial error of only 0.000001 becomes approximately 0.699.

[原页截图](assets/c02/slides/slide-060.jpg)

---

## Slide 61 · Four questions should guide every numerical result

- **01 ERROR** — How far might the result be from the target?
- **02 CONDITIONING** — Does the problem amplify input uncertainty?
- **03 STABILITY** — Does the algorithm amplify computational error?

[原页截图](assets/c02/slides/slide-061.jpg)

---

## Slide 62 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
- Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. Applied Numerical Methods with MATLAB for Engineers and Scientists. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
- Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
- Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c02/slides/slide-062.jpg)

---

## Slide 63 · Thanks for listening!

**Q&A**

The class is over… but the numerical errors continue — in your homework!

[原页截图](assets/c02/slides/slide-063.jpg)

---

## Slide 64 · Today’s homework

1. **CANCELLATION** — Round to six significant digits after every operation, evaluate $\sqrt{100.001} - 10$ directly and with a conjugate. Compare the results.
2. **CONDITIONING** — For $f(x) = \ln x$, derive $\kappa(x)$. Evaluate it at $x = 1.01$ and interpret.

> **Do these both on paper (manually) and on MATLAB.**

[原页截图](assets/c02/slides/slide-064.jpg)
