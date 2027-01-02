---
title: "Class 10 — Linear Systems"
source_pdf: "Numercial Analysis 1 - Class 10 - R1 - Copy.pdf"
slide_count: 48
unit: "(7/8) Linear Systems"
---

# Numerical Analysis I · Class 10 — Linear Systems

> **来源**：`Numercial Analysis 1 - Class 10 - R1 - Copy.pdf` · 48 张幻灯片
> **单元**：(7/8) Linear Systems
> `Slide N` 对应原 PDF 第 N 页。

## 目录

| Slide | 标题 |
|---:|---|
| 1 | Numerical Analysis I |
| 2 | Table of contents |
| 3 | Learning outcomes |
| 4 | Class 9 review: slope and area |
| 5 | Two heated blocks in a room at 20 °C |
| 6 | The heated-block model |
| 7 | How much heat passes through the link? |
| 8 | One heat balance for each block |
| 9 | How do we read the coefficient matrix? |
| 10 | What does Au = b mean? |
| 11 | Gaussian elimination: remove one unknown |
| 12 | Why do we use a quarter of the first row? |
| 13 | Apply the operation to the entire row |
| 14 | Back substitution: find y, then x |
| 15 | Do the temperatures make physical sense? |
| 16 | A graphical check: where do the lines meet? |
| 17 | Graphing the two equations in Microsoft Math |
| 18 | Worked example: three unknowns |
| 19 | Step 1: eliminate x from the second row |
| 20 | Step 2: eliminate x from the third row |
| 21 | Step 3: choose the next pivot |
| 22 | Step 4: reduce the last row to one unknown |
| 23 | Step 5: solve from the bottom up |
| 24 | Do all three original equations hold? |
| 25 | Partial pivoting: a practical rule |
| 26 | What happens if we keep the small pivot? |
| 27 | What changes if we swap the rows? |
| 28 | Which pair solves the original equations? |
| 29 | In class: can two sensors separate two signals? |
| 30 | A 0.05% change doubles one recovered signal |
| 31 | Can a residual of 0.001 hide a large error? |
| 32 | In class: which storey moves the most? |
| 33 | How do the three floor balances fit together? |
| 34 | We can use the tools in the calculator |
| 35 | Solution: eliminate one displacement at a time |
| 36 | Solution: the first storey exceeds the limit |
| 37 | A second heating test with the same blocks |
| 38 | LU factorization records the elimination |
| 39 | How do we build U? |
| 40 | How do we build L? |
| 41 | Check the factors: does LU give back A? |
| 42 | Why does LU require two substitutions? |
| 43 | First test: forward substitution |
| 44 | First test: back substitution |
| 45 | Second test: reuse L and U |
| 46 | In class: switch off heater B |
| 47 | In class: switch off heater B |
| 48 | Solution: why does block B warm up? |

---

## Slide 1 · Numerical Analysis I

**From Mathematical Theory to Engineering Computation**

Dr. Ahmed Al-Mansour

mansour@buaa.edu.cn | Office: R1(3116)

Hangzhou International Innovation Institute

Beihang University, Hangzhou, 310005, P.R. of China

Numerical Analysis I for Master's degree

Autumn & Winter Semesters, 2026 – 2027

[原页截图](assets/c10/slides/slide-001.jpg)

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

[原页截图](assets/c10/slides/slide-002.jpg)

---

## Slide 3 · Learning outcomes

**Learning outcomes:**

- Turn a practical problem into equations and solve them by Gaussian elimination.
- Save the elimination steps in two matrices, called $L$ and $U$, to solve a second problem faster.
- Use Jacobi and Gauss–Seidel to improve an initial guess, one step at a time.
- Substitute an answer into the original equations and decide if it is accurate enough for the task.

[原页截图](assets/c10/slides/slide-003.jpg)

---

## Slide 4 · Class 9 review: slope and area

These are the velocity readings from our previous class. The time step is one second.

| Time (s) | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Velocity (m/s) | 2 | 5 | 10 | 17 | 26 |

1. Use a central difference to estimate acceleration at $2$ s.
2. Use composite Simpson’s rule to estimate the distance from $0$ to $4$ s.

[原页截图](assets/c10/slides/slide-004.jpg)

---

## Slide 5 · Two heated blocks in a room at 20 °C

Two heaters supply constant power. Once the temperatures stop changing, each heater balances the net heat leaving its block through the room and the link. We measure power in watts ($W$).

Let $x$ and $y$ be the temperature rises of blocks A and B above the room temperature, in °C.

