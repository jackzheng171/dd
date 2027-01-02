# Numerical Analysis I · 作业截图 Markdown 版

本目录由 `D:\Desktop\上课\数值分析\过往作业.docx` 中的 **17 张作业截图**转写而成，按讲次分为 **9 个 Markdown 文件**。

- 保留英文原题；仅转录题目，**不含答案**；
- 公式使用 LaTeX（`$...$` / `$$...$$`）；表格为 Markdown 表格；MATLAB 命令为 ` ```matlab ` 代码块；
- 每道题一节 `## Homework N · <标题>`，节末有 `[原图：imageNN.png](assets/classNN/imageNN.png)` 原图链接；
- 原截图已原样复制到 `assets/classNN/`（imageNN 编号 = docx 内嵌图片的原始序号）；
- 原 docx 中夹有一句“期中考试只考到class5”；docx 里**没有 Class 8 和 Class 10 的作业截图**。

## 文件总览

| 讲次 | 主题 | 题目 | 对应截图 | Markdown |
|---:|---|---:|---|---|
| 1 | Numerical Foundations | 3 | image01–image03 | [Class 01 — Homework](<Class 01 - Numerical Foundations - Homework.md>) |
| 2 | Numerical Foundations（续） | 2 | image04 | [Class 02 — Homework](<Class 02 - Numerical Foundations (cont.) - Homework.md>) |
| 3 | Nonlinear Equations | 2 | image05–image06 | [Class 03 — Homework](<Class 03 - Nonlinear Equations - Homework.md>) |
| 4 | Nonlinear Equations（续） | 2 | image07–image08 | [Class 04 — Homework](<Class 04 - Nonlinear Equations (cont.) - Homework.md>) |
| 5 | Numerical Interpolation | 3 | image09–image11 | [Class 05 — Homework](<Class 05 - Numerical Interpolation - Homework.md>) |
| 6 | Numerical Interpolation（续） | 2 | image12–image13 | [Class 06 — Homework](<Class 06 - Numerical Interpolation (cont.) - Homework.md>) |
| 7 | Least-Squares Approximation | 2 | image14–image15 | [Class 07 — Homework](<Class 07 - Least-Squares Approximation - Homework.md>) |
| 9 | Differentiation and Integration | 1 | image16 | [Class 09 — Homework](<Class 09 - Differentiation and Integration - Homework.md>) |
| 11 | Numerical ODEs | 1 | image17 | [Class 11 — Homework](<Class 11 - Numerical ODEs - Homework.md>) |

## 关于 Class 1 的标记

原 docx 的**前三张截图（image01–image03）没有印出 Class 编号**（其余截图左上角可见 `Class 2` … `Class 11`）。按用户说明，这三张归为 **Class 1** 的作业，已在 `Class 01 - Numerical Foundations - Homework.md` 开头明确补标为 **Class 1 作业**，并在此索引表中对应。

## 截图 ↔ 讲次对照

| docx 图片 | 归入讲次 | 题目 |
|---|---:|---|
| image01 | Class 1 | Homework 1 · Taylor polynomial for sin(x) |
| image02 | Class 1 | Homework 2 · Expense error table |
| image03 | Class 1 | Homework 3 · Floating-point MATLAB output |
| image04 | Class 2 | Homework 1 · CANCELLATION；Homework 2 · CONDITIONING |
| image05 | Class 3 | Homework 1 · A certified bisection result |
| image06 | Class 3 | Homework 2 · A justified fixed-point iteration |
| image07 | Class 4 | Homework 1 · Newton with an exponential |
| image08 | Class 4 | Homework 2 · Secant and method comparison |
| image09 | Class 5 | Homework 1 · A calibration polynomial |
| image10 | Class 5 | Homework 2 · An error certificate |
| image11 | Class 5 | Homework 3 · Adding a point and interpreting data |
| image12 | Class 6 | Homework 1 · A Hermite motion profile |
| image13 | Class 6 | Homework 2 · Evaluating a natural spline |
| image14 | Class 7 | Homework 1 · Fit, calculate and check |
| image15 | Class 7 | Homework 2 · Quadratic fitting of sensor data |
| image16 | Class 9 | Homework 1 · Use the method as required for each and check the result |
| image17 | Class 11 | Homework 1 · One problem, three methods |

## 目录结构

```
作业md版本/
├── README.md
├── Class 01 - Numerical Foundations - Homework.md
├── Class 02 - Numerical Foundations (cont.) - Homework.md
├── …                                           （共 9 个讲次的作业 md）
└── assets/
    ├── class01/image01.png … image03.png
    ├── class02/image04.png
    └── …
```

## 转换说明

- 截图逐张对照转写，保留原英文措辞与编号（含原截图中的个别拼写，如 Class 7 第 2 题的 “Fit a fit curve”）；
- 数学公式按原意写成 LaTeX：分式、根号、上下标、积分、导数等；
- 空白的作答表格保持空白，没有补写解答；
- 原始大图在 `assets/`，每节末尾链接可直接打开核对。
