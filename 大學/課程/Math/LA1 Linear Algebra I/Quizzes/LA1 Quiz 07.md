---
course: [LA1]
semester: "115-1"
chapter: ["4.2"]
tags: [linear-algebra, quiz, determinants]
source:
  - "LA1 Quiz #7 [1134] (115-1), graded scan"
  - "[[LA1 Quiz 07 p1.jpg]]"
created: 2026-12-01
score: "4/5"
up: "[[LA1 Index]]"
format: "math-notes 2.3"
---
> [!abstract] Result: 4/5
> - Q1 Cofactor Expansion: 4/5. The [[Determinant|determinant]] $228$ is right, but it was found by a column operation and an expansion along row 4, not by the [[Cofactor|cofactor]] expansion along the first row that the question asks for.
> - From the homework: worded as FIS Exercises 4.2.5–12, such as [[LA1 HW 4.2 Questions#FIS 4.2.11|FIS 4.2.11]].

> [!note] Notation
> In the attempt, as written beside the matrices: $C_{3} \to C_{3} + 2C_{2}$ adds $2$ times column 2 to column 3, and $R_{1} \to R_{1} + (-R_{2})$ adds $-1$ times row 2 to row 1. Here $R_{i}$ is row $i$, not a row-elementary matrix as in lecture.

## Q1 Cofactor Expansion

> [!question]
> (5 pts.) Evaluate the determinant of the given matrix by cofactor expansion along the first row.
> $$
> A = \begin{bmatrix} 2 & 3 & 4 & 5 \\ 2 & 0 & -2 & 6 \\ 4 & 1 & 0 & 2 \\ 0 & 1 & -2 & 0 \end{bmatrix}
> $$

> [!attempt] My answer: 4/5
> $$
> \begin{aligned}
> \det(A) &= \det\left(\begin{bmatrix} 2 & 3 & 4 & 5 \\ 2 & 0 & -2 & 6 \\ 4 & 1 & 0 & 2 \\ 0 & 1 & -2 & 0 \end{bmatrix}\right) \\
> &= \det\left(\begin{bmatrix} 2 & 3 & 10 & 5 \\ 2 & 0 & -2 & 6 \\ 4 & 1 & 2 & 2 \\ 0 & 1 & 0 & 0 \end{bmatrix}\right) \qquad (C_{3} \to C_{3} + 2C_{2}) \\
> &= 1 \cdot (-1)^{2+4} \cdot \det\left(\begin{bmatrix} 2 & 10 & 5 \\ 2 & -2 & 6 \\ 4 & 2 & 2 \end{bmatrix}\right) \\
> &= \det\left(\begin{bmatrix} 0 & 12 & -1 \\ 2 & -2 & 6 \\ 0 & 6 & -10 \end{bmatrix}\right) \qquad (R_{1} \to R_{1} + (-R_{2}),\ R_{3} \to R_{3} + (-2R_{2})) \\
> &= 2 \cdot (-1)^{2+1} \cdot \det\left(\begin{bmatrix} 12 & -1 \\ 6 & -10 \end{bmatrix}\right) \\
> &= -2 \cdot (-120 + 6) \\
> &= -2 \cdot (-114) \\
> &= 228
> \end{aligned}
> $$
> The grader circled "the first row" in the question and wrote +4 beside it.

> [!failure] Mistake: not expanded along the first row
> Every step is valid and the value $228$ is right: adding $2$ times column 2 to column 3 leaves the determinant unchanged and makes row 4 equal to $(0, 1, 0, 0)$, so the expansion along row 4 has a single term. But the question names the method, cofactor expansion along the first row, and the grader took 1 point for using another one. When a quiz names a method, use it; a faster way can serve as a check on the side.

> [!solution]- Solution
> Row 1 of $A$ is $(2, 3, 4, 5)$, with signs $+, -, +, -$:
> $$
> \begin{aligned}
> \det(A) &= 2 \cdot (-1)^{1+1}\det\begin{bmatrix} 0 & -2 & 6 \\ 1 & 0 & 2 \\ 1 & -2 & 0 \end{bmatrix} + 3 \cdot (-1)^{1+2}\det\begin{bmatrix} 2 & -2 & 6 \\ 4 & 0 & 2 \\ 0 & -2 & 0 \end{bmatrix} \\
> &\quad + 4 \cdot (-1)^{1+3}\det\begin{bmatrix} 2 & 0 & 6 \\ 4 & 1 & 2 \\ 0 & 1 & 0 \end{bmatrix} + 5 \cdot (-1)^{1+4}\det\begin{bmatrix} 2 & 0 & -2 \\ 4 & 1 & 0 \\ 0 & 1 & -2 \end{bmatrix}
> \end{aligned}
> $$
> Each $3 \times 3$ determinant, expanded along its row 1:
> $$
> \begin{aligned}
> \det\begin{bmatrix} 0 & -2 & 6 \\ 1 & 0 & 2 \\ 1 & -2 & 0 \end{bmatrix} &= 0 - (-2)(0 - 2) + 6(-2 - 0) = -4 - 12 = -16 \\
> \det\begin{bmatrix} 2 & -2 & 6 \\ 4 & 0 & 2 \\ 0 & -2 & 0 \end{bmatrix} &= 2(0 + 4) - (-2)(0 - 0) + 6(-8 - 0) = 8 - 48 = -40 \\
> \det\begin{bmatrix} 2 & 0 & 6 \\ 4 & 1 & 2 \\ 0 & 1 & 0 \end{bmatrix} &= 2(0 - 2) - 0 + 6(4 - 0) = -4 + 24 = 20 \\
> \det\begin{bmatrix} 2 & 0 & -2 \\ 4 & 1 & 0 \\ 0 & 1 & -2 \end{bmatrix} &= 2(-2 - 0) - 0 + (-2)(4 - 0) = -4 - 8 = -12
> \end{aligned}
> $$
> $$
> \det(A) = 2(-16) - 3(-40) + 4(20) - 5(-12) = -32 + 120 + 80 + 60 = 228
> $$
>
> \# The $3 \times 3$ matrix of the $(1, j)$-term is $A$ without row 1 and column $j$. The signs $(-1)^{1+j}$ alternate along the row, starting with $+$. The attempt's way (one column operation, then a row with a single nonzero entry) gives the same $228$ and is a good check.