| Block | Heater power | Heat lost to the room for each 1 °C rise |
|---|---:|---:|
| $A$ | 20 W | 3 W |
| $B$ | 2 W | 1 W |

> The link transfers 1 watt for each degree of temperature difference between the blocks.

[原页截图](assets/c10/slides/slide-005.jpg)

---

## Slide 6 · The heated-block model

![Heated-block model: room temperature 20 °C, two blocks, metal link and two heaters](assets/c10/figures/fig-p006-01.png)

*Figure labels: Room temperature: 20 °C. Block A is at $(20 + x)$ °C and Block B is at $(20 + y)$ °C. The metal link transfers 1 W per °C of difference, and heat flows from warmer to cooler. Block A loses 3 W per °C above room; Block B loses 1 W per °C above room. Heater A supplies 20 W and Heater B supplies 2 W.*

[原页截图](assets/c10/slides/slide-006.jpg)

---

## Slide 7 · How much heat passes through the link?

Suppose block $A$ is 5 °C above room temperature and block $B$ is 3 °C above it. The difference is 2 °C, so 2 W flows from $A$ to $B$.

For block $A$, heat leaving through the link is $x - y$ watts.

For block $B$, heat leaving through the same link is $y - x$ watts. In our example, this is $-2$ W: block $B$ receives 2 W.

$$\text{Heat leaving } A:\ 5 - 3 = 2\ \text{W} \qquad \text{Heat leaving } B:\ 3 - 5 = -2\ \text{W}$$

> The link removes heat from one block and supplies exactly that heat to the other.

[原页截图](assets/c10/slides/slide-007.jpg)

---

## Slide 8 · One heat balance for each block

For each block, add the heat lost to the room and the heat leaving through the link. Set this sum equal to the heater power.

| Block | To room (W) | Through link (W) | Power balance |
|---|---:|---:|---:|
| $A$ | $3x$ | $x - y$ | $3x + (x - y) = 20$ |
| $B$ | $y$ | $y - x$ | $y + (y - x) = 2$ |

Collect the $x$ and $y$ terms in each row. For $A$, $3x + x = 4x$. For $B$, $y + y = 2y$.

$$4x - y = 20 \qquad -x + 2y = 2$$

> Both equations describe the same two temperature rises, $x$ and $y$.

[原页截图](assets/c10/slides/slide-008.jpg)

---

## Slide 9 · How do we read the coefficient matrix?

A linear equation sets a sum of multiples of the unknowns equal to a constant. Each multiplier is a coefficient. For example, $-y$ means $-1$ times $y$.

A matrix is a rectangular array of numbers. The middle two columns form the coefficient matrix $A$. The last column gives the known values, called the right-hand side $b$.

| Equation | Coefficient of $x$ | Coefficient of $y$ | Right-hand side |
|---|---:|---:|---:|
| $4x - y = 20$ | 4 | −1 | 20 |
| $-x + 2y = 2$ | −1 | 2 | 2 |

> Each row represents one equation. Keep the unknowns in the same order in every row.

[原页截图](assets/c10/slides/slide-009.jpg)

---

## Slide 10 · What does Au = b mean?

Let $u$ be a column of unknowns, with $x$ above $y$. We call this ordered column a vector. The vector $b$ contains 20 above 2.

To multiply $A$ by $u$, multiply across each row and add. Row 1 gives $4x + (-1)y$ and row 2 gives $(-1)x + 2y$.

Writing $Au = b$ is a short way to write both equations. To solve them, we need to remove *one unknown from one row.*

$$\begin{bmatrix} 4 & -1 \\ -1 & 2 \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 20 \\ 2 \end{bmatrix}$$

> The matrix, the unknown vector and the right-hand side describe the original system.

[原页截图](assets/c10/slides/slide-010.jpg)

---

## Slide 11 · Gaussian elimination: remove one unknown

Start with two rows. We use $R_1$ for the first equation and $R_2$ for the second.

$$R_1:\quad 4x - y = 20 \qquad R_2:\quad -x + 2y = 2$$

If we add a quarter of $R_1$ to $R_2$, the $x$ terms cancel. Keep $R_1$ so we can find $x$ later.

$$-x + (1/4)(4x) = -x + x = 0$$

> Adding a multiple of one equation to another preserves the solution.

[原页截图](assets/c10/slides/slide-011.jpg)

---

## Slide 12 · Why do we use a quarter of the first row?

The pivot is the coefficient we use to eliminate another entry. Here the first pivot is 4.

The multiplier $m$ is the entry we want to remove divided by the pivot: $m = (-1)/4 = -1/4$.

