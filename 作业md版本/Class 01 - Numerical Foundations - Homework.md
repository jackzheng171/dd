---
title: "Class 1 — Numerical Foundations · Homework"
class: 1
source: "过往作业.docx"
screenshots: ["image01.png", "image02.png", "image03.png"]
---

# Numerical Analysis I · Class 1 — Numerical Foundations · Homework

> **Class 1 作业**（原 docx 第 1–3 张截图）
> 原截图未印 Class 编号，本文件按用户说明补标为 **Class 1**。
> 原始截图：`assets/class01/image01.png` – `image03.png`

## 目录

| # | 题目 | 原图 |
|---:|---|---|
| 1 | Taylor polynomial for sin(x) | [image01.png](assets/class01/image01.png) |
| 2 | Expense error table | [image02.png](assets/class01/image02.png) |
| 3 | Floating-point MATLAB output | [image03.png](assets/class01/image03.png) |

---

## Homework 1 · Taylor polynomial for sin(x)

**①** Using Taylor’s polynomial for: $\sin(x) \approx x - \frac{x^3}{6}$

1. Approximate $\sin(0.2)$.
2. Compare it with 0.1986693308.
3. Calculate the absolute error.
4. Identify the source of the error.

> **Show all calculation steps**

[原图：image01.png](assets/class01/image01.png)

---

## Homework 2 · Expense error table

**②** A new student estimated several expenses before checking the actual prices. Complete the table.

| Expense | Estimated price $p^*$ | Actual price $p$ | Absolute error | Relative error | Percentage error |
|---|---|---|---|---|---|
| Metro trip | ¥5 | ¥2 | | | |
| Lunch | ¥30 | ¥14 | | | |
| SIM package | ¥30 | ¥60 | | | |
| Rice cooker | ¥140 | ¥120 | | | |

**Find:** 1. Absolute error; 2. Relative error; 3. Percentage error; 4. Largest error

[原图：image02.png](assets/class01/image02.png)

---

## Homework 3 · Floating-point MATLAB output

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

[原图：image03.png](assets/class01/image03.png)
