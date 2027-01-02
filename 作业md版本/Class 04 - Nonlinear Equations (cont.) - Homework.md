---
title: "Class 4 — Nonlinear Equations (cont.) · Homework"
class: 4
source: "过往作业.docx"
screenshots: ["image07.png", "image08.png"]
---

# Numerical Analysis I · Class 4 — Nonlinear Equations (cont.) · Homework

> **Class 4 作业**（原 docx 第 7–8 张截图：image07.png – image08.png）
> 原始截图：`assets/class04/image07.png` – `image08.png`

## 目录

| # | 题目 | 原图 |
|---:|---|---|
| 1 | Newton with an exponential | [image07.png](assets/class04/image07.png) |
| 2 | Secant and method comparison | [image08.png](assets/class04/image08.png) |

---

## Homework 1 · Newton with an exponential

**① Homework 1: Newton with an exponential**

Solve $f(x) = e^{-x} - x = 0$, starting with $x_0 = 0.5$.

Derive Newton’s update and calculate three updates.

Make a table of $n$, $x_n$ and $|f(x_n)|$. Use unrounded values internally.

On $[0, 1]$, justify uniqueness and bound $|x_3 - r|$ using the residual.

> **Keep extra digits during iteration. No programming is required.**

[原图：image07.png](assets/class04/image07.png)

---

## Homework 2 · Secant and method comparison

**② Secant and method comparison**

For $f(x) = x^3 + x - 1$, use secant with $x_0 = 0$ and $x_1 = 1$.

Calculate $x_2, x_3, x_4$ and $x_5$, and tabulate their residuals.

Use Newton from $x_0 = 0.5$ for three updates on the same equation.

Compare accuracy and evaluation counts. Explain why order alone is insufficient.

> **Count two initial $f$ evaluations for secant, then one new $f$ value per update.**

[原图：image08.png](assets/class04/image08.png)
