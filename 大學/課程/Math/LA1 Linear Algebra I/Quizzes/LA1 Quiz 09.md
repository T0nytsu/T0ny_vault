---
course: [LA1]
semester: "115-1"
chapter: ["4.3"]
tags: [linear-algebra, quiz, determinants, matrix-inverse]
source:
  - "LA1 Quiz #9 [1134] (115-1), graded scan"
  - "[[LA1 Quiz 09 p1.jpg]]"
created: 2026-12-08
score: "5/5"
up: "[[LA1 Index]]"
format: "math-notes 2.3"
---
> [!abstract] Result: 5/5
> - Q1 Inverse by the Adjoint Matrix: 5/5. All nine [[Cofactor|cofactors]], the [[Classical Adjoint|adjoint]], $\det(A) = -17$, and $A^{-1}$ are right.
> - From the homework: the same matrix as [[LA1 HW 4.3 Questions#FB 4.3.17|FB 4.3.17]].

> [!note] Notation
> In the attempt, $\operatorname{cof}(a_{ij})$ is the cofactor of the entry $a_{ij}$, written $a'_{ij}$ in FB: $(-1)^{i+j}\det(A_{ij})$, where $A_{ij}$ is $A$ with row $i$ and column $j$ deleted.

## Q1 Inverse by the Adjoint Matrix

> [!question]
> (5 pts.) Find the inverse of $A = \begin{bmatrix} 3 & 0 & 4 \\ -2 & 1 & 1 \\ 3 & 1 & 2 \end{bmatrix}$ by using the adjoint matrix.

> [!attempt] My answer: 5/5
> $$
> \begin{array}{l@{\qquad}l@{\qquad}l}
> \operatorname{cof}(a_{11}) = 1 & \operatorname{cof}(a_{21}) = 4 & \operatorname{cof}(a_{31}) = -4 \\
> \operatorname{cof}(a_{12}) = 7 & \operatorname{cof}(a_{22}) = -6 & \operatorname{cof}(a_{32}) = -11 \\
> \operatorname{cof}(a_{13}) = -5 & \operatorname{cof}(a_{23}) = -3 & \operatorname{cof}(a_{33}) = 3
> \end{array}
> $$
> $$
> \begin{aligned}
> &\operatorname{adj}(A) = \begin{bmatrix} 1 & 4 & -4 \\ 7 & -6 & -11 \\ -5 & -3 & 3 \end{bmatrix} \\[8pt]
> &\det(A) = 3 \cdot (2-1) + 0 + 4 \cdot (-2-3) = -17 \\[8pt]
> &A^{-1} = \frac{1}{\det(A)}\operatorname{adj}(A) \\
> &\hphantom{A^{-1}} = \frac{1}{17}\begin{bmatrix} -1 & -4 & 4 \\ -7 & 6 & 11 \\ 5 & 3 & -3 \end{bmatrix}
> \end{aligned}
> $$

> [!solution]- Solution
> $\operatorname{cof}(a_{ij}) = (-1)^{i+j}\det(A_{ij})$, listed where each one goes in $\operatorname{adj}(A)$:
> $$
> \begin{array}{l@{\qquad}l@{\qquad}l}
> \operatorname{cof}(a_{11}) = +\begin{vmatrix} 1 & 1 \\ 1 & 2 \end{vmatrix} = 1 & \operatorname{cof}(a_{21}) = -\begin{vmatrix} 0 & 4 \\ 1 & 2 \end{vmatrix} = 4 & \operatorname{cof}(a_{31}) = +\begin{vmatrix} 0 & 4 \\ 1 & 1 \end{vmatrix} = -4 \\[12pt]
> \operatorname{cof}(a_{12}) = -\begin{vmatrix} -2 & 1 \\ 3 & 2 \end{vmatrix} = 7 & \operatorname{cof}(a_{22}) = +\begin{vmatrix} 3 & 4 \\ 3 & 2 \end{vmatrix} = -6 & \operatorname{cof}(a_{32}) = -\begin{vmatrix} 3 & 4 \\ -2 & 1 \end{vmatrix} = -11 \\[12pt]
> \operatorname{cof}(a_{13}) = +\begin{vmatrix} -2 & 1 \\ 3 & 1 \end{vmatrix} = -5 & \operatorname{cof}(a_{23}) = -\begin{vmatrix} 3 & 0 \\ 3 & 1 \end{vmatrix} = -3 & \operatorname{cof}(a_{33}) = +\begin{vmatrix} 3 & 0 \\ -2 & 1 \end{vmatrix} = 3
> \end{array}
> $$
> $$
> \begin{aligned}
> &\operatorname{adj}(A) = \begin{bmatrix} 1 & 4 & -4 \\ 7 & -6 & -11 \\ -5 & -3 & 3 \end{bmatrix} \\[8pt]
> &\det(A) = 3\operatorname{cof}(a_{11}) + 0\operatorname{cof}(a_{12}) + 4\operatorname{cof}(a_{13}) = 3(1) + 0 + 4(-5) = -17 \ne 0 && \text{(row 1)} \\[8pt]
> &A^{-1} = \frac{1}{\det(A)}\operatorname{adj}(A) = -\frac{1}{17}\begin{bmatrix} 1 & 4 & -4 \\ 7 & -6 & -11 \\ -5 & -3 & 3 \end{bmatrix} = \frac{1}{17}\begin{bmatrix} -1 & -4 & 4 \\ -7 & 6 & 11 \\ 5 & 3 & -3 \end{bmatrix}
> \end{aligned}
> $$
>
> \# Listing the cofactors of row $i$ of $A$ down column $i$, as the attempt does, puts each one in its place in $\operatorname{adj}(A)$: the $(i, j)$-entry of $\operatorname{adj}(A)$ is $\operatorname{cof}(a_{ji})$. The cofactors of row 1 also give $\det(A)$, so it costs no extra work.
>
> \# Check, $A\operatorname{adj}(A) = \det(A)\,I = -17I$: row 2 of $A$ times column 2 of $\operatorname{adj}(A)$ is $(-2)(4) + 1(-6) + 1(-3) = -17$, and row 2 times column 1 is $(-2)(1) + 1(7) + 1(-5) = 0$.
