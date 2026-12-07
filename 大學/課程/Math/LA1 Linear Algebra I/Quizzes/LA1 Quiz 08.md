---
course: [LA1]
semester: "115-1"
chapter: ["4.2"]
tags: [linear-algebra, quiz, determinants]
source:
  - "LA1 Quiz #8 [1134] (115-1), graded scan"
  - "[[LA1 Quiz 08 p1.jpg]]"
created: 2026-12-01
score: "10/10"
up: "[[LA1 Index]]"
format: "math-notes 2.3"
---
> [!abstract] Result: 10/10
> - Q1 True or False: 5/5. Properties of the [[Determinant|determinant]].
> - Q2 Singular Matrix: 5/5. A matrix is singular exactly when its determinant is $0$; $\lambda = -1, 2, 3$.
> - From the homework: Q1 is [[LA1 HW 4.2(2) Questions#FB 4.2.21|FB 4.2.21]] f, i, h, d, a; Q2 is worded as FB Exercises 4.2.26–29, such as [[LA1 HW 4.2(2) Questions#FB 4.2.29|FB 4.2.29]].

## Q1 True or False

> [!question]
> (5 pts.) Make each of the following True or False.
> - (a) For every square matrix $A$, we have $\det(AA^{T})=\det(A^{T}A)=[\det(A)]^{2}$.
> - (b) If $\det(A)=2$ and $\det(B)=3$, then $\det(A+B)=5$.
> - (c) The determinant of an elementary matrix is nonzero.
> - (d) If a matrix $A$ is multiplied by a scalar $c$, the determinant of the resulting matrix is $c \cdot \det(A)$.
> - (e) The determinant $\det(A)$ is defined for any matrix.

> [!attempt] My answer: 5/5
> - (a) T
> - (b) F
> - (c) T
> - (d) F
> - (e) F

> [!solution]- Solution
> - (a) **T.** $\det(AA^{T}) = \det(A)\det(A^{T}) = \det(A)\det(A) = [\det(A)]^{2}$, and in the same way $\det(A^{T}A) = \det(A^{T})\det(A) = [\det(A)]^{2}$.
> - (b) **F.** $A = \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$, $B = \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix}$: $\det(A + B) = \det\begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix} = 10 \ne 5$.
> - (c) **T.** An [[Elementary Matrix|elementary matrix]] is $I$ after one row operation, so its determinant is $-1$ (two rows interchanged), $s \ne 0$ (a row multiplied by $s$), or $1$ (a multiple of a row added to another row): never $0$.
> - (d) **F.** $A = I_{2}$, $c = 2$: $\det(2I_{2}) = \det\begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix} = 4 \ne 2 = 2\det(I_{2})$.
> - (e) **F.** Only square matrices have a determinant; $\begin{bmatrix} 1 & 2 \end{bmatrix}$ has none.
>
> \# (d) $cA$ multiplies each of the $n$ rows by $c$, and each row gives its own factor $c$: $\det(cA) = c^{n}\det(A)$ for an $n \times n$ matrix $A$. (b) The determinant splits over a product, $\det(AB) = \det(A)\det(B)$, but not over a sum.

## Q2 Singular Matrix

> [!question]
> (5 pts.) Find the values of $\lambda$ for which the given matrix is singular.
> $$
> A = \begin{bmatrix} 2-\lambda & 0 & 0 \\ 0 & 1-\lambda & 4 \\ 0 & 1 & 1-\lambda \end{bmatrix}
> $$

> [!attempt] My answer: 5/5
> $$
> \begin{aligned}
> &A \text{ is invertible} \iff \det(A) \ne 0 \\
> &\implies A \text{ is singular} \iff \det(A) = 0 \\[6pt]
> &\det(A) = (2-\lambda)(-1)^{2} \cdot [(1-\lambda)(1-\lambda) - 4] = 0 \\
> &\qquad \implies (2-\lambda)(\lambda^{2} - 2\lambda - 3) = 0 \\
> &\qquad \implies -(\lambda-2)(\lambda-3)(\lambda+1) = 0 \\
> &\qquad \implies \lambda = -1, 2, 3
> \end{aligned}
> $$

> [!solution]- Solution
> $$
> \begin{aligned}
> &A \text{ is singular} \iff \det(A) = 0 \\[4pt]
> &\det(A) = (2-\lambda) \cdot (-1)^{1+1}\det\begin{bmatrix} 1-\lambda & 4 \\ 1 & 1-\lambda \end{bmatrix} && \text{(expand along row 1)} \\
> &\hphantom{\det(A)} = (2-\lambda)\left[(1-\lambda)^{2} - 4\right] = (2-\lambda)(\lambda^{2} - 2\lambda - 3) = -(\lambda-2)(\lambda-3)(\lambda+1) \\[4pt]
> &\det(A) = 0 \iff \lambda = -1, 2, 3
> \end{aligned}
> $$
>
> \# Row 1 has only one nonzero entry, so only the $(1, 1)$-term survives. A matrix is [[Invertible Matrix|invertible]] exactly when its determinant is nonzero, so it is singular exactly when the determinant is $0$. Check $\lambda = 3$: rows 2 and 3 become $(0, -2, 4)$ and $(0, 1, -2)$, and row 2 $= -2 \cdot$ row 3, so $\det = 0$.