The general instruction is to subtract $m$ times the pivot row. The arrow means “replace the row on the left.”

$$R_2 \leftarrow R_2 - (-1/4)R_1 = R_2 + (1/4)R_1$$

> Subtracting a negative multiple means adding a positive multiple.

[原页截图](assets/c10/slides/slide-012.jpg)

---

## Slide 13 · Apply the operation to the entire row

Divide every entry of the first row by 4, including the 20. Add that result to the original second row.

| Row | $x$ | $y$ | Right-hand side |
|---|---:|---:|---:|
| Original $R_2$ | $-1$ | 2 | 2 |
| $(1/4)R_1$ | 1 | $-1/4$ | 5 |
| New $R_2$ | $-1 + 1 = 0$ | $2 - 1/4 = 7/4$ | $2 + 5 = 7$ |

The new second equation contains only y. Since $2 - 1/4 = 7/4$, we obtain $(7/4)y = 7$.

> Make the same change on both sides of the equation.

[原页截图](assets/c10/slides/slide-013.jpg)

---

## Slide 14 · Back substitution: find y, then x

After elimination, the first row is still $4x - y = 20$. The second row is now $(7/4)y = 7$.

Start with the last row: $y = 7 \div (7/4) = 4$.

Substitute $y = 4$ into the first row: $4x - 4 = 20$, so $4x = 24$ and $x = 6$.

This is back substitution: solve the bottom equation first and work upwards.

> The answers 6 and 4 are temperature rises. Add the room temperature to each.

[原页截图](assets/c10/slides/slide-014.jpg)

---

## Slide 15 · Do the temperatures make physical sense?

Block A reaches $20 + 6 = 26$ °C. Block B reaches $20 + 4 = 24$ °C. Heat flows from the warmer block to the cooler one.

| Block | To room | Through link | Total out | Heater |
|---|---:|---:|---:|---:|
| $A$ | $3(6) = 18$ W | $6 - 4 = 2$ W | 20 W | 20 W |
| $B$ | 4 W | $4 - 6 = -2$ W | 2 W | 2 W |

Together the heaters supply 22 W. The room receives $18 + 4 = 22$ W. The 2 W transferred between blocks cancels.

> Check each original equation and the total heat balance.

[原页截图](assets/c10/slides/slide-015.jpg)

---

## Slide 16 · A graphical check: where do the lines meet?

Write each equation with y on the left.

Row 1: $y = 4x - 20$.

Row 2: $y = 1 + x/2$.

At $x = 6$, both equations give $y = 4$. The intersection is the pair that solves the system.

![Graph of y = 4x − 20 and y = 1 + x/2 intersecting at (6, 4)](assets/c10/figures/fig-p016-01.png)

*Figure: Rise $y$ (°C) versus Rise $x$ (°C); the lines are $y = 4x - 20$ (blue) and $y = 1 + x/2$ (orange), with the Solution marker (green) at $(6, 4)$.*

> A graph helps with two unknowns. Elimination also works when there are three or more.

[原页截图](assets/c10/slides/slide-016.jpg)

---

## Slide 17 · Graphing the two equations in Microsoft Math

![Microsoft Math screenshot with y = 4x − 20 and y = x/2 + 1 entered and their graph displayed](assets/c10/figures/fig-p017-01.png)

*Figure: Microsoft Math window (Untitled - Microsoft Math; Degrees; Real Numbers). The equations $y = 4x - 20$ and $y = x/2 + 1$ are entered, and the Graphing tab shows the two lines and their intersection.*

[原页截图](assets/c10/slides/slide-017.jpg)

---

## Slide 18 · Worked example: three unknowns

Use Gaussian elimination to solve Sauer’s Example 2.1. The first row means $x + 2y - z = 3$.

| Equation | $x$ | $y$ | $z$ | Right-hand side |
|---|---:|---:|---:|---:|
| $R_1$ | 1 | 2 | −1 | 3 |
| $R_2$ | 2 | 1 | −2 | 3 |
| $R_3$ | −3 | 1 | 1 | −6 |

The goal is to remove $x$ from the second and third rows. Then remove $y$ from the third row.

> Read across one row to recover an equation. Read down a column to find its coefficients.

[原页截图](assets/c10/slides/slide-018.jpg)

---

## Slide 19 · Step 1: eliminate x from the second row

The first pivot is 1. To remove the 2 below it, divide 2 by 1. The multiplier is 2, so replace $R_2$ by $R_2 - 2R_1$.

