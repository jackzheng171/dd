---
title: "Class 5 — Numerical Interpolation · Homework"
class: 5
source: "过往作业.docx"
screenshots: ["image09.png", "image10.png", "image11.png"]
---

# Numerical Analysis I · Class 5 — Numerical Interpolation · Homework

> **Class 5 作业**（原 docx 第 9–11 张截图：image09.png – image11.png）
> 原始截图：`assets/class05/image09.png` – `image11.png`

## 目录

| # | 题目 | 原图 |
|---:|---|---|
| 1 | A calibration polynomial | [image09.png](assets/class05/image09.png) |
| 2 | An error certificate | [image10.png](assets/class05/image10.png) |
| 3 | Adding a point and interpreting data | [image11.png](assets/class05/image11.png) |

---

## Homework 1 · A calibration polynomial

**① Homework 1: a calibration polynomial**

Illustrative calibration data: $(V, T) = (0, 10), (1, 15), (2, 24)$, with $V$ in volts and $T$ in °C.

1. Construct the quadratic using Lagrange form.
2. Reconstruct it using a divided-difference table.
3. Estimate $T$ at $V = 1.5$ and verify all three node values.

> **Show the calculation steps. No programming is required.**

[原图：image09.png](assets/class05/image09.png)

---

## Homework 2 · An error certificate

**② Homework 2: an error certificate**

Use $f(x) = \sqrt{x}$ with the exact points $(1,1)$ and $(4,2)$. Target: $x = 2.25$.

1. Find $P_1(2.25)$. Calculate the actual error using $\sqrt{2.25} = 1.5$.
2. Given $|f''(x)| \le 1/4$ on $[1,4]$, calculate the linear error bound.
3. Compare both values with tolerance $0.1$. Explain what the bound can certify.
4. Would an error bound above $0.1$ prove that the actual error exceeds $0.1$?

> **Show the substitutions. Explain the difference between actual error and an upper bound.**

[原图：image10.png](assets/class05/image10.png)

---

## Homework 3 · Adding a point and interpreting data

**③ Homework 3: adding a point and interpreting data**

Add $(3, 37)$ to Homework 1. Extend the divided-difference table.

Does the polynomial need a nonzero cubic correction? Explain.

At $V = 1.5$, calculate the three quadratic Lagrange weights.

If every original temperature has error at most $0.1^\circ\mathrm{C}$, bound the change in the quadratic estimate.

> **Report the data-error bound separately from any interpolation error.**

[原图：image11.png](assets/class05/image11.png)
