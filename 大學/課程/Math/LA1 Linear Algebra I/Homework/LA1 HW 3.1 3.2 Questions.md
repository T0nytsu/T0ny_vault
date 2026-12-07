---
course: [LA1]
semester: "115-1"
chapter: ["3.1", "3.2"]
tags: [linear-algebra, homework, questions, vector-spaces]
source:
  - "FB §3.1 exercises pp. 189-190 and §3.2 exercises p. 202, scanned PDFs"
  - "[[LA1 HW 3.1 3.2 Questions p189.pdf]]"
  - "[[LA1 HW 3.1 3.2 Questions p190.pdf]]"
  - "[[LA1 HW 3.1 3.2 Questions p202.pdf]]"
created: 2026-12-07
solutions: "[[LA1 HW 3.1 3.2 Solutions]]"
up: "[[LA1 Index]]"
format: "math-notes 2.3"
---
> [!info] Coverage
> FB §3.1: 3, 7, 9, 10, 18, 19, 20, 21, 22, 24. FB §3.2: 7, 8, 9. FB is Fraleigh & Beauregard, *Linear Algebra*.
>
> FB 3.1.19–22 refer to Theorem 3.1 and FB 3.1.7 to Example 7 of §3.1; neither is on these pages. The Solutions note restates what they say.

> [!note] Notation
> FB writes an addition that is not the usual one with a wavy plus sign, here $\mathbin{\tilde{+}}$; vectors in $\mathbb{R}^2$ as $[x, y]$; the set of all $m \times n$ matrices as $M_{m \times n}$ and of all $n \times n$ matrices as $M_n$; and the span of vectors as $\operatorname{sp}(\dots)$. In FB 3.1.10, each $\times$ in the matrix is an entry that may be any scalar.

## FB §3.1 Vector Spaces

### FB 3.1.3
In Exercises 1–8, decide whether or not the given set, together with the indicated operations of addition and scalar multiplication, is a (real) vector space.

The set $\mathbb{R}^2$, with addition defined by $[x, y] \mathbin{\tilde{+}} [a, b] = [x + a + 1, y + b]$ and with scalar multiplication defined by $r[x, y] = [rx + r - 1, ry]$.

### FB 3.1.7
In Exercises 1–8, decide whether or not the given set, together with the indicated operations of addition and scalar multiplication, is a (real) vector space.

The set $F$ of all functions mapping $\mathbb{R}$ into $\mathbb{R}$, with scalar multiplication defined as in Example 7 but with addition defined by $(f \mathbin{\tilde{+}} g)(x) = f(x) + 2g(x)$.

### FB 3.1.9
In Exercises 9–16, determine whether the given set is closed under the usual operations of addition and scalar multiplication, and is a (real) vector space.

The set of all upper-triangular $n \times n$ matrices.

### FB 3.1.10
In Exercises 9–16, determine whether the given set is closed under the usual operations of addition and scalar multiplication, and is a (real) vector space.

The set of all $2 \times 2$ matrices of the form
$$
\begin{bmatrix} \times & 1 \\ 1 & \times \end{bmatrix},
$$
where each $\times$ may be any scalar.

### FB 3.1.18
Mark each of the following True or False.
- a. Matrix multiplication is a vector-space operation on the set $M_{m \times n}$ of all $m \times n$ matrices.
- b. Matrix multiplication is a vector-space operation on the set $M_n$ of all square $n \times n$ matrices.
- c. Multiplication of any vector by the zero scalar always yields the zero vector.
- d. Multiplication of a nonzero vector by a nonzero scalar never yields the zero vector.
- e. No vector is its own additive inverse.
- f. The zero vector is the only vector that is its own additive inverse.
- g. Multiplication of two scalars is of no concern in the definition of a vector space.
- h. One of the axioms for a vector space relates addition of scalars, multiplication of a vector by scalars, and addition of vectors.
- i. Every vector space has at least two vectors.
- j. Every vector space has at least one vector.

### FB 3.1.19
Prove property 2 of Theorem 3.1.

### FB 3.1.20
Prove property 3 of Theorem 3.1.

### FB 3.1.21
Prove property 5 of Theorem 3.1.

### FB 3.1.22
Prove property 6 of Theorem 3.1.

### FB 3.1.24
Let $V$ be a vector space and let $\mathbf{v}$ and $\mathbf{w}$ be nonzero vectors in $V$. Prove that if $\mathbf{v}$ is not a scalar multiple of $\mathbf{w}$, then $\mathbf{v}$ is not a scalar multiple of $\mathbf{v} + \mathbf{w}$.

## FB §3.2 Basic Concepts of Vector Spaces

### FB 3.2.7
Let $F$ be the vector space of functions mapping $\mathbb{R}$ into $\mathbb{R}$. Show that
- a. $\operatorname{sp}(\sin^2 x, \cos^2 x)$ contains all constant functions,
- b. $\operatorname{sp}(\sin^2 x, \cos^2 x)$ contains the function $\cos 2x$,
- c. $\operatorname{sp}(7, \sin^2 2x)$ contains the function $8\cos 4x$.

### FB 3.2.8
Let $P$ be the vector space of polynomials. Prove that $\operatorname{sp}(1, x) = \operatorname{sp}(1 + 2x, x)$. [HINT: Show that each of these subspaces is a subset of the other.]

### FB 3.2.9
Let $V$ be a vector space, and let $\mathbf{v}_1$ and $\mathbf{v}_2$ be vectors in $V$. Follow the hint of Exercise 8 to prove that
- a. $\operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2) = \operatorname{sp}(\mathbf{v}_1, 2\mathbf{v}_1 + \mathbf{v}_2)$,
- b. $\operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2) = \operatorname{sp}(\mathbf{v}_1 + \mathbf{v}_2, \mathbf{v}_1 - \mathbf{v}_2)$.