| Equation | $x$ | $y$ | $z$ | Right-hand side |
|---|---:|---:|---:|---:|
| Original $R_2$ | 2 | 1 | −2 | 3 |
| $2R_1$ | 2 | 4 | −2 | 6 |
| New $R_2$ | 0 | −3 | 0 | −3 |

The new equation is $-3y = -3$. The $z$ term has also disappeared because $-2 - (-2) = 0$.

> The zero in the $z$ column happens in this example. Only the first zero was required.

[原页截图](assets/c10/slides/slide-019.jpg)

---

## Slide 20 · Step 2: eliminate x from the third row

The entry below the first pivot is now −3. Its multiplier is $-3/1 = -3$. Subtracting $-3R_1$ means adding $3R_1$.

| Equation | $x$ | $y$ | $z$ | Right-hand side |
|---|---:|---:|---:|---:|
| Original $R_3$ | −3 | 1 | 1 | −6 |
| $3R_1$ | 3 | 6 | −3 | 9 |
| New $R_3$ | 0 | 7 | −2 | 3 |

The new equation is $7y - 2z = 3$. Both lower rows are now free of $x$.

> Keep the original first row for both eliminations in the first column.

[原页截图](assets/c10/slides/slide-020.jpg)

---

## Slide 21 · Step 3: choose the next pivot

Here are all three rows after removing $x$ from the last two equations. The next pivot is −3 in the $y$ column.

| Equation | $x$ | $y$ | $z$ | Right-hand side |
|---|---:|---:|---:|---:|
| $R_1$ | 1 | 2 | −1 | 3 |
| $R_2$ | 0 | −3 | 0 | −3 |
| $R_3$ | 0 | 7 | −2 | 3 |

We want to cancel the 7 below it. The multiplier is $7/(-3) = -7/3$. We therefore replace $R_3$ by $R_3 + (7/3)R_2$.

> The next step uses the updated second row. Its zero in the first column protects our work.

[原页截图](assets/c10/slides/slide-021.jpg)

---

## Slide 22 · Step 4: reduce the last row to one unknown

Multiplying the second row by $7/3$ gives −7 in the $y$ column and −7 on the right. Add this row to $R_3$.

| Equation | $x$ | $y$ | $z$ | Right-hand side |
|---|---:|---:|---:|---:|
| Current $R_3$ | 0 | 7 | −2 | 3 |
| $(7/3)R_2$ | 0 | −7 | 0 | −7 |
| Final $R_3$ | 0 | 0 | −2 | −4 |

The last equation is now $-2z = -4$. The system is upper triangular: every coefficient below the main diagonal is zero.

> The main diagonal runs from the top left to the bottom right of the coefficient matrix.

[原页截图](assets/c10/slides/slide-022.jpg)

---

## Slide 23 · Step 5: solve from the bottom up

The three equations are now $x + 2y - z = 3$, $-3y = -3$ and $-2z = -4$.

Last row: $-2z = -4$ gives $z = 2$.

Middle row: $-3y = -3$ gives $y = 1$.

First row: $x + 2(1) - 2 = 3$ gives $x = 3$.

$$(x, y, z) = (3, 1, 2)$$

> Report the result in the original order: $x$, then $y$, then $z$.

[原页截图](assets/c10/slides/slide-023.jpg)

---

## Slide 24 · Do all three original equations hold?

Substitute $(3, 1, 2)$ into the equations we started with. A correct answer must pass all three checks.

| Original left side | Substitution | Required value |
|---|---|---:|
| $x + 2y - z$ | $3 + 2(1) - 2 = 3$ | 3 |
| $2x + y - 2z$ | $2(3) + 1 - 2(2) = 3$ | 3 |
| $-3x + y + z$ | $-3(3) + 1 + 2 = -6$ | −6 |

We divided by the pivots 1, −3 and −2. What would have happened if one of these had been zero?

> Always check the original equations. A copying error can survive every later step.

[原页截图](assets/c10/slides/slide-024.jpg)

---

## Slide 25 · Partial pivoting: a practical rule

At each step, look down the current column from the pivot position. Choose an entry with the largest absolute value and move its row into place.

For $0.001x + y = 1$ and $2x + y = 3$, the first-column choices are 0.001 and 2. Compare the multipliers below.

| First pivot | Multiplier | Effect on the pivot row |
|---|---:|---|
| 0.001 | $2/0.001 = 2{,}000$ | Multiply by 2,000 |
| 2 after a swap | $0.001/2 = 0.0005$ | Multiply by 0.0005 |

