---
title: "Class 3 — Nonlinear Equations · Homework"
class: 3
source: "过往作业.docx"
screenshots: ["image05.png", "image06.png"]
---

# Numerical Analysis I · Class 3 — Nonlinear Equations · Homework

> **Class 3 作业**（原 docx 第 5–6 张截图：image05.png – image06.png）
> 原始截图：`assets/class03/image05.png` – `image06.png`

## 目录

| # | 题目 | 原图 |
|---:|---|---|
| 1 | A certified bisection result | [image05.png](assets/class03/image05.png) |
| 2 | A justified fixed-point iteration | [image06.png](assets/class03/image06.png) |

---

## Homework 1 · A certified bisection result

**① a certified bisection result**

Use $f(x) = x^3 + x - 1$ on $[0, 1]$.

Show that exactly one root lies in the interval.

Calculate the first four midpoints and retained intervals.

Find the count that guarantees absolute error $< 10^{-4}$.

State the error bound for your fourth midpoint.

> **Submit a clear calculation table and your stopping argument.**

[原图：image05.png](assets/class03/image05.png)

---

## Homework 2 · A justified fixed-point iteration

**② a justified fixed-point iteration**

Solve $x = e^{-x}$ on $[0.49, 0.7]$, starting from $x_0 = 0.5$.

Show that $g$ maps this interval into itself.

Verify that $q = 0.62$ is a valid derivative bound.

Calculate four updates and estimate $e_4$ using the latest step.

Continue until the a posteriori bound is below $0.001$.

> **Keep full precision during iteration. Round only the table display.**

[原图：image06.png](assets/class03/image06.png)
