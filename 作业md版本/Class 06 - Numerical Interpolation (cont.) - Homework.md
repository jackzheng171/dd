---
title: "Class 6 — Numerical Interpolation (cont.) · Homework"
class: 6
source: "过往作业.docx"
screenshots: ["image12.png", "image13.png"]
---

# Numerical Analysis I · Class 6 — Numerical Interpolation (cont.) · Homework

> **Class 6 作业**（原 docx 第 12–13 张截图：image12.png – image13.png）
> 原始截图：`assets/class06/image12.png` – `image13.png`

## 目录

| # | 题目 | 原图 |
|---:|---|---|
| 1 | A Hermite motion profile | [image12.png](assets/class06/image12.png) |
| 2 | Evaluating a natural spline | [image13.png](assets/class06/image13.png) |

---

## Homework 1 · A Hermite motion profile

**① Homework 1: a Hermite motion profile**

A carriage moves from $s(0) = 0\,\mathrm{m}$ to $s(2) = 4\,\mathrm{m}$.

Its endpoint velocities are $s'(0) = s'(2) = 1\,\mathrm{m/s}$.

1. Find the cubic using coefficients or the Hermite basis table.
2. Calculate position and velocity at $t = 1$.
3. Check all four endpoint conditions.
4. Explain why a straight line does not satisfy all the data.

> **Construct the polynomial and retain the physical units.**

[原图：image12.png](assets/class06/image12.png)

---

## Homework 2 · Evaluating a natural spline

**Homework ②: evaluating a natural spline**

Data: $(0, 0), (1, 2), (2, 0)$. Use:

$$R_0(x) = 3x - x^3, \qquad 0 \le x \le 1$$

$$R_1(x) = 2 - 3(x - 1)^2 + (x - 1)^3, \qquad 1 \le x \le 2$$

1. Find $R(0.5)$ and $R(1.5)$.
2. Check the value and both derivatives at $x = 1$.
3. Verify the natural endpoints. Are the endpoint slopes zero?

> **The formulas are supplied. Show how you select and check each piece.**

[原图：image13.png](assets/class06/image13.png)