> A smaller multiplier limits the growth of rounding errors in this elimination step.

[原页截图](assets/c10/slides/slide-025.jpg)

---

## Slide 26 · What happens if we keep the small pivot?

Use $0.001x + y = 1$ and $2x + y = 3$. Round every operation to three significant digits. At a tie, round away from zero.

Keep the rows as written. The multiplier is $2/0.001 = 2{,}000$. Subtract 2,000 times the first row from the second.

| Second row | Before rounding | Three significant digits |
|---|---:|---:|
| Coefficient of $y$ | $1 - 2{,}000 = -1{,}999$ | $-2.00 \times 10^{3}$ |
| Right side | $3 - 2{,}000 = -1{,}997$ | $-2.00 \times 10^{3}$ |

$$y = 1.00 \qquad x = (1 - 1.00)/0.001 = 0$$

> Rounding gives $y = 1.00$. Subtracting it from 1 wipes out the difference we need to find $x$.

[原页截图](assets/c10/slides/slide-026.jpg)

---

## Slide 27 · What changes if we swap the rows?

Put $2x + y = 3$ first and $0.001x + y = 1$ second. Keep three significant digits. The new multiplier is $0.001/2 = 0.0005$.

Subtract 0.0005 times the new first row from the new second row. The coefficient of $x$ becomes zero.

| Second row | Before rounding | Three significant digits |
|---|---:|---:|
| Coefficient of $y$ | $1 - 0.000500 = 0.9995$ | 1.00 |
| Right side | $1 - 0.00150 = 0.9985$ | 0.999 |

$$y = 0.999/1.00 = 0.999 \qquad x = (3 - 0.999)/2 \approx 2.00/2 = 1.00$$

> The pivot is now 2. Back substitution no longer divides a tiny difference by 0.001.

[原页截图](assets/c10/slides/slide-027.jpg)

---

## Slide 28 · Which pair solves the original equations?

Return to full calculator precision. For each equation, subtract its calculated left side from its required right side. We call this difference the residual.

Use the original row order: $r_1 = 1 - (0.001x + y)$ and $r_2 = 3 - (2x + y)$.

| First pivot | Computed $(x, y)$ | First residual $r_1$ | Second residual $r_2$ |
|---:|---:|---:|---:|
| 0.001 | $(0, 1.00)$ | $1 - 1 = 0$ | $3 - 1 = 2$ |
| 2 | $(1.00, 0.999)$ | $1 - 1 = 0$ | $3 - 2.999 = 0.001$ |

For comparison, solving without early rounding gives $x \approx 1.00050025$ and $y \approx 0.99899950$.

> With the same precision, swapping rows reduced the largest residual from 2 to 0.001.

[原页截图](assets/c10/slides/slide-028.jpg)

---

## Slide 29 · In class: can two sensors separate two signals?

Two sensors measure different combinations of signals $x$ and $y$. The first measures $x + y$. The second gives $y$ just 0.1% more weight, so it measures $x + 1.001y$.

| Test | First sensor | Second sensor |
|---|---|---|
| A | $x + y = 2$ | $x + 1.001y = 2.001$ |
| B | $x + y = 2$ | $x + 1.001y = 2.002$ |

1. Subtract the first equation from the second to find $y$ in each test. Find $x$ from the first equation.
2. Calculate the percentage changes in the second reading and in each recovered signal.

> Use full precision. Only the second sensor reading changes.

[原页截图](assets/c10/slides/slide-029.jpg)

---

## Slide 30 · A 0.05% change doubles one recovered signal

Subtracting cancels $x$. The coefficient left on $y$ is $1.001 - 1 = 0.001$, so we must divide a small difference between readings by 0.001.

| Test | Subtract the readings | Divide by 0.001 | Recover $x = 2 - y$ |
|---|---|---|---|
| A | $0.001y = 2.001 - 2$ | $y = 1$ | $x = 1$ |
| B | $0.001y = 2.002 - 2$ | $y = 2$ | $x = 0$ |

The second reading increases by $(0.001/2.001) \times 100\% \approx 0.05\%$. The value of $x$ falls from 1 to 0, while $y$ rises from 1 to 2.

> Both signals change by 100% in magnitude, even with accurate arithmetic.

[原页截图](assets/c10/slides/slide-030.jpg)

---

## Slide 31 · Can a residual of 0.001 hide a large error?

Try the old answer $(1, 1)$ in test B. The first residual is zero. The second is $2.002 - 2.001 = 0.001$.

Yet test B gives $(0, 2)$. Each signal is wrong by one whole unit.

