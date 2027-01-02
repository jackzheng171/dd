---
title: "Class 11 — Numerical ODEs"
source_pdf: "Numercial Analysis 1 - Class 11 - R1.pdf"
slide_count: 69
unit: "(8/8) Numerical ODEs"
---

# Numerical Analysis I · Class 11 — Numerical ODEs

> **来源**：`Numercial Analysis 1 - Class 11 - R1.pdf` · 69 张幻灯片
> **单元**：(8/8) Numerical ODEs
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes |
| 4 | Class 10 review: can you recover the temperatures? |
| 5 | Class 10 review: the two steady temperatures |
| 6 | Initial-value problems: Euler and Runge–Kutta |
| 7 | What happens when we switch off heater A? |
| 8 | What does an ordinary differential equation give us? |
| 9 | Why does the starting temperature matter? |
| 10 | Where does the cooling rate come from? |
| 11 | The cooling equation at any temperature |
| 12 | How do we read the general notation? |
| 13 | From a measured change to a predicted change |
| 14 | Which values do we know at each step? |
| 15 | Euler’s method: use the slope at the start |
| 16 | Euler, step 1: from zero to two minutes |
| 17 | Why does the first Euler step go too low? |
| 18 | Euler, step 2: from two to four minutes |
| 19 | How to organize Euler calculations |
| 20 | What if the slope also depends on time? |
| 21 | Textbook example: calculate the first step |
| 22 | Textbook example: calculate the second step |
| 23 | Check the estimates against a known solution |
| 24 | In class: a zero slope at the start |
| 25 | Solution: why does the first value stay at 1? |
| 26 | Solution: finish the second Euler step |
| 27 | Why did Euler miss the curve? |
| 28 | Return to the block: halve the step size |
| 29 | A reference temperature for checking our work |
| 30 | How does Euler’s error change with h? |
| 31 | Where does the error in one step come from? |
| 32 | Why is the final error only first order? |
| 33 | Can a cooling calculation predict warming? |
| 34 | In class: which step sizes are sensible? |
| 35 | Solution: apply the multiplier twice |
| 36 | Which Euler steps approach equilibrium? |
| 37 | Could a second slope improve each step? |
| 38 | Modified Euler: predict, then correct |
| 39 | Cooling example: predict the endpoint |
| 40 | Cooling example: correct the temperature |
| 41 | Modified Euler: finish the four-minute test |
| 42 | Two slopes change the laboratory decision |
| 43 | In class: correct the textbook prediction |
| 44 | Solution: the corrected value at t = 0.2 |
| 45 | Solution: the corrected value at t = 0.4 |
| 46 | Why look inside the step? |
| 47 | Classical Runge–Kutta uses four slopes |
| 48 | Which point supplies each RK4 slope? |
| 49 | How do we combine the four slopes? |
| 50 | Where have we seen these weights before? |
| 51 | In class: one RK4 step for the block |
| 52 | Solution: the first two cooling slopes |
| 53 | Solution: the last two cooling slopes |
| 54 | Solution: the block temperature at minute 2 |
| 55 | What if we can afford only four rate evaluations? |
| 56 | RK4: cover four minutes in one step |
| 57 | Can the technician start after four minutes? |
| 58 | What if we do not know the exact answer? |
| 59 | What does fourth-order accuracy mean? |
| 60 | In class: how much water is in the tank? |
| 61 | Tank solution: write the model and use Euler |
| 62 | Tank solution: use two slopes in one step |
| 63 | Which method would you choose? |
| 64 | Key references |
| 65 | Thanks for listening! |
| 66 | Today’s homework |
| 67 | Exam rules and answer order |
| 68 | Show your calculations for full credit |
| 69 | How to count eight significant digits |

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

[原页截图](assets/c11/slides/slide-001.jpg)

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

