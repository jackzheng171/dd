# 数值分析 I（Numerical Analysis I）课件 · Markdown 版

本目录由 `D:\Desktop\上课\数值分析\` 中的 14 份英文课件 PDF 转写而成：每一讲一个 Markdown 文件，`Slide N` 与 PDF 第 N 页一一对应。共 **878 张幻灯片**（最新版 669 张 + 旧版本 209 张）。

- 原文为英文，转写保留英文原文，未翻译、未改写；
- 公式使用 LaTeX（`$...$` / `$$...$$`），建议用 Typora、Obsidian 或支持 MathJax/KaTeX 的 Markdown 阅读器查看；
- 每张幻灯片末尾都有「原页截图」链接（`assets/<cid>/slides/slide-NNN.jpg`；旧版本文件中的相对链接为 `../assets/...`），可对照原版版面；
- 重要图表存放在 `assets/<cid>/figures/` 并在对应 slide 内嵌；
- 每页重复的页眉页脚、校徽、页码、单元标签等版式装饰已省略。

## 讲次总览（最新版）

| 讲次 | 单元 | 主题 | 幻灯片 | Markdown |
|---:|---|---|---:|---|
| 1 | 1/8 | Numerical Foundations（数值基础） | 53 | [Class 01 — Numerical Foundations](<Class 01 - Numerical Foundations.md>) |
| 2 | 1/8 | Numerical Foundations（续） | 64 | [Class 02 — Numerical Foundations (cont.)](<Class 02 - Numerical Foundations (cont.).md>) |
| 3 | 2/8 | Nonlinear Equations（非线性方程） | 81 | [Class 03 — Nonlinear Equations](<Class 03 - Nonlinear Equations.md>) |
| 4 | 2/8 | Nonlinear Equations（续） | 71 | [Class 04 — Nonlinear Equations (cont.)](<Class 04 - Nonlinear Equations (cont.).md>) |
| 5 | 3/8 | Numerical Interpolation（数值插值） | 75 | [Class 05 — Numerical Interpolation](<Class 05 - Numerical Interpolation.md>) |
| 6 | 3/8 | Numerical Interpolation（续） | 64 | [Class 06 — Numerical Interpolation (cont.)](<Class 06 - Numerical Interpolation (cont.).md>) |
| 7 | 4/8 | Least-Squares Approximation（最小二乘逼近） | 72 | [Class 07 — Least-Squares Approximation](<Class 07 - Least-Squares Approximation.md>) |
| 8 | 5/8 | Computational Data Fitting（计算机数据拟合） | — | **缺失**：文件夹中没有这一讲的 PDF |
| 9 | 6/8 | Differentiation and Integration（数值微分与积分） | 72 | [Class 09 — Differentiation and Integration](<Class 09 - Differentiation and Integration.md>) |
| 10 | 7/8 | Linear Systems（线性方程组） | 48 | [Class 10 — Linear Systems](<Class 10 - Linear Systems.md>) |
| 11 | 8/8 | Numerical ODEs（常微分方程数值解） | 69 | [Class 11 — Numerical ODEs](<Class 11 - Numerical ODEs.md>) |

> 注：第 5 讲目录中的单元编号存在历史修订差异（旧版 R1 误标为 2/8）。上面的「单元」取自最新修订版；第 9 讲开头提到 “A brief review of Class 8”，但该文件夹中没有 Class 8 的 PDF，因此没有第 8 讲 Markdown。

## 旧版本（历史修订）

文件夹中有 4 讲存在多个修订版；下表列出旧版的完整转写，统一放在 `旧版本/` 目录，便于对照：

| 讲次 | 修订 | 幻灯片 | Markdown | 说明 |
|---:|---|---:|---|---|
| 3 | R1 | 76 | [Class 03 — Nonlinear Equations (R1)](<旧版本/Class 03 - Nonlinear Equations (R1).md>) | 旧版；R2（最新）为 81 页 |
| 4 | S1 | 40 | [Class 04 — Nonlinear Equations (S1)](<旧版本/Class 04 - Nonlinear Equations (S1).md>) | 与 R1 前 40 页一致（只到 Newton 部分） |
| 5 | R1 | 39 | [Class 05 — Numerical Interpolation (R1)](<旧版本/Class 05 - Numerical Interpolation (R1).md>) | 旧版：只到 Lagrange 部分，且单元标签误标成 2/8 |
| 7 | R1 Part 1 | 54 | [Class 07 — Least-Squares Approximation (R1 Part 1)](<旧版本/Class 07 - Least-Squares Approximation (R1 Part 1).md>) | 旧版：没有二次拟合等内容 |

所以本目录共 **10 个最新版 + 4 个旧版 = 14 个 Markdown 文件**，与 14 个源 PDF 一一对应。

## 目录结构

```
课件md版本/
├── README.md
├── Class 01 - Numerical Foundations.md      ← 最新版
├── …
├── Class 11 - Numerical ODEs.md
├── 旧版本/                                   ← 4 份历史修订
└── assets/
    ├── c01/
    │   ├── slides/slide-001.jpg …            ← 逐页原页截图（1280×720）
    │   └── figures/fig-pNNN-XX.png           ← 从幻灯片中裁出的图表
    ├── c02/ …
    └── …
```

`assets/` 中 cid 与讲次的对应：c01=第1讲，c02=第2讲，c03r2=第3讲(R2)，c04r1=第4讲(R1)，c05r3=第5讲(R3)，c06=第6讲，c07r2=第7讲(R2)，c09=第9讲，c10=第10讲，c11=第11讲；c03r1、c04s1、c05r1、c07r1 为旧版本。

## 转换说明

- 以 PDF 的文本层和版面信息为基础，并逐页对照渲染截图校对；
- 公式按原意还原为 LaTeX：分式、上下标、根号、矩阵等；
- 文本提取的伪字符/错位已修复（如括号丢失、上下标错位）；无法完全确定处保留可读的等价写法；
- 表格转成 Markdown 表格；
- 每页「原页截图」可用于核对原版；如发现转写与截图不一致，请以原 PDF 截图为准。