On the graph, 1 means a reading of 2.001 and 2 means 2.002. The first reading stays fixed at 2.

![Graph of recovered Signal x and Signal y versus the increase above 2.000](assets/c10/figures/fig-p031-01.png)

*Figure: Recovered value versus increase above 2.000 (thousandths). Signal $x$ (cyan) falls from 2 to 0, Signal $y$ rises from 0 to 2, and the two cross at $(1, 1)$.*

> Pivoting can reduce rounding error. It cannot make two similar sensors more informative.

[原页截图](assets/c10/slides/slide-031.jpg)

---

## Slide 32 · In class: which storey moves the most?

A three-storey frame has a fixed base. A horizontal force of 2 kN acts to the right at each floor.

Let $u_1$, $u_2$ and $u_3$ be the horizontal displacements in mm of the bottom, middle and top floors.

Each storey acts like a spring with stiffness $k = 2$ kN/mm. A relative movement of 1 mm across a storey produces a restoring force of 2 kN.

Find all three displacements. Then check the storey drifts against a limit of 2.5 mm for this exercise. A drift is the difference in displacement between adjacent levels.

$$\text{Drifts from bottom to top:}\qquad u_1 - 0,\qquad u_2 - u_1,\qquad u_3 - u_2$$

> The base stays fixed. The first storey’s drift is the displacement of floor 1.

[原页截图](assets/c10/slides/slide-032.jpg)

---

## Slide 33 · How do the three floor balances fit together?

For each floor, add $k$ times its displacement relative to each connected level. The result must equal the applied load. Use $k = 2$ kN/mm and a fixed base.

| Floor | Force balance (kN) | After collecting terms |
|---:|---|---|
| 1 | $2(u_1 - 0) + 2(u_1 - u_2) = 2$ | $4u_1 - 2u_2 = 2$ |
| 2 | $2(u_2 - u_1) + 2(u_2 - u_3) = 2$ | $-2u_1 + 4u_2 - 2u_3 = 2$ |
| 3 | $2(u_3 - u_2) = 2$ | $-2u_2 + 2u_3 = 2$ |

Write the three rows and use Gaussian elimination. Which entry will you remove first?

> The roof has only one neighbour. Its diagonal coefficient is 2 instead of 4.

[原页截图](assets/c10/slides/slide-033.jpg)

---

## Slide 34 · We can use the tools in the calculator

![Casio fx-991ES PLUS calculator: Mode menu](assets/c10/figures/fig-p034-01.png) ![Casio fx-991ES PLUS calculator: equation type menu](assets/c10/figures/fig-p034-02.png) ![Casio fx-991ES PLUS calculator: 3 × 3 system entry screen](assets/c10/figures/fig-p034-03.png)

*Calculator screens, left to right: the Mode menu (1:COMP, 2:CMPLX, 3:STAT, 4:BASE-N, 5:EQN, 6:MATRIX, 7:TABLE, 8:VECTOR) with MODE SETUP → 5:EQN; the EQN menu offers 1:anX+bnY=Cn, 2:anX+bnY+cnZ=dn, 3:aX²+bX+c=0, 4:aX³+bX²+cX+d=0, and option 2 is selected; finally the 3 × 3 system is entered.*

| Symbol | Value |
|---|---:|
| $x$ | 3 |
| $y$ | 5 |
| $z$ | 6 |

[原页截图](assets/c10/slides/slide-034.jpg)

---

## Slide 35 · Solution: eliminate one displacement at a time

The first pivot is 4. Add half of row 1 to row 2. Its new coefficient of $u_2$ is $4 - 1 = 3$, and its right side is $2 + 1 = 3$.

| Operation | Resulting equation | Back substitution (mm) |
|---|---|---:|
| Keep $R_1$ | $4u_1 - 2u_2 = 2$ | $u_1 = (2 + 2 \times 5)/4 = 3$ |
| $R_2 + R_1/2 \to R_2$ | $3u_2 - 2u_3 = 3$ | $u_2 = (3 + 2 \times 6)/3 = 5$ |
| $R_3 + (2/3)R_2 \to R_3$ | $(2/3)u_3 = 4$ | $u_3 = 4 \times 3/2 = 6$ |

Use the updated row 2 in the last step. Work upward from $(2/3)u_3 = 4$.

> The largest displacement is 6 mm at the roof. Where is the largest drift?

[原页截图](assets/c10/slides/slide-035.jpg)

---

## Slide 36 · Solution: the first storey exceeds the limit

Subtract the displacement of the level below each floor. Compare the magnitude of each difference with 2.5 mm.