[原页截图](assets/c11/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes

- Describe **the rate of** cooling and identify the starting value. Together they define an initial-value problem.
- Use **Euler’s method** to advance from one time to the next. Check what happens if the time step is too long.
- Use two slopes with **modified Euler** and four slopes with the classical **Runge–Kutta** method.
- **Compare** the predicted temperatures at the same time and decide whether the technician can start.

[原页截图](assets/c11/slides/slide-003.jpg)

---

## Slide 4 · Class 10 review: can you recover the temperatures?

Two blocks were in a room at 20 °C. The unknowns $x$ and $y$ were their temperature rises above the room temperature.

1. Eliminate $x$ by adding one quarter of the first equation to the second. What are $x$ and $y$?
2. What are the actual block temperatures? Which values stay fixed when the system reaches equilibrium?

$$4x - y = 20 \qquad -x + 2y = 2$$

> Equilibrium means that the temperatures have stopped changing.

[原页截图](assets/c11/slides/slide-004.jpg)

---

## Slide 5 · Class 10 review: the two steady temperatures

Adding one quarter of the first row to the second gives $(2 - 1/4)y = 2 + 5$. Therefore $(7/4)y = 7$ and $y = 4$.

The first row gives $4x = 20 + 4$, so $x = 6$. Add 20 °C to both rises.

| Block | Rise above the room | Temperature |
|---|---|---|
| $A$ | 6 °C | $20 + 6 = 26$ °C |
| $B$ | 4 °C | $20 + 4 = 24$ °C |

Elimination and LU gave these values directly. Jacobi and Gauss–Seidel approached them by repeating updates.

> An iteration in Class 10 counted calculations. It did not represent a minute of heating.

[原页截图](assets/c11/slides/slide-005.jpg)

---

## Slide 6 · Initial-value problems: Euler and Runge–Kutta

Last class we calculated the final temperatures of two metal blocks. Now we switch off one heater and start a stopwatch.

When will the block be cool enough to test? We know its starting temperature and a rule for how fast it cools.

Today we will use that rate to predict a temperature, then check whether the prediction is accurate enough for a laboratory test.

> A starting value tells us where to begin. A rate tells us how to move forward.

[原页截图](assets/c11/slides/slide-006.jpg)

---

## Slide 7 · What happens when we switch off heater A?

Switch off heater A and separate the blocks at time zero. The room stays at 20 °C. We follow only block A.

Block A starts at 26 °C. A lab test can begin once its temperature is at most 22.60 °C.

The technician plans to start four minutes after switching off the heater. Will the block be cool enough to begin the test?

> The final temperature is 20 °C. To decide when to test, we need the temperature at minute 4.

[原页截图](assets/c11/slides/slide-007.jpg)

---

## Slide 8 · What does an ordinary differential equation give us?

Let $t$ be time in minutes and $T(t)$ the block temperature in °C. The derivative $dT/dt$ is the rate of temperature change in °C per minute.

**A differential equation relates an unknown function to one or more of its derivatives.** Here the only independent variable is time, so it is an Ordinary Differential Equation (ODE).

We will use first-order equations. This means that the highest derivative in the equation is the first derivative.

> We know a rule for the slope at the current point. We want values of the function later.

[原页截图](assets/c11/slides/slide-008.jpg)

---

## Slide 9 · Why does the starting temperature matter?

Imagine two identical blocks cooling separately. One starts at 26 °C, the other at 24 °C.

Both approach 20 °C, yet their temperatures after four minutes differ.

The initial condition selects the starting point. Here $T(0) = 26$ °C.

![Two cooling curves starting at 26 °C and 24 °C, both approaching the 20 °C room temperature](assets/c11/figures/fig-p009-01.png)

*Temperature (°C) versus Time (min): Start at 26 °C, Start at 24 °C, Room.*

> An initial-value problem (IVP) gives a differential equation and a starting value.

[原页截图](assets/c11/slides/slide-009.jpg)

---

## Slide 10 · Where does the cooling rate come from?

In Class 10, block A lost 3 watts for each degree above room temperature. One watt is one joule of energy per second.

At 26 °C, the block loses $3(26 - 20) = 18$ watts (joules per second). At that instant the rate is $18 \times 60 = 1{,}080$ joules per minute.

Assume this block releases 900 joules when its temperature falls by 1 °C. This is its heat capacity, 900 J/°C.

$$\text{Initial temperature rate} = -1{,}080/900 = -1.2\ ^\circ\text{C/min}$$

> The minus sign means the block is losing energy and its temperature is falling.

[原页截图](assets/c11/slides/slide-010.jpg)

---

## Slide 11 · The cooling equation at any temperature

At temperature $T$ the difference from the room is $T - 20$. The block loses $3(T - 20)$ joules per second.

Multiply by 60 to use minutes and divide by 900 to convert energy change to temperature change. The coefficient is $3 \times 60/900 = 0.2$ per minute.

At 26 °C the rate is $-1.2$ °C/min. At 23 °C it is $-0.6$ °C/min. What happens at 20 °C?

$$dT/dt = -0.2(T - 20) \qquad T(0) = 26$$

> At 20 °C the rate is zero. The block cools more slowly as it approaches the room temperature.

[原页截图](assets/c11/slides/slide-011.jpg)

---

## Slide 12 · How do we read the general notation?

Write the unknown quantity as $y(t)$. The derivative $y'$ means $dy/dt$. The function $f(t, y)$ gives this slope at time $t$ and value $y$.

A subscript 0 marks the start. Read $y(t_0) = y_0$ as “at the initial time, the value is $y$ zero.”

| Meaning | General notation | Cooling example |
|---|---|---|
| Unknown function | $y(t)$ | $T(t)$ |
| Rate rule | $y' = f(t, y)$ | $T' = -0.2(T - 20)$ |
| Initial condition | $y(t_0) = y_0$ | $T(0) = 26$ |
| Target value | $y$ at the final time | $T(4)$ |

> In the cooling model, the current temperature alone determines the rate.

[原页截图](assets/c11/slides/slide-012.jpg)

---

## Slide 13 · From a measured change to a predicted change

In Class 9, we estimated a derivative from two nearby function values. Let $h$ be the positive time between them.

The forward difference was $y'(t) \approx [y(t + h) - y(t)]/h$.

This time the rate is given. Multiply both sides by $h$ and add $y(t)$ to predict the next value.

$$y(t + h) \approx y(t) + h\,y'(t)$$

> Rate × time gives a change. Add that change to the current value.

[原页截图](assets/c11/slides/slide-013.jpg)

---

## Slide 14 · Which values do we know at each step?

Let $n$ count completed steps, beginning at $n = 0$. Write $t_n$ for the current time and $w_n$ for our estimate of $y(t_n)$. The starting value $w_0 = y_0$ is given.

With a constant step $h$, the next time is $t_{n+1} = t_n + h$. From 0 to 4 minutes with $h = 2$ minutes, we need $(4 - 0)/2 = 2$ steps.

| Step $n$ | Time $t_n$ (min) | Temperature estimate $T_n$ |
|---:|---:|---|
| 0 | 0 | 26 °C, given |
| 1 | $0 + 2 = 2$ | To calculate |
| 2 | $2 + 2 = 4$ | To calculate |

> Two steps produce three time points because the starting point is included.

[原页截图](assets/c11/slides/slide-014.jpg)

---

## Slide 15 · Euler’s method: use the slope at the start

At the current point $(t_n, w_n)$, calculate the slope $f(t_n, w_n)$. Euler uses this slope for the entire step.

Multiply the slope by the step size $h$ to estimate the change. Add it to $w_n$, then move the time forward by $h$.

The result $w_{n+1}$ becomes the starting value for the next step.

$$w_{n+1} = w_n + h f(t_n, w_n) \qquad t_{n+1} = t_n + h$$

> The formula uses the time and value at the beginning of the step.

[原页截图](assets/c11/slides/slide-015.jpg)

---

## Slide 16 · Euler, step 1: from zero to two minutes

Use $T_n$ for the temperature estimate. Start at $T_0 = 26$ °C with $h = 2$ min. The cooling rule gives the slope $-0.2(T_n - 20)$.

At the start, the slope is $-0.2(26 - 20) = -1.2$ °C/min.

The estimated temperature change over the step is $2(-1.2) = -2.4$ °C. Add this change to 26 °C.

$$T_1 = 26 + 2(-1.2) = 23.6\ ^\circ\text{C}$$

> The change is $-2.4$ °C. The predicted temperature is $23.6$ °C.

[原页截图](assets/c11/slides/slide-016.jpg)

---

## Slide 17 · Why does the first Euler step go too low?

The orange line starts with the correct slope, $-1.2$ °C/min.

As the block cools, the rate becomes less negative. The blue curve gradually flattens.

Euler keeps the original slope for two minutes, so it predicts too much cooling.

![Temperature against time: the model solution curve and the straight first Euler step](assets/c11/figures/fig-p017-01.png)

*Temperature (°C) versus Time (min): Model solution, Euler step.*

> The straight line follows the tangent at the starting point.

[原页截图](assets/c11/slides/slide-017.jpg)

---

## Slide 18 · Euler, step 2: from two to four minutes

The current value is now $T_1 = 23.6$ °C. Recalculate the slope using this temperature.

Slope $= -0.2(23.6 - 20) = -0.2(3.6) = -0.72$ °C/min.

In two minutes, the predicted change is $2(-0.72) = -1.44$ °C. The new time is $2 + 2 = 4$ min.

$$T_2 = 23.6 - 1.44 = 22.16\ ^\circ\text{C}$$

> The estimate is below 22.60 °C. We still have to check its accuracy before deciding.

[原页截图](assets/c11/slides/slide-018.jpg)

---

## Slide 19 · How to organize Euler calculations

Each row describes one complete step. Copy the ending temperature into the next row, then calculate a fresh slope.

| Time (min) | Start (°C) | Rate (°C/min) | Change (°C) | End (°C) |
|---|---:|---:|---:|---:|
| 0 to 2 | 26 | −1.20 | −2.40 | **23.60** |
| 2 to 4 | **23.60** | −0.72 | −1.44 | 22.16 |

The step number counts updates. The time increases by $h$ minutes per update, so $T_2$ estimates $T(4)$ here.

> Before doing any arithmetic, write the starting time, the target time and the step size.

[原页截图](assets/c11/slides/slide-019.jpg)

---

## Slide 20 · What if the slope also depends on time?

The cooling rate used only $T$. In many problems the surroundings change, so the slope also depends on time.

Consider the textbook problem $y' = y - t^2 + 1$ with $y(0) = 0.5$. Use $h = 0.2$ to estimate $y(0.4)$.

Here $f(t, y) = y - t^2 + 1$. At each step replace $t$ by the current time $t_n$ and $y$ by the estimate $w_n$.

$$w_{n+1} = w_n + 0.2(w_n - t_n^2 + 1)$$

> The term $-t^2$ makes the time supplied to the rate formula important.

[原页截图](assets/c11/slides/slide-020.jpg)

---

## Slide 21 · Textbook example: calculate the first step

At $t_0 = 0$ the initial value is $w_0 = 0.5$. We want the estimate at $t_1 = 0.2$.

Slope at the start: $f(0, 0.5) = 0.5 - 0^2 + 1 = 1.5$.

Multiply by $h = 0.2$. The predicted increase is $0.2(1.5) = 0.3$. Add the increase to the starting value.

$$w_1 = 0.5 + 0.2(1.5) = 0.8$$

> The slope 1.5 and the increase 0.3 are different quantities.

[原页截图](assets/c11/slides/slide-021.jpg)

---

## Slide 22 · Textbook example: calculate the second step

We now have $t_1 = 0.2$ and $w_1 = 0.8$. The destination is $t_2 = 0.4$.

Use both updated inputs: $f(0.2, 0.8) = 0.8 - (0.2)^2 + 1 = 0.8 - 0.04 + 1 = 1.76$.

The predicted increase is $0.2(1.76) = 0.352$. Add it to 0.8.

$$w_2 = 0.8 + 0.352 = 1.152$$

> Using 0.4 inside the slope formula would use the end time instead of the start time.

[原页截图](assets/c11/slides/slide-022.jpg)

---

## Slide 23 · Check the estimates against a known solution

For this problem the book gives $y(t) = (t + 1)^2 - 0.5\exp(t)$, where $\exp(t)$ means $e$ raised to the power $t$. We use it to check our estimates.

| Time $t$ | Euler estimate | Reference value | Absolute error |
|---:|---:|---:|---:|
| 0 | 0.50000000 | 0.50000000 | 0 |
| 0.2 | 0.80000000 | 0.82929862 | 0.02929862 |
| 0.4 | 1.15200000 | 1.21408765 | 0.06208765 |

At $t = 0.4$, the reference is $1.4^2 - 0.5\exp(0.4) \approx 1.21408765$. The error is approximately $1.21408765 - 1.152 = 0.06208765$.

> In a new problem the exact solution may be unavailable. We will learn a check for that case.

[原页截图](assets/c11/slides/slide-023.jpg)

---

## Slide 24 · In class: a zero slope at the start

Consider Sauer’s example $y' = ty + t^3$, with $y(0) = 1$. Use $h = 0.2$. The product $ty$ means $t$ multiplied by $y$.

1. Use two Euler steps to estimate $y(0.2)$ and $y(0.4)$.
2. Find the slope at the beginning of each step. Does a zero initial slope mean that $y$ will stay constant?
3. Given $y(0.4) \approx 1.08986120$, calculate the absolute error at $t = 0.4$.

$$f(t, y) = ty + t^3 \qquad w_{n+1} = w_n + 0.2\,f(t_n, w_n)$$

> You have three minutes. Make a table with time, value, slope and next value.

[原页截图](assets/c11/slides/slide-024.jpg)

---

## Slide 25 · Solution: why does the first value stay at 1?

Start at $t_0 = 0$, $w_0 = 1$. The first slope is $f(0, 1) = 0(1) + 0^3 = 0$.

Euler predicts no change in this step: $w_1 = 1 + 0.2(0) = 1$. The time still advances to $t_1 = 0.2$.

Now the rate is $f(0.2, 1) = 0.2(1) + (0.2)^3 = 0.2 + 0.008 = 0.208$.

$$w_1 = 1 \qquad \text{Slope for the second step} = 0.208$$

> Zero slope at a single instant does not imply zero slope throughout the step.

[原页截图](assets/c11/slides/slide-025.jpg)

---

## Slide 26 · Solution: finish the second Euler step

With $h = 0.2$ the second increase is $0.2(0.208) = 0.0416$. The estimate at $t = 0.4$ is $1 + 0.0416 = 1.0416$.

| Start time | Start value | Slope | Change | End time | Next value |
|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 0 | 0 | 0.2 | 1 |
| 0.2 | 1 | 0.208 | 0.0416 | 0.4 | 1.0416 |
| 0.4 | 1.0416 | 0.48064 | 0.096128 | 0.6 | 1.137728 |

Compare 1.0416 with the supplied value 1.08986120. The absolute error is approximately 0.04826120.

> The time advances even if the first update leaves the numerical value unchanged.

[原页截图](assets/c11/slides/slide-026.jpg)

---

## Slide 27 · Why did Euler miss the curve?

In Sauer’s example, the first tangent is horizontal. The true solution begins to bend upwards immediately.

The first Euler line keeps that horizontal slope all the way to $t = 0.2$.

Could we reduce the gap by updating the slope more often?

![Value of y against time: the exact solution curve and the two-segment Euler approximation](assets/c11/figures/fig-p027-01.png)

*Value of y versus Time t: Exact solution, Euler.*

> To judge the effect of step size, compare estimates at the same final time.

[原页截图](assets/c11/slides/slide-027.jpg)

---

## Slide 28 · Return to the block: halve the step size

With $h = 2$ min we obtained 22.16 °C at four minutes. Try $h = 1$ min. We now need four steps instead of two.

First step: $T_1 = 26 + 1(-1.2) = 24.8$ °C. Next rate: $-0.2(24.8 - 20) = -0.96$ °C/min.

| Start (min) | Start (°C) | Rate (°C/min) | End (°C) |
|---:|---:|---:|---:|
| 0 | 26 | −1.2 | 24.8 |
| 1 | 24.8 | −0.96 | 23.84 |
| 2 | 23.84 | −0.768 | 23.072 |
| **3** | **23.072** | **−0.6144** | **22.4576** |

> The shorter step gives 22.4576 °C at minute 4. Is that accurate enough?

[原页截图](assets/c11/slides/slide-028.jpg)

---

## Slide 29 · A reference temperature for checking our work

For this particular cooling model, the exact solution is $T(t) = 20 + 6\exp(-0.2t)$.

Check the start: $\exp(0) = 1$, so $T(0) = 20 + 6 = 26$. Differentiating gives $T'(t) = -1.2\exp(-0.2t)$, exactly $-0.2(T - 20)$.

At four minutes, $T(4) = 20 + 6\exp(-0.8) \approx 22.69597378$ °C.

$$\text{Absolute error for } h = 1\text{ min: } 22.69597378 - 22.4576 \approx 0.23837\ ^\circ\text{C}$$

> The model puts the block above 22.60 °C. Both earlier Euler estimates would start the test too soon.

[原页截图](assets/c11/slides/slide-029.jpg)

---

## Slide 30 · How does Euler’s error change with h?

Repeat the calculation to the same final time, four minutes. Each time $h$ halves, the number of steps doubles. Values shown below are rounded after calculation.

| H (min) | Steps | Estimate at 4 min (°C) | Absolute error (°C) |
|---:|---:|---:|---:|
| 2 | 2 | 22.16000 | 0.53597 |
| 1 | 4 | 22.45760 | 0.23837 |
| 0.5 | 8 | 22.58280 | 0.11317 |
| **0.25** | **16** | **22.64076** | **0.05521** |
| **0.125** | **32** | **22.66870** | **0.02728** |

> For small $h$, halving $h$ roughly halves Euler’s error. This is first-order accuracy.

[原页截图](assets/c11/slides/slide-030.jpg)

---

## Slide 31 · Where does the error in one step come from?

Recall the Taylor polynomial from Class 1. Starting at the exact value, the next value equals the tangent prediction plus a correction for curvature.

If the second derivative is continuous, the correction is $(h^2/2)y''(\xi)$. Here $\xi$ (xi) is some point between $t$ and $t + h$. We do not need its exact location.

Euler keeps the first two terms. For bounded curvature, the omitted correction is at most a constant times $h^2$.

$$y(t + h) = y(t) + h\,y'(t) + (h^2/2)y''(\xi)$$

> Halving the step makes the one-step error roughly one quarter as large when curvature is similar.

[原页截图](assets/c11/slides/slide-031.jpg)

---

## Slide 32 · Why is the final error only first order?

The one-step error measures the miss after one step from an exact starting value. The global error is the difference between the exact and numerical values after all steps.

To reach a fixed time with half the step size, we take twice as many steps. Each step introduces roughly one quarter as much new error.

When the equation is smooth and the steps remain stable, the **accumulated** effect is typically about $2 \times 1/4 = 1/2$ as large.

| Compared with the original $h$ | Steps | One-step error | Final error |
|---|---|---|---|
| Using $h/2$ | Twice as many | About 1/4 | About 1/2 |

> One-step accuracy and accuracy at the final time answer different questions.

[原页截图](assets/c11/slides/slide-032.jpg)

---

## Slide 33 · Can a cooling calculation predict warming?

Let $D_n = T_n - 20$ be the temperature difference. Euler gives $T_{n+1} = T_n - 0.2h(T_n - 20)$. Subtract 20 from both sides.

Then $D_{n+1} = D_n - 0.2hD_n$. Factor out $D_n$. The number multiplying $D_n$ tells us how much of the temperature difference remains.

For $h = 2$, the multiplier is $1 - 0.2(2) = 0.6$. The first rise drops from 6 to $0.6(6) = 3.6$ °C.

$$D_{n+1} = (1 - 0.2h)D_n$$

> A negative multiplier puts the next temperature on the opposite side of room temperature.

[原页截图](assets/c11/slides/slide-033.jpg)

---

## Slide 34 · In class: which step sizes are sensible?

Begin at 26 °C in a 20 °C room. The initial temperature difference is $D_0 = 6$ °C.

1. For each step size below, calculate the multiplier $1 - 0.2h$.
2. Multiply $D_0$ by that number twice to find $D_1$ and $D_2$. Add 20 to recover the temperatures.
3. Which calculation cools smoothly? Which crosses below room temperature? Which moves farther from equilibrium?

$$\text{Try } h = 2\text{ min}, \qquad h = 6\text{ min} \qquad \text{and} \qquad h = 12\text{ min}$$

> You have two minutes. Compare behavior over steps, since the time per step differs.

[原页截图](assets/c11/slides/slide-034.jpg)

---

## Slide 35 · Solution: apply the multiplier twice

For $h = 6$, the multiplier is $1 - 0.2(6) = -0.2$. Thus, $D_1 = -0.2(6) = -1.2$ and $D_2 = -0.2(-1.2) = 0.24$.

| $h$ (min) | Multiplier | $D_1$ (°C) | $D_2$ (°C) | $T_1$ and $T_2$ (°C) |
|---:|---:|---:|---:|---|
| 2 | 0.6 | 3.6 | 2.16 | 23.6, 22.16 |
| 6 | −0.2 | −1.2 | 0.24 | 18.8, 20.24 |
| **12** | **−1.4** | **−8.4** | **11.76** | **11.6, 31.76** |

With $h = 12$, the differences change sign and grow in size. The physical block cools towards 20 °C, so this growth is a *numerical instability*.

> A decaying numerical result can still cross 20 °C and be physically misleading.

[原页截图](assets/c11/slides/slide-035.jpg)

---

## Slide 36 · Which Euler steps approach equilibrium?

For the difference to shrink, the multiplier must have magnitude below 1. Here that means $-1 < 1 - 0.2h < 1$.

Subtract 1 throughout: $-2 < -0.2h < 0$. Divide by $-0.2$ and reverse the inequalities: $0 < h < 10$ minutes.

To stay at or above room temperature, the multiplier must also be nonnegative. This requires $h \le 5$ minutes.

$$\text{Decay: } 0 < h < 10\text{ min} \qquad \text{No crossing: } 0 < h \le 5\text{ min}$$

> These limits belong to this cooling equation. Stability alone does not guarantee accuracy.

[原页截图](assets/c11/slides/slide-036.jpg)

---

## Slide 37 · Could a second slope improve each step?

In Class 9, we approximated an area using a trapezoid: interval width times the average of the two endpoint heights.

Here the height is the rate of change. The area under a rate curve is the total change in the quantity.

We know the starting slope. To find a slope at the far end, we first need an estimate of the value there.

$$\text{Estimated change} \approx h \times (\text{starting slope} + \text{estimated ending slope})/2$$

> Euler can supply the trial endpoint. We can then use both slopes to improve the answer.

[原页截图](assets/c11/slides/slide-037.jpg)

---

## Slide 38 · Modified Euler: predict, then correct

We will call the starting slope $s_1$ and the estimated ending slope $s_2$. The letter $p$ denotes a temporary prediction made with Euler’s method.

| Action | Calculation | Meaning |
|---|---|---|
| 1. Start | $s_1 = f(t_n, w_n)$ | Slope at the current point |
| 2. Predict | $p = w_n + h s_1$ | Trial value at the end |
| 3. Recalculate | $s_2 = f(t_n + h, p)$ | Slope at the trial endpoint |
| **4. Correct** | $\mathbf{w_{n+1} = w_n + h(s_1 + s_2)/2}$ | **Accept the revised value** |

The last line starts again from $w_n$. The prediction $p$ is only used to evaluate the second slope.

> This is a two-stage Runge–Kutta method. A stage is one evaluation of the rate function.

[原页截图](assets/c11/slides/slide-038.jpg)

---

## Slide 39 · Cooling example: predict the endpoint

Return to the first two minutes. The starting temperature is 26 °C and $h = 2$ min.

Starting slope: $s_1 = -0.2(26 - 20) = -1.2$ °C/min.

Euler prediction: $p = 26 + 2(-1.2) = 23.6$ °C. Use this temperature to estimate the slope at the end of the step.

$$s_2 = -0.2(23.6 - 20) = -0.72\ ^\circ\text{C/min}$$

> The prediction of 23.6 °C is a temporary input. We have not accepted it yet.

[原页截图](assets/c11/slides/slide-039.jpg)

---

## Slide 40 · Cooling example: correct the temperature

The average of the two slopes is $[-1.2 + (-0.72)]/2 = -0.96$ °C/min. Over two minutes the estimated change is $2(-0.96) = -1.92$ °C. Add that change to the starting 26 °C.

The reference value at two minutes is $20 + 6\exp(-0.4) \approx 24.02192$ °C. Modified Euler misses it by about 0.05808 °C.

$$T_1 = 26 + 2(-0.96) = 24.08\ ^\circ\text{C}$$

> Use 24.08 °C as the next starting value. Discard the prediction of 23.6 °C.

[原页截图](assets/c11/slides/slide-040.jpg)

---

## Slide 41 · Modified Euler: finish the four-minute test

Start at minute 2 with the corrected value of 24.08 °C. Repeat the same four calculations for the interval from 2 to 4 minutes.

| Quantity | Substitution | Result |
|---|---|---|
| Start slope $s_1$ | $-0.2(24.08 - 20)$ | $-0.816$ °C/min |
| Prediction $p$ | $24.08 + 2(-0.816)$ | 22.448 °C |
| End slope $s_2$ | $-0.2(22.448 - 20)$ | $-0.4896$ °C/min |
| **Corrected $T_2$** | $24.08 + 2(-0.816 - 0.4896)/2$ | **22.7744 °C** |

The reference is approximately 22.69597 °C. This estimate is about 0.07843 °C too high, but it gives the correct decision to wait.

> The prediction and the correction both start from 24.08 °C.

[原页截图](assets/c11/slides/slide-041.jpg)

---

## Slide 42 · Two slopes change the laboratory decision

The same two-minute steps give different answers at minute 4.

Euler estimates 22.16 °C. Modified Euler estimates 22.7744 °C.

The model predicts about 22.696 °C, above the 22.60 °C limit.

![Temperature curves at minute 4: exact solution, Euler, and modified Euler](assets/c11/figures/fig-p042-01.png)

*Temperature (°C) versus Time (min): Exact, Euler, Modified Euler.*

> The more accurate method changes the decision from “start” to “wait” in this example.

[原页截图](assets/c11/slides/slide-042.jpg)

---

## Slide 43 · In class: correct the textbook prediction

Return to $y' = y - t^2 + 1$, $y(0) = 0.5$. Use modified Euler with $h = 0.2$.

1. Estimate $y(0.2)$. List the two slopes, the prediction and the corrected value.
2. Start the next step from your corrected value and estimate $y(0.4)$.
3. Compare your estimate at 0.4 with Euler’s 1.152. The reference value is 1.21408765.

$$p = w_n + h s_1 \qquad s_2 = f(t_n + h, p) \qquad w_{n+1} = w_n + h(s_1 + s_2)/2$$

> You have three minutes. The second slope uses the end time and the predicted value.

[原页截图](assets/c11/slides/slide-043.jpg)

---

## Slide 44 · Solution: the corrected value at t = 0.2

Start slope: $s_1 = f(0, 0.5) = 0.5 - 0^2 + 1 = 1.5$.

Prediction: $p = 0.5 + 0.2(1.5) = 0.8$.

End slope: $s_2 = f(0.2, 0.8) = 0.8 - (0.2)^2 + 1 = 1.76$.

The average slope is $(1.5 + 1.76)/2 = 1.63$. Multiply by 0.2 to obtain a change of 0.326.

$$w_1 = 0.5 + 0.2(1.63) = 0.826$$

> Both Euler and $1^{\text{st}}$ step of modified Euler predict 0.8 first. Only modified Euler corrects it to 0.826.

[原页截图](assets/c11/slides/slide-044.jpg)

---

## Slide 45 · Solution: the corrected value at t = 0.4

Begin at $t_1 = 0.2$ with $w_1 = 0.826$. The next step ends at 0.4.

| Quantity | Substitution | Result |
|---|---|---|
| Start slope $s_1$ | $0.826 - (0.2)^2 + 1$ | 1.786 |
| Prediction $p$ | $0.826 + 0.2(1.786)$ | 1.1832 |
| End slope $s_2$ | $1.1832 - (0.4)^2 + 1$ | 2.0232 |
| **Corrected $w_2$** | $0.826 + 0.2(1.786 + 2.0232)/2$ | **1.20692** |

The absolute error is approximately $1.21408765 - 1.20692 = 0.00716765$. Euler’s error was about 0.06208765.

> The new starting slope is 1.786. The earlier 1.76 came from the uncorrected prediction.

[原页截图](assets/c11/slides/slide-045.jpg)

---

## Slide 46 · Why look inside the step?

Modified Euler samples a slope at the start and another at a predicted endpoint. It does not sample the middle of the interval. Consider $y' = 6t(1 - t)$ between 0 and 1. Both endpoint slopes are zero, but the middle slope is 1.5.

One step using just the endpoints would predict zero change, even though the rate is positive inside.

![Rate of change 6t(1 − t) from 0 to 1, with endpoint and midpoint markers](assets/c11/figures/fig-p046-01.png)

*Rate of change versus Time t: Rate, Endpoints, Middle.*

> The area under this curve is positive. To detect it, we need information inside the interval.

[原页截图](assets/c11/slides/slide-046.jpg)

---

## Slide 47 · Classical Runge–Kutta uses four slopes

Runge–Kutta methods estimate the change over one step by combining several slopes. The classical fourth-order method is abbreviated **RK4**.

$RK4$ takes a slope at the start, two at the middle and one at the end. Each new trial value comes from the preceding slope.

All four calculations belong to one step of length $h$. We accept only one new value at the end.

$$\text{Starting time: } t_n \qquad \text{Middle time: } t_n + h/2 \qquad \text{End time: } t_n + h$$

> Fourth order means that halving a small step typically cuts the final error by a factor of 16.

[原页截图](assets/c11/slides/slide-047.jpg)

---

## Slide 48 · Which point supplies each RK4 slope?

Each row gives the two inputs to $f$: a time and a trial value. Evaluate the rows from top to bottom. We use $s_1, s_2, s_3$ and $s_4$ for slopes.

| Stage | Time | Value supplied to $f$ | Slope |
|---|---|---|---|
| 1. Start | $t_n$ | $w_n$ | $s_1 = f(t_n, w_n)$ |
| 2. Middle | $t_n + h/2$ | $w_n + (h/2)s_1$ | $s_2 = f(t_n + h/2, w_n + (h/2)s_1)$ |
| 3. Middle | $t_n + h/2$ | $w_n + (h/2)s_2$ | $s_3 = f(t_n + h/2, w_n + (h/2)s_2)$ |
| 4. End | $t_n + h$ | $w_n + h s_3$ | $s_4 = f(t_n + h, w_n + h s_3)$ |

> Every trial value starts from the original $w_n$. Never add one trial value to another.

[原页截图](assets/c11/slides/slide-048.jpg)

---

## Slide 49 · How do we combine the four slopes?

The classical $RK4$ formula gives weights 1, 2, 2 and 1 to the slopes. These weights add to 6, so divide the weighted sum by 6 to obtain an average slope.

The weights and trial points are chosen to match the Taylor expansion through the fourth power of $h$ for a smooth problem.

Multiply the average slope by $h$ to get the change. Add that change to the starting value $w_n$.

$$w_{n+1} = w_n + (h/6)(s_1 + 2s_2 + 2s_3 + s_4)$$

> Dividing by 6 makes the weights sum to 1. Four equal weights would give a different method.

[原页截图](assets/c11/slides/slide-049.jpg)

---

## Slide 50 · Where have we seen these weights before?

For $y' = 6t(1 - t)$ on $[0, 1]$, the rate depends only on time. Both midpoint calculations therefore give the same slope.

This gives $s_1 = 0$, $s_2 = s_3 = 6(0.5)(0.5) = 1.5$ and $s_4 = 0$.

The two middle weights combine to give 4. The resulting weights 1, 4, 1 are those of Simpson’s rule from Class 9.

$$\text{Change} = (1/6)[0 + 2(1.5) + 2(1.5) + 0] = 1$$

> If the slope also depends on $y$, the two midpoint values can differ. Then we need both.

[原页截图](assets/c11/slides/slide-050.jpg)

---

## Slide 51 · In class: one RK4 step for the block

The block starts at 26 °C and obeys $T' = -0.2(T - 20)$. Use $h = 2$ min to estimate its temperature at minute 2.

1. Calculate four slopes at times 0, 1, 1 and 2 min. Write down the trial temperature used for each slope.
2. Combine the slopes. Compare your answer with the reference temperature 24.02192 °C.
3. Which value would you use to start the next step?

$$T_1 = 26 + (2/6)(s_1 + 2s_2 + 2s_3 + s_4)$$

> You have four minutes. Use $h/2 = 1$ for the middle stages and $h = 2$ for the final trial.

[原页截图](assets/c11/slides/slide-051.jpg)

---

## Slide 52 · Solution: the first two cooling slopes

At time 0, start with 26 °C. The first rate is $s_1 = -0.2(26 - 20) = -1.2$ °C/min. At the midpoint, $h/2 = 1$ min. The trial temperature is $26 + 1(-1.2) = 24.8$ °C.

The block is now closer to room temperature, so the magnitude of the cooling rate is smaller.

$$s_2 = -0.2(24.8 - 20) = -0.96\ ^\circ\text{C/min}$$

> The rate stays negative because the trial temperature remains above 20 °C.

[原页截图](assets/c11/slides/slide-052.jpg)

---

## Slide 53 · Solution: the last two cooling slopes

Return to 26 °C for each trial. The second middle trial uses $s_2$. The endpoint trial uses $s_3$.

| Stage | Time (min) | Trial temperature (°C) | Rate (°C/min) |
|---:|---:|---|---|
| 1 | 0 | 26 | −1.2 |
| 2 | 1 | $26 + 1(-1.2) = 24.8$ | −0.96 |
| **3** | **1** | $26 + 1(-0.96) = 25.04$ | $-0.2(5.04) = -1.008$ |
| **4** | **2** | $26 + 2(-1.008) = 23.984$ | $-0.2(3.984) = -0.7968$ |

The temperature 23.984 °C lets us evaluate the final rate. To find the accepted temperature we still need all four slopes.

> The two midpoint trials occur at minute 1 but use different temperatures.

[原页截图](assets/c11/slides/slide-053.jpg)

---

## Slide 54 · Solution: the block temperature at minute 2

Weighted sum $= -1.2 + 2(-0.96) + 2(-1.008) - 0.7968 = -5.9328$ °C/min.

The estimated change is $(2/6)(-5.9328) = -1.9776$ °C. Add the change to 26 °C.

Absolute error $\approx 24.0224 - 24.02192 = 0.00048$ °C. To continue, start the next step at minute 2 with 24.0224 °C.

$$T_1 = 26 - 1.9776 = 24.0224\ ^\circ\text{C}$$

> For the next step, calculate a fresh starting slope at the accepted temperature.

[原页截图](assets/c11/slides/slide-054.jpg)

---

## Slide 55 · What if we can afford only four rate evaluations?

One evaluation means calculating $f$ once. To compare the methods with the same number of evaluations, give each method four calls to the rate formula.

| Method | Rates per step | Steps | $h$ (min) | Total rates |
|---|---:|---:|---:|---|
| Euler | 1 | 4 | 1 | $1 \times 4 = 4$ |
| Modified Euler | 2 | 2 | 2 | $2 \times 2 = 4$ |
| RK4 | 4 | 1 | 4 | $4 \times 1 = 4$ |

All methods start at 26 °C and must reach minute 4. The number of steps determines the step size.

> We already know the Euler and modified Euler results. Now take one four-minute RK4 step.

[原页截图](assets/c11/slides/slide-055.jpg)

---

## Slide 56 · RK4: cover four minutes in one step

Start again at 26 °C. Here $h = 4$ min and $h/2 = 2$ min. Use $-0.2(T - 20)$ at each trial temperature.

| Stage | Time (min) | Trial temperature (°C) | Slope (°C/min) |
|---:|---:|---|---|
| 1 | 0 | 26 | −1.2 |
| 2 | 2 | $26 + 2(-1.2) = 23.6$ | −0.72 |
| 3 | 2 | $26 + 2(-0.72) = 24.56$ | −0.912 |
| 4 | 4 | $26 + 4(-0.912) = 22.352$ | −0.4704 |

The weighted sum is $-1.2 + 2(-0.72) + 2(-0.912) - 0.4704 = -4.9344$. Hence $T_1 = 26 + (4/6)(-4.9344) = 22.7104$ °C.

> Here $T_1$ estimates the temperature at minute 4 because one step lasts four minutes.

[原页截图](assets/c11/slides/slide-056.jpg)

---

## Slide 57 · Can the technician start after four minutes?

The test requires at most 22.60 °C. The model gives 22.69597 °C at minute 4. Each method below used four rate evaluations.

| Method | Estimate (°C) | Absolute error (°C) | Decision |
|---|---:|---:|---|
| Euler | 22.1600 | 0.53597 | Start |
| Modified Euler | 22.7744 | 0.07843 | Wait |
| **RK4** | **22.7104** | **0.01443** | **Wait** |

Euler would start too early. Both Runge–Kutta estimates support waiting. $RK4$ has the smallest error in this comparison.

> Wait. A small temperature error matters when the prediction is near the test limit.

[原页截图](assets/c11/slides/slide-057.jpg)

---

## Slide 58 · What if we do not know the exact answer?

Repeat the calculation with a smaller $h$ and compare values at the same final time. This is called step refinement.

| RK4 step $h$ | Steps to minute 4 | Temperature (°C) | Absolute change (°C) |
|---|---:|---:|---:|
| 4 min | 1 | 22.71040000 | First run |
| 2 min | 2 | 22.69661696 | 0.01378304 |
| 1 min | 4 | 22.69600777 | 0.00060919 |

For $RK4$, the difference between the last two estimates is about 0.00061 °C. Both estimates remain above the test limit of 22.60 °C.

> Agreement after refinement is useful evidence. The difference is not a guaranteed error bound.

[原页截图](assets/c11/slides/slide-058.jpg)

---

## Slide 59 · What does fourth-order accuracy mean?

Here $p$ denotes the accuracy order. For a smooth problem and small $h$, the final error typically scales with $h$ raised to the power $p$.

Halving $h$ therefore reduces the leading error by a factor of about 2 raised to power $p$. Compare estimates at the same final time.

| Method | Order $p$ | Effect of halving h on final error |
|---|---:|---|
| Euler | 1 | About 1/2 of the previous error |
| Modified Euler | 2 | About 1/4 of the previous error |
| Classical RK4 | 4 | About 1/16 of the previous error |

> These factors describe a trend as $h$ decreases. They need not hold for a single large step.

[原页截图](assets/c11/slides/slide-059.jpg)

---

## Slide 60 · In class: how much water is in the tank?

A tank initially holds 20 litres. Water enters at 6 litres per minute. A pump removes 10% of the current volume per minute. Let $V(t)$ be the volume in litres at time $t$ in minutes.

1. Write the rate of change as inflow minus outflow. State the initial condition.
2. Estimate $V(4)$ with two Euler steps of 2 minutes each. Then use one modified Euler step of 4 minutes.
3. Which estimate is closer to the reference value 33.1872 litres?

$$\text{Initial volume: } 20\text{ L} \qquad \text{Inflow: } 6\text{ L/min} \qquad \text{Outflow: } 0.1V\text{ L/min}$$

> You have four minutes. The amount leaving per minute changes as the tank fills.

[原页截图](assets/c11/slides/slide-060.jpg)

---

## Slide 61 · Tank solution: write the model and use Euler

The tank gains 6 L/min and loses $0.1V$ L/min. Therefore $V' = 6 - 0.1V$, with $V(0) = 20$.

Initially the net rate is $6 - 0.1(20) = 4$ L/min.

| Time (min) | Start (L) | Rate (L/min) | End volume (L) |
|---|---:|---|---|
| 0 to 2 | 20 | $6 - 0.1(20) = 4$ | $20 + 2(4) = 28$ |
| 2 to 4 | 28 | $6 - 0.1(28) = 3.2$ | $28 + 2(3.2) = 34.4$ |

At minute 4, the Euler estimate is 34.4 L. Its absolute error is about $34.4 - 33.1872 = 1.2128$ L.

> The second rate is smaller because the pump removes more water as the tank fills.

[原页截图](assets/c11/slides/slide-061.jpg)

---

## Slide 62 · Tank solution: use two slopes in one step

Restart at 20 L. With $h = 4$ min the first slope is $s_1 = 6 - 0.1(20) = 4$ L/min.

Predict $p = 20 + 4(4) = 36$ L. The second slope is $s_2 = 6 - 0.1(36) = 2.4$ L/min.

Correct the estimate: $20 + 4(4 + 2.4)/2 = 20 + 12.8 = 32.8$ L.

The absolute error is about $33.1872 - 32.8 = 0.3872$ L. Both calculations used two rate evaluations.

> Modified Euler gives the closer estimate here: 0.3872 L of error compared with 1.2128 L.

[原页截图](assets/c11/slides/slide-062.jpg)

---

## Slide 63 · Which method would you choose?

First identify the rate, starting value, time units and target. Then choose a step size that reaches the target and a method suited to the accuracy you need.

| Method | Rate samples per step | A useful reason to choose it |
|---|---|---|
| Euler | One at the start | A quick estimate or a sign check |
| Modified Euler | Start and predicted end | A correction with little extra work |
| RK4 | Start, two middle, end | High accuracy on a smooth problem |

After calculating, check the sign and size of the change. Repeat with a smaller $h$ if the result affects a close decision.

> For the final review, be ready to explain which time and which trial value produced each slope.

[原页截图](assets/c11/slides/slide-063.jpg)

---

## Slide 64 · Key references

- Burden, R. L., Faires, J. D., and Burden, A. M. Numerical Analysis. 9th or 10th Ed. Cengage Learning.
- Sauer, T. Numerical Analysis. 2nd or 3rd Ed. Pearson.
- Chapra, S. C. Applied Numerical Methods with MATLAB for Engineers and Scientists. McGraw-Hill.
- Chapra, S. C., and Canale, R. P. Numerical Methods for Engineers. McGraw-Hill.
- Atkinson, K. E. An Introduction to Numerical Analysis. Wiley.
- Quarteroni, A., Sacco, R., and Saleri, F. Numerical Mathematics. Springer.
- Trefethen, L. N., and Bau, D. Numerical Linear Algebra. SIAM.

[原页截图](assets/c11/slides/slide-064.jpg)

---

## Slide 65 · Thanks for listening!

**Thanks for listening!**

**Q&A**

The class is over… but the numerical work continues — in your homework!

[原页截图](assets/c11/slides/slide-065.jpg)

---

## Slide 66 · Today’s homework

**① Homework 1: one problem, three methods**

Given $y' = t + y$ and $y(0) = 1$, estimate $y(0.2)$ using $h = 0.2$.

1. Perform one step each of Euler, modified Euler and classical $RK4$. Show the time, trial value and slope at every stage.
2. The exact solution is $y(t) = 2\exp(t) - t - 1$. Calculate the absolute error of each estimate. Keep at least eight significant digits during calculations.
3. Which method uses the fewest rate evaluations while keeping the absolute error below 0.001?

[原页截图](assets/c11/slides/slide-066.jpg)

---

## Slide 67 · Exam rules and answer order

**Calculator**

Bring your own scientific calculator and do not share it. Set it to radian mode for trigonometric calculations.

**Exam materials**

Use only the paper provided. Bringing a phone, personal notes or your own paper into the exam counts as cheating.

**Question order**

Answer every question. We recommend working in numerical order, but you may start with any question.

**Page labels**

At the top of each page, write the question and part number, e.g., Question 3(b). Label each new answer on the same page.

> Write 1 and 7 distinctly. Make decimal points and minus signs easy to see.

[原页截图](assets/c11/slides/slide-067.jpg)

---

## Slide 68 · Show your calculations for full credit

A circle has an exact radius of 3 cm. Find its area to eight significant digits.

| Step | What to write |
|---|---|
| Formula | $A = \pi r^2$ |
| Substitution | $A = \pi \times (3\ \text{cm})^2$ |
| **Final answer** | **$A \approx 28.274334\ \text{cm}^2$** |

Show each substitution and intermediate result. Keep full precision until the last step. Report the final value as a decimal with units, even if you have already given an exact fraction.

> Without calculations, you earn no credit. A missing or incorrectly rounded result costs marks.

[原页截图](assets/c11/slides/slide-068.jpg)

---

## Slide 69 · How to count eight significant digits

Follow the precision specified in each question. If none is given, use the exam’s general rule placed at the top of the exam paper.

Start at the first nonzero digit. Count every digit from there, including zeros. Ignore the decimal point.

| Calculator value | First eight digits | 9th digit | Reported value |
|---|---|---:|---|
| 28.274333882… | 2 8 2 7 4 3 3 3 | 8 | **28.274334** |
| 0.00407268139 | 4 0 7 2 6 8 1 3 | 9 | **0.0040726814** |
| 120.4500032 | 1 2 0 4 5 0 0 0 | 3 | **120.45000** |

For eight significant digits, round up if the ninth digit is 5 or greater.

> If the question asks for three decimal places, the same area is 28.274 cm².

[原页截图](assets/c11/slides/slide-069.jpg)

