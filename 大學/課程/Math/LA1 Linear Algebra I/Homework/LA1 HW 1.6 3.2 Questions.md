---
course: [LA1]
semester: "115-1"
chapter: ["1.6", "3.2"]
tags: [linear-algebra, homework, questions, vector-spaces]
source:
  - "FB §1.6 exercises pp. 99 and 101 and §3.2 exercise p. 203, scanned PDFs"
  - "[[LA1 HW 1.6 3.2 Questions p99.pdf]]"
  - "[[LA1 HW 1.6 3.2 Questions p101.pdf]]"
  - "[[LA1 HW 1.6 3.2 Questions p203.pdf]]"
created: 2026-12-14
solutions: "[[LA1 HW 1.6 3.2 Solutions]]"
up: "[[LA1 Index]]"
format: "math-notes 2.3"
---
> [!info] Coverage
> FB §1.6: 1, 3, 5, 11, 14, 15, 45. FB §3.2: 28. FB is Fraleigh & Beauregard, *Linear Algebra*.

> [!note] Notation
> FB writes vectors in $\mathbb{R}^n$ as rows in brackets, $[x, y]$, in §1.6 and in parentheses, $(1, 2, 3)$, in FB 3.2.28; and the span of vectors as $\operatorname{sp}(\dots)$.

## FB §1.6 Homogeneous Systems, Subspaces, and Bases

### FB 1.6.1
In Exercises 1–10, determine whether the indicated subset is a subspace of the given Euclidean space $\mathbb{R}^n$.

$\{[r, -r] \mid r \in \mathbb{R}\}$ in $\mathbb{R}^2$

### FB 1.6.3
In Exercises 1–10, determine whether the indicated subset is a subspace of the given Euclidean space $\mathbb{R}^n$.

$\{[n, m] \mid n \text{ and } m \text{ are integers}\}$ in $\mathbb{R}^2$

### FB 1.6.5
In Exercises 1–10, determine whether the indicated subset is a subspace of the given Euclidean space $\mathbb{R}^n$.

$\{[x, y, z] \mid x, y, z \in \mathbb{R} \text{ and } z = 3x + 2\}$ in $\mathbb{R}^3$

### FB 1.6.11
Prove that the line $y = mx$ is a subspace of $\mathbb{R}^2$. [HINT: Write the line as $W = \{[x, mx] \mid x \in \mathbb{R}\}$.]

### FB 1.6.14
Prove that every subspace of $\mathbb{R}^n$ contains the zero vector.

### FB 1.6.15
Is the zero vector a basis for the subspace $\{\mathbf{0}\}$ of $\mathbb{R}^n$? Why or why not?

### FB 1.6.45
Let $\mathbf{v}_1$ and $\mathbf{v}_2$ be vectors in $\mathbb{R}^n$. Prove the following set equalities by showing that each of the spans is contained in the other.
- a. $\operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2) = \operatorname{sp}(\mathbf{v}_1, 2\mathbf{v}_1 + \mathbf{v}_2)$
- b. $\operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2) = \operatorname{sp}(\mathbf{v}_1 + \mathbf{v}_2, \mathbf{v}_1 - \mathbf{v}_2)$

## FB §3.2 Basic Concepts of Vector Spaces

### FB 3.2.28
Let $W_1 = \operatorname{sp}((1, 2, 3), (2, 1, 1))$ and $W_2 = \operatorname{sp}((1, 0, 1), (3, 0, -1))$ in $\mathbb{R}^3$. Find a set of generating vectors for $W_1 \cap W_2$.