| Storey | Floor movement | Storey drift | Limit check |
|---:|---|---|---|
| 1 | 3 mm | $3 - 0 = 3$ mm | Exceeds by 0.5 mm |
| 2 | 5 mm | $5 - 3 = 2$ mm | Within limit |
| 3 | 6 mm | $6 - 5 = 1$ mm | Within limit |

Check the base force: $(2\ \text{kN/mm})(3\ \text{mm}) = 6$ kN. This balances the three applied forces of 2 kN each.

> If the loads change but the springs stay the same, which calculations can we reuse?

[原页截图](assets/c10/slides/slide-036.jpg)

---

## Slide 37 · A second heating test with the same blocks

The room and the link are unchanged. The engineer adjusts the heater powers. Which numbers must we recalculate?

| Test | Heater A | Heater B | Equations |
|---|---:|---:|---|
| Original | 20 W | 2 W | $4x - y = 20$, $-x + 2y = 2$ |
| New | 26 W | 4 W | $4x - y = 26$, $-x + 2y = 4$ |

The coefficients in $4x - y$ and $-x + 2y$ stay fixed. That means we can reuse the multiplier $-1/4$.

> We want to do the elimination once and use it for several heater settings.

[原页截图](assets/c10/slides/slide-037.jpg)

---

## Slide 38 · LU factorization records the elimination

Factorization means writing a matrix as a product. Here we will write $A = LU$ without swapping rows.

$L$ stands for lower triangular. Entries above its main diagonal are zero. We put ones on the diagonal and the elimination multipliers below it.

$U$ stands for upper triangular. It contains the coefficients left after elimination, with zeros below the diagonal.

$$A = LU$$

> For our heater problem, $L$ records the operation and $U$ records the resulting coefficients.

[原页截图](assets/c10/slides/slide-038.jpg)

---

## Slide 39 · How do we build U?

Start with the coefficients of the original equations. Keep the first row, 4 and −1.

The multiplier was $-1/4$. To remove −1, add a quarter of the first row to the second row.

The new entries are $-1 + (1/4)(4) = 0$ and $2 + (1/4)(-1) = 7/4$.

$$A = \begin{bmatrix} 4 & -1 \\ -1 & 2 \end{bmatrix} \;\longrightarrow\; U = \begin{bmatrix} 4 & -1 \\ 0 & 7/4 \end{bmatrix}$$

*$R_2 - mR_1$*

> $U$ holds the coefficients after elimination. The heater powers stay separate.

[原页截图](assets/c10/slides/slide-039.jpg)

---

## Slide 40 · How do we build L?

We eliminated the entry in row 2, column 1. Put the multiplier in that same position in $L$.

The multiplier was $-1/4$. The row operation used addition because we subtracted a negative number.

Put ones on the diagonal and zero above the diagonal. These entries complete $L$.

$$L = \begin{bmatrix} 1 & 0 \\ -1/4 & 1 \end{bmatrix} \qquad U = \begin{bmatrix} 4 & -1 \\ 0 & 7/4 \end{bmatrix}$$

> Store $-1/4$ in $L$ even though the row operation was $R_2 + (1/4)R_1$.

[原页截图](assets/c10/slides/slide-040.jpg)

---

## Slide 41 · Check the factors: does LU give back A?

Multiply each row of $L$ by each column of $U$. For example, the bottom right entry uses the second row of $L$ and the second column of $U$.

| Row of $L$ | Column 1 of U: 4, 0 | Column 2 of U: −1, 7/4 |
|---|---|---|
| $1, 0$ | $1(4) + 0(0) = 4$ | $1(-1) + 0(7/4) = -1$ |
| $-1/4, 1$ | $(-1/4)(4) + 1(0) = -1$ | $(-1/4)(-1) + 1(7/4) = 2$ |

The four results reproduce the original coefficients. The bottom right entry is positive because $(-1/4)(-1) = 1/4$.

> Multiplying $L$ and $U$ should recover $A$ when we have made no row exchanges.

[原页截图](assets/c10/slides/slide-041.jpg)

---

## Slide 42 · Why does LU require two substitutions?

The original problem is $Au = b$. Since $A = LU$, we can write $L(Uu) = b$.

Call the intermediate column $Uu$ by the name $d$. Its two entries are $d_1$ and $d_2$. They are temporary numbers, not the temperatures.

First solve $Ld = b$ from the top down. This is forward substitution. Then solve $Uu = d$ from the bottom up.

$$Au = b \;\longrightarrow\; L(Uu) = b \;\longrightarrow\; Ld = b, \text{ then } Uu = d$$

> The first calculation updates the right-hand side. The second finds the unknowns.

[原页截图](assets/c10/slides/slide-042.jpg)

---

## Slide 43 · First test: forward substitution

Use the original heater powers, 20 W and 2 W. The first row of $L$ gives $d_1 = 20$.

The second row gives $-(1/4)d_1 + d_2 = 2$. Substitute $d_1 = 20$ to get $-5 + d_2 = 2$.

Therefore, $d_2 = 2 + 5 = 7$. These are the same right-hand values we obtained during elimination.

$$\begin{bmatrix} 1 & 0 \\ -1/4 & 1 \end{bmatrix}\begin{bmatrix} d_1 \\ d_2 \end{bmatrix} = \begin{bmatrix} 20 \\ 2 \end{bmatrix}$$

> We now know $d_1 = 20$ and $d_2 = 7$. Next, we use them in the upper triangular system.

[原页截图](assets/c10/slides/slide-043.jpg)

---

## Slide 44 · First test: back substitution

Now solve $Uu = d$. From the bottom row, $(7/4)y = 7$ gives $y = 4$.

From the top row, $4x - y = 20$ gives $x = (20 + 4)/4 = 6$.

The original temperatures were 26 °C and 24 °C. $LU$ gives the same result because it uses the same elimination.

$$\begin{bmatrix} 4 & -1 \\ 0 & 7/4 \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 20 \\ 7 \end{bmatrix}$$

> Keep $L$ and $U$. We will now change the heater powers to 26 W and 4 W.

[原页截图](assets/c10/slides/slide-044.jpg)

---

## Slide 45 · Second test: reuse L and U

New heater powers: 26 W and 4 W. Keep the same two triangular matrices.

Forward substitution: $d_1 = 26$ and $-26/4 + d_2 = 4$, so $d_2 = 4 + 6.5 = 10.5$.

Back substitution: $(7/4)y = 10.5$ gives $y = 6$. Then $4x - 6 = 26$ gives $x = 8$.

Check: $4(8) - 6 = 26$ and $-8 + 2(6) = 4$.

> The blocks now reach 28 °C and 26 °C. Only the two substitution steps were repeated.

[原页截图](assets/c10/slides/slide-045.jpg)

---

## Slide 46 · In class: switch off heater B

Heater A supplies 14 W. Heater B is off. The room remains at 20 °C. Use the same factors shown below.

1. Solve $Ld = b$ with $d_1 = 14$ and $-d_1/4 + d_2 = 0$.
2. Solve $Uu = d$ for the rises $x$ and $y$. Find both temperatures.
3. Predict whether block B stays at room temperature. Explain your answer using the heat flow.

$$L = \begin{bmatrix} ? & ? \\ ? & ? \end{bmatrix} \qquad U = \begin{bmatrix} ? & ? \\ ? & ? \end{bmatrix}$$

> You have three minutes. A heater power of zero is different from a temperature rise of zero.

[原页截图](assets/c10/slides/slide-046.jpg)

---

## Slide 47 · In class: switch off heater B

Heater A supplies 14 W. Heater B is off. The room remains at 20 °C. Use the same factors shown below.

1. Solve $Ld = b$ with $d_1 = 14$ and $-d_1/4 + d_2 = 0$.
2. Solve $Uu = d$ for the rises $x$ and $y$. Find both temperatures.
3. Predict whether block B stays at room temperature. Explain your answer using the heat flow.

$$L = \begin{bmatrix} 1 & 0 \\ -1/4 & 1 \end{bmatrix} \qquad U = \begin{bmatrix} 4 & -1 \\ 0 & 7/4 \end{bmatrix}$$

> You have three minutes. A heater power of zero is different from a temperature rise of zero.

[原页截图](assets/c10/slides/slide-047.jpg)

---

## Slide 48 · Solution: why does block B warm up?

Forward: $d_1 = 14$. From $-14/4 + d_2 = 0$ we obtain $d_2 = 3.5$.

Backward: $(7/4)y = 3.5$ gives $y = 2$. Then $4x - 2 = 14$ gives $x = 4$.

Block A reaches 24 °C and block B reaches 22 °C. The link delivers $4 - 2 = 2$ W to $B$, exactly what $B$ loses to the room.

Check both rows: $4(4) - 2 = 14$ and $-4 + 2(2) = 0$.

> If we had exchanged rows during elimination, we would reorder the heater powers too.

[原页截图](assets/c10/slides/slide-048.jpg)
