---
course: [LA1]
semester: "115-1"
chapter: ["3.1", "3.2"]
tags: [linear-algebra, homework, solutions, vector-spaces]
source:
  - "Own solutions; computations checked with sympy"
created: 2026-12-07
questions: "[[LA1 HW 3.1 3.2 Questions]]"
up: "[[LA1 Index]]"
format: "math-notes 2.3"
---
## Answer Key

| Exercise | Answer |
| --- | --- |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.3\|FB 3.1.3]] | A vector space; $\mathbf{0} = [-1, 0]$, $-[x, y] = [-x - 2, -y]$ |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.7\|FB 3.1.7]] | Not a vector space: $f \mathbin{\tilde{+}} g \ne g \mathbin{\tilde{+}} f$ |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.9\|FB 3.1.9]] | Closed; a vector space |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.10\|FB 3.1.10]] | Not closed under addition; not a vector space |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.18\|FB 3.1.18]] | a. F; b. F; c. T; d. T; e. F; f. T; g. F; h. T; i. F; j. T |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.19\|FB 3.1.19]] | Proof |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.20\|FB 3.1.20]] | Proof |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.21\|FB 3.1.21]] | Proof |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.22\|FB 3.1.22]] | Proof |
| [[LA1 HW 3.1 3.2 Questions#FB 3.1.24\|FB 3.1.24]] | Proof (by contradiction, two cases) |
| [[LA1 HW 3.1 3.2 Questions#FB 3.2.7\|FB 3.2.7]] | a. $k = k\sin^2 x + k\cos^2 x$; b. $\cos 2x = (-1)\sin^2 x + 1 \cdot \cos^2 x$; c. $8\cos 4x = \tfrac{8}{7} \cdot 7 + (-16)\sin^2 2x$ |
| [[LA1 HW 3.1 3.2 Questions#FB 3.2.8\|FB 3.2.8]] | Proof (each span is a subset of the other) |
| [[LA1 HW 3.1 3.2 Questions#FB 3.2.9\|FB 3.2.9]] | Proof (each span is a subset of the other) |

## FB §3.1 Vector Spaces

> [!note] Note
> The facts that the answers use.
> - **[[Vector Space|Vector space]]**: a set $V$ with an addition ($\mathbf{v} + \mathbf{w} \in V$) and a scalar multiplication ($r\mathbf{v} \in V$), a zero vector $\mathbf{0} \in V$, and for each $\mathbf{v} \in V$ an additive inverse $-\mathbf{v} \in V$, such that for all $\mathbf{u}, \mathbf{v}, \mathbf{w} \in V$ and $r, s \in \mathbb{R}$:
> $$
> \begin{aligned}
> &(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w}) && \text{(associativity)} && r(\mathbf{v} + \mathbf{w}) = r\mathbf{v} + r\mathbf{w} && \text{(distributive laws)} \\
> &\mathbf{v} + \mathbf{w} = \mathbf{w} + \mathbf{v} && \text{(commutativity)} && (r + s)\mathbf{v} = r\mathbf{v} + s\mathbf{v} \\
> &\mathbf{0} + \mathbf{v} = \mathbf{v} && \text{(zero vector)} && r(s\mathbf{v}) = (rs)\mathbf{v} \\
> &\mathbf{v} + (-\mathbf{v}) = \mathbf{0} && \text{(additive inverse)} && 1\mathbf{v} = \mathbf{v}
> \end{aligned}
> $$
> - **Theorem 3.1**, the elementary properties of every vector space $V$ (the theorem is not on the scanned pages; FB 3.1.17 b confirms property 5): (1) $\mathbf{0}$ is the only zero vector; (2) $-\mathbf{v}$ is the only $\mathbf{x}$ with $\mathbf{v} + \mathbf{x} = \mathbf{0}$; (3) $\mathbf{u} + \mathbf{v} = \mathbf{u} + \mathbf{w} \implies \mathbf{v} = \mathbf{w}$; (4) $0\mathbf{v} = \mathbf{0}$; (5) $r\mathbf{0} = \mathbf{0}$; (6) $(-r)\mathbf{v} = r(-\mathbf{v}) = -(r\mathbf{v})$.
> - **Function space** $F$ of Example 7: $(f + g)(x) = f(x) + g(x)$ and $(rf)(x) = rf(x)$. Two functions are equal when their values agree at every $x$.
> - To show that a set with operations is **not** a vector space, one explicit counterexample to one axiom (or to closure) is enough.
> - Each answer is written as on an exam paper. A paragraph that starts with \# is a remark and is not part of the answer.

### FB 3.1.3
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.3|FB 3.1.3]]

> [!solution] Solution
> Yes, it is a vector space. Let $\mathbf{u} = [x, y]$, $\mathbf{v} = [a, b]$, $\mathbf{w} = [c, d] \in \mathbb{R}^2$ and $r, s \in \mathbb{R}$. Both operations give vectors in $\mathbb{R}^2$ (closure).
> $$
> \begin{aligned}
> &(\mathbf{u} \mathbin{\tilde{+}} \mathbf{v}) \mathbin{\tilde{+}} \mathbf{w} = [x + a + 1, y + b] \mathbin{\tilde{+}} [c, d] = [x + a + c + 2,\ y + b + d] \\
> &\mathbf{u} \mathbin{\tilde{+}} (\mathbf{v} \mathbin{\tilde{+}} \mathbf{w}) = [x, y] \mathbin{\tilde{+}} [a + c + 1, b + d] = [x + a + c + 2,\ y + b + d] \quad \checkmark \\[6pt]
> &\mathbf{u} \mathbin{\tilde{+}} \mathbf{v} = [x + a + 1, y + b] = [a + x + 1, b + y] = \mathbf{v} \mathbin{\tilde{+}} \mathbf{u} \quad \checkmark \\[6pt]
> &\mathbf{0} := [-1, 0]\text{: } [-1, 0] \mathbin{\tilde{+}} [x, y] = [-1 + x + 1, 0 + y] = [x, y] \quad \checkmark \\[6pt]
> &-[x, y] := [-x - 2, -y]\text{: } [x, y] \mathbin{\tilde{+}} [-x - 2, -y] = [x - x - 2 + 1, y - y] = [-1, 0] = \mathbf{0} \quad \checkmark \\[6pt]
> &r(\mathbf{u} \mathbin{\tilde{+}} \mathbf{v}) = r[x + a + 1, y + b] = [r(x + a + 1) + r - 1,\ r(y + b)] = [rx + ra + 2r - 1,\ ry + rb] \\
> &r\mathbf{u} \mathbin{\tilde{+}} r\mathbf{v} = [rx + r - 1, ry] \mathbin{\tilde{+}} [ra + r - 1, rb] = [rx + ra + 2r - 1,\ ry + rb] \quad \checkmark \\[6pt]
> &(r + s)\mathbf{u} = [(r + s)x + (r + s) - 1,\ (r + s)y] \\
> &r\mathbf{u} \mathbin{\tilde{+}} s\mathbf{u} = [rx + r - 1, ry] \mathbin{\tilde{+}} [sx + s - 1, sy] = [(r + s)x + (r + s) - 1,\ (r + s)y] \quad \checkmark \\[6pt]
> &r(s\mathbf{u}) = r[sx + s - 1, sy] = [r(sx + s - 1) + r - 1,\ rsy] = [rsx + rs - 1,\ rsy] = (rs)\mathbf{u} \quad \checkmark \\[6pt]
> &1\mathbf{u} = [x + 1 - 1, y] = [x, y] = \mathbf{u} \quad \checkmark
> \end{aligned}
> $$
> All the axioms hold, so $\mathbb{R}^2$ with these operations is a vector space.
>
> \# The zero vector is not $[0, 0]$: $[0, 0] \mathbin{\tilde{+}} [x, y] = [x + 1, y] \ne [x, y]$. Find it by solving $[p, q] \mathbin{\tilde{+}} [x, y] = [x, y]$, that is, $p + 1 = 0$ and $q = 0$. Find $-[x, y]$ the same way, by solving $[x, y] \mathbin{\tilde{+}} [p, q] = [-1, 0]$.
>
> \# Why it works: shifting every vector by $[x, y] \mapsto [x + 1, y]$ turns $\mathbin{\tilde{+}}$ and this scalar multiplication into the usual ones. The space is $\mathbb{R}^2$ with its origin moved to $[-1, 0]$, which is also why $r[0, 0] = [r - 1, 0]$ need not be $[0, 0]$ (FB 3.1.17).

### FB 3.1.7
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.7|FB 3.1.7]]

> [!solution] Solution
> Not a vector space: $\mathbin{\tilde{+}}$ is not commutative. Take $f(x) = 1$ and $g(x) = 0$ for all $x$; $f, g \in F$.
> $$
> (f \mathbin{\tilde{+}} g)(x) = f(x) + 2g(x) = 1, \qquad (g \mathbin{\tilde{+}} f)(x) = g(x) + 2f(x) = 2
> $$
> $\implies f \mathbin{\tilde{+}} g \ne g \mathbin{\tilde{+}} f$, so the axiom $\mathbf{v} + \mathbf{w} = \mathbf{w} + \mathbf{v}$ fails.
>
> \# In general $(f \mathbin{\tilde{+}} g)(x) - (g \mathbin{\tilde{+}} f)(x) = g(x) - f(x)$, so the two sums agree only when $f = g$. Associativity fails too: $\big((f \mathbin{\tilde{+}} g) \mathbin{\tilde{+}} h\big)(x) = f(x) + 2g(x) + 2h(x)$, but $\big(f \mathbin{\tilde{+}} (g \mathbin{\tilde{+}} h)\big)(x) = f(x) + 2g(x) + 4h(x)$. One failing axiom is enough.

### FB 3.1.9
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.9|FB 3.1.9]]

> [!solution] Solution
> Closed, and a vector space. Let $U$ be the set of upper-triangular $n \times n$ matrices: $A = [a_{ij}] \in U \iff a_{ij} = 0$ for all $i > j$.
>
> Closure: for $A, B \in U$, $r \in \mathbb{R}$ and every $i > j$,
> $$
> (A + B)_{ij} = a_{ij} + b_{ij} = 0 + 0 = 0, \qquad (rA)_{ij} = ra_{ij} = r \cdot 0 = 0 \implies A + B \in U,\ rA \in U.
> $$
> Zero vector: $O \in U$ (every entry is $0$). Additive inverse: $-A = (-1)A \in U$ by closure.
>
> The other axioms are identities that hold for all $n \times n$ matrices, so they hold in particular for the matrices in $U$. Hence $U$ is a vector space.
>
> \# $U$ uses the operations of the vector space of all $n \times n$ matrices. So only closure, $O \in U$, and $-A \in U$ need checking; associativity, commutativity, and the scalar laws are inherited. This is the idea of a subspace in §3.2.

### FB 3.1.10
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.10|FB 3.1.10]]

> [!solution] Solution
> Not closed under addition, so not a vector space.
> $$
> \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} + \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix}
> $$
> Its off-diagonal entries are $2 \ne 1$, so the sum is not of the given form.
>
> \# Other failures: the zero matrix $O$ is not in the set (its off-diagonal entries are $0 \ne 1$), and $0 \cdot A = O$ is not in the set either. Any one failure is enough.

### FB 3.1.18
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.18|FB 3.1.18]]

> [!solution] Solution
> - a. **F.** For $m \ne n$ the product of two $m \times n$ matrices is not even defined. The operations of the vector space $M_{m \times n}$ are matrix addition and scalar multiplication.
> - b. **F.** The operations of the vector space $M_n$ are addition and scalar multiplication. Matrix multiplication could not serve as its addition, which must be commutative: $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} \ne \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$.
> - c. **T.** $0\mathbf{v} = \mathbf{0}$ for every $\mathbf{v} \in V$.
> - d. **T.** $r \ne 0$ and $r\mathbf{v} = \mathbf{0} \implies \mathbf{v} = 1\mathbf{v} = \big(\tfrac{1}{r}r\big)\mathbf{v} = \tfrac{1}{r}(r\mathbf{v}) = \tfrac{1}{r}\mathbf{0} = \mathbf{0}$. So a nonzero $\mathbf{v}$ gives $r\mathbf{v} \ne \mathbf{0}$.
> - e. **F.** $\mathbf{0} + \mathbf{0} = \mathbf{0}$, so $\mathbf{0}$ is its own additive inverse.
> - f. **T.** $\mathbf{v} + \mathbf{v} = \mathbf{0} \implies 2\mathbf{v} = (1 + 1)\mathbf{v} = \mathbf{v} + \mathbf{v} = \mathbf{0} \implies \mathbf{v} = \tfrac{1}{2}(2\mathbf{v}) = \tfrac{1}{2}\mathbf{0} = \mathbf{0}$.
> - g. **F.** The axiom $r(s\mathbf{v}) = (rs)\mathbf{v}$ uses the product $rs$ of two scalars.
> - h. **T.** $(r + s)\mathbf{v} = r\mathbf{v} + s\mathbf{v}$.
> - i. **F.** $\{\mathbf{0}\}$, with $\mathbf{0} + \mathbf{0} = \mathbf{0}$ and $r\mathbf{0} = \mathbf{0}$, is a vector space (FB 3.1.13).
> - j. **T.** Every vector space contains a zero vector $\mathbf{0}$.
>
> \# c and d together: $r\mathbf{v} = \mathbf{0} \iff r = 0$ or $\mathbf{v} = \mathbf{0}$ (FB 3.1.23). Both d and f divide by a nonzero real number, $r$ and $2$.

### FB 3.1.19
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.19|FB 3.1.19]]

> [!proof] Proof
> Let $\mathbf{v} \in V$, and suppose $\mathbf{v} + \mathbf{x} = \mathbf{0}$. Then
> $$
> \begin{aligned}
> \mathbf{x} &= \mathbf{0} + \mathbf{x} && \text{(zero vector)} \\
> &= \big((-\mathbf{v}) + \mathbf{v}\big) + \mathbf{x} && \text{(additive inverse, commutativity)} \\
> &= (-\mathbf{v}) + (\mathbf{v} + \mathbf{x}) && \text{(associativity)} \\
> &= (-\mathbf{v}) + \mathbf{0} && \text{(hypothesis)} \\
> &= \mathbf{0} + (-\mathbf{v}) = -\mathbf{v}. && \text{(commutativity, zero vector)}
> \end{aligned}
> $$
> So $-\mathbf{v}$ is the only vector $\mathbf{x}$ with $\mathbf{v} + \mathbf{x} = \mathbf{0}$. $\blacksquare$
>
> \# To prove "only one", take any $\mathbf{x}$ with the property and show $\mathbf{x} = -\mathbf{v}$. The trick is to insert $\mathbf{0} = (-\mathbf{v}) + \mathbf{v}$ and regroup, so that $\mathbf{v} + \mathbf{x}$, which is $\mathbf{0}$, appears.

### FB 3.1.20
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.20|FB 3.1.20]]

> [!proof] Proof
> Suppose $\mathbf{u} + \mathbf{v} = \mathbf{u} + \mathbf{w}$. Add $-\mathbf{u}$ on the left of both sides:
> $$
> \begin{aligned}
> (-\mathbf{u}) + (\mathbf{u} + \mathbf{v}) &= (-\mathbf{u}) + (\mathbf{u} + \mathbf{w}) \\
> \big((-\mathbf{u}) + \mathbf{u}\big) + \mathbf{v} &= \big((-\mathbf{u}) + \mathbf{u}\big) + \mathbf{w} && \text{(associativity)} \\
> \mathbf{0} + \mathbf{v} &= \mathbf{0} + \mathbf{w} && \text{(commutativity, additive inverse)} \\
> \mathbf{v} &= \mathbf{w}. && \text{(zero vector)} \qquad \blacksquare
> \end{aligned}
> $$
>
> \# This is "subtract $\mathbf{u}$ from both sides" as in $\mathbb{R}$: in a vector space, subtracting means adding $-\mathbf{u}$, and then the axioms do the regrouping.

### FB 3.1.21
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.21|FB 3.1.21]]

> [!proof] Proof
> $$
> \begin{aligned}
> r\mathbf{0} &= r(\mathbf{0} + \mathbf{0}) = r\mathbf{0} + r\mathbf{0} && \text{(zero vector, distributive law)} \\[6pt]
> \implies \mathbf{0} &= r\mathbf{0} + \big(-(r\mathbf{0})\big) && \text{(additive inverse)} \\
> &= (r\mathbf{0} + r\mathbf{0}) + \big(-(r\mathbf{0})\big) && \text{(first line)} \\
> &= r\mathbf{0} + \big(r\mathbf{0} + (-(r\mathbf{0}))\big) && \text{(associativity)} \\
> &= r\mathbf{0} + \mathbf{0} = r\mathbf{0}. && \text{(additive inverse, commutativity, zero vector)} \qquad \blacksquare
> \end{aligned}
> $$
>
> \# The idea: $\mathbf{0} = \mathbf{0} + \mathbf{0}$ gives $r\mathbf{0} = r\mathbf{0} + r\mathbf{0}$, and cancelling one $r\mathbf{0}$ (adding $-(r\mathbf{0})$ to both sides, as in FB 3.1.20) leaves $\mathbf{0} = r\mathbf{0}$. The same idea with $0 = 0 + 0$ in $\mathbb{R}$ gives $0\mathbf{v} = \mathbf{0}$.

### FB 3.1.22
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.22|FB 3.1.22]]

> [!proof] Proof
> Show that $(-r)\mathbf{v}$ and $r(-\mathbf{v})$ are both additive inverses of $r\mathbf{v}$:
> $$
> \begin{aligned}
> r\mathbf{v} + (-r)\mathbf{v} &= \big(r + (-r)\big)\mathbf{v} = 0\mathbf{v} = \mathbf{0} && \text{(distributive law, } 0\mathbf{v} = \mathbf{0}) \\
> r\mathbf{v} + r(-\mathbf{v}) &= r\big(\mathbf{v} + (-\mathbf{v})\big) = r\mathbf{0} = \mathbf{0} && \text{(distributive law, FB 3.1.21)} \\[6pt]
> \implies (-r)\mathbf{v} &= -(r\mathbf{v}) \ \text{ and } \ r(-\mathbf{v}) = -(r\mathbf{v}). && \text{(only one additive inverse, FB 3.1.19)} \qquad \blacksquare
> \end{aligned}
> $$
>
> \# To prove $\mathbf{a} = -\mathbf{b}$, show $\mathbf{b} + \mathbf{a} = \mathbf{0}$; then FB 3.1.19 says $\mathbf{a}$ must be $-\mathbf{b}$. With $r = 1$ this gives $(-1)\mathbf{v} = -\mathbf{v}$.

### FB 3.1.24
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.1.24|FB 3.1.24]]

> [!proof] Proof
> Suppose, to the contrary, that $\mathbf{v} = r(\mathbf{v} + \mathbf{w})$ for some $r \in \mathbb{R}$.
> $$
> \begin{aligned}
> &\mathbf{v} = r\mathbf{v} + r\mathbf{w} \\
> &\implies (1 - r)\mathbf{v} = \mathbf{v} + (-r)\mathbf{v} = r\mathbf{w} && (\text{add } (-r)\mathbf{v} = -(r\mathbf{v}) \text{ to both sides}) \\[6pt]
> &\text{Case } r \ne 1\text{: } \mathbf{v} = \tfrac{1}{1 - r}(1 - r)\mathbf{v} = \tfrac{1}{1 - r}(r\mathbf{w}) = \tfrac{r}{1 - r}\mathbf{w}, \\
> &\qquad \text{a scalar multiple of } \mathbf{w}. \quad (\to\leftarrow) \\[6pt]
> &\text{Case } r = 1\text{: } \mathbf{0} = 0\mathbf{v} = 1\mathbf{w} = \mathbf{w}, \text{ but } \mathbf{w} \ne \mathbf{0}. \quad (\to\leftarrow) \\[6pt]
> &\therefore \mathbf{v} \text{ is not a scalar multiple of } \mathbf{v} + \mathbf{w}. \qquad \blacksquare
> \end{aligned}
> $$
>
> \# Why two cases: solving for $\mathbf{v}$ divides by $1 - r$, which is allowed only when $r \ne 1$. When $r = 1$, the equation $(1 - r)\mathbf{v} = r\mathbf{w}$ becomes $\mathbf{0} = \mathbf{w}$, which the hypothesis $\mathbf{w} \ne \mathbf{0}$ rules out.
>
> \# Picture in $\mathbb{R}^2$: if $\mathbf{v}$ is not parallel to $\mathbf{w}$, then $\mathbf{v}$ is not parallel to the diagonal $\mathbf{v} + \mathbf{w}$ of the parallelogram they span.

## FB §3.2 Basic Concepts of Vector Spaces

> [!note] Note
> The facts that the answers use.
> - **[[Span]]**: $\operatorname{sp}(\mathbf{v}_1, \dots, \mathbf{v}_k) = \{r_1\mathbf{v}_1 + \cdots + r_k\mathbf{v}_k \mid r_1, \dots, r_k \in \mathbb{R}\}$, the set of all [[Linear Combination|linear combinations]] of $\mathbf{v}_1, \dots, \mathbf{v}_k$.
> - Two sets are equal when each is a subset of the other. To show $\operatorname{sp}(X) \subseteq \operatorname{sp}(Y)$, take a general element of $\operatorname{sp}(X)$ and rewrite it as a linear combination of the vectors in $Y$.
> - Rewriting a linear combination uses only the vector space axioms (the distributive laws, associativity, commutativity, $r(s\mathbf{v}) = (rs)\mathbf{v}$), so the usual algebra works in every vector space.
> - $\sin^2 x + \cos^2 x = 1$ and $\cos 2x = \cos^2 x - \sin^2 x = 1 - 2\sin^2 x$ for all $x \in \mathbb{R}$.
> - Each answer is written as on an exam paper. A paragraph that starts with \# is a remark and is not part of the answer.

### FB 3.2.7
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.2.7|FB 3.2.7]]

> [!solution] Solution
> **a.** Let $k$ be a constant function. For all $x \in \mathbb{R}$,
> $$
> k = k(\sin^2 x + \cos^2 x) = k\sin^2 x + k\cos^2 x \implies k \in \operatorname{sp}(\sin^2 x, \cos^2 x).
> $$
> **b.** For all $x \in \mathbb{R}$,
> $$
> \cos 2x = \cos^2 x - \sin^2 x = (-1)\sin^2 x + 1 \cdot \cos^2 x \implies \cos 2x \in \operatorname{sp}(\sin^2 x, \cos^2 x).
> $$
> **c.** $\cos 4x = 1 - 2\sin^2 2x$ (the double-angle formula with $2x$ in place of $x$), so
> $$
> 8\cos 4x = 8 - 16\sin^2 2x = \tfrac{8}{7} \cdot 7 + (-16)\sin^2 2x \implies 8\cos 4x \in \operatorname{sp}(7, \sin^2 2x).
> $$
>
> \# Each equality is an equality of functions, true for every $x$, and the coefficients ($k$ and $k$; $-1$ and $1$; $\tfrac{8}{7}$ and $-16$) are numbers, not functions of $x$. In c the vector $7$ is the constant function $7$, so the constant $8$ is $\tfrac{8}{7}$ times it.

### FB 3.2.8
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.2.8|FB 3.2.8]]

> [!proof] Proof
> **(⊆)** Let $p \in \operatorname{sp}(1, x)$, so $p = a + bx$ for some $a, b \in \mathbb{R}$.
> $$
> a + bx = a(1 + 2x) + (b - 2a)x \implies p \in \operatorname{sp}(1 + 2x, x)
> $$
> **(⊇)** Let $q \in \operatorname{sp}(1 + 2x, x)$, so $q = a(1 + 2x) + bx$ for some $a, b \in \mathbb{R}$.
> $$
> a(1 + 2x) + bx = a \cdot 1 + (2a + b)x \implies q \in \operatorname{sp}(1, x)
> $$
> Each span is a subset of the other, so $\operatorname{sp}(1, x) = \operatorname{sp}(1 + 2x, x)$. $\blacksquare$
>
> \# Where $b - 2a$ comes from: $1 = (1 + 2x) - 2x$, so $a \cdot 1 + bx = a(1 + 2x) - 2ax + bx = a(1 + 2x) + (b - 2a)x$.
>
> \# It is enough to check the spanning vectors: $1 = (1 + 2x) + (-2)x$ and $x$ lie in $\operatorname{sp}(1 + 2x, x)$, and $1 + 2x = 1 \cdot 1 + 2x$ and $x$ lie in $\operatorname{sp}(1, x)$. A span contains every linear combination of its vectors, so the rest follows.

### FB 3.2.9
Question: [[LA1 HW 3.1 3.2 Questions#FB 3.2.9|FB 3.2.9]]

> [!proof] Proof of a
> **(⊆)** For $r, s \in \mathbb{R}$, using $\mathbf{v}_2 = (2\mathbf{v}_1 + \mathbf{v}_2) - 2\mathbf{v}_1$:
> $$
> r\mathbf{v}_1 + s\mathbf{v}_2 = r\mathbf{v}_1 + s\big((2\mathbf{v}_1 + \mathbf{v}_2) - 2\mathbf{v}_1\big) = (r - 2s)\mathbf{v}_1 + s(2\mathbf{v}_1 + \mathbf{v}_2) \in \operatorname{sp}(\mathbf{v}_1, 2\mathbf{v}_1 + \mathbf{v}_2)
> $$
> **(⊇)** For $r, s \in \mathbb{R}$:
> $$
> r\mathbf{v}_1 + s(2\mathbf{v}_1 + \mathbf{v}_2) = (r + 2s)\mathbf{v}_1 + s\mathbf{v}_2 \in \operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2)
> $$
> Each span is a subset of the other, so $\operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2) = \operatorname{sp}(\mathbf{v}_1, 2\mathbf{v}_1 + \mathbf{v}_2)$. $\blacksquare$

> [!proof] Proof of b
> $$
> \mathbf{v}_1 = \tfrac{1}{2}(\mathbf{v}_1 + \mathbf{v}_2) + \tfrac{1}{2}(\mathbf{v}_1 - \mathbf{v}_2), \qquad \mathbf{v}_2 = \tfrac{1}{2}(\mathbf{v}_1 + \mathbf{v}_2) - \tfrac{1}{2}(\mathbf{v}_1 - \mathbf{v}_2)
> $$
> **(⊆)** For $r, s \in \mathbb{R}$:
> $$
> \begin{aligned}
> r\mathbf{v}_1 + s\mathbf{v}_2 &= r\Big[\tfrac{1}{2}(\mathbf{v}_1 + \mathbf{v}_2) + \tfrac{1}{2}(\mathbf{v}_1 - \mathbf{v}_2)\Big] + s\Big[\tfrac{1}{2}(\mathbf{v}_1 + \mathbf{v}_2) - \tfrac{1}{2}(\mathbf{v}_1 - \mathbf{v}_2)\Big] \\
> &= \tfrac{r + s}{2}(\mathbf{v}_1 + \mathbf{v}_2) + \tfrac{r - s}{2}(\mathbf{v}_1 - \mathbf{v}_2) \in \operatorname{sp}(\mathbf{v}_1 + \mathbf{v}_2, \mathbf{v}_1 - \mathbf{v}_2)
> \end{aligned}
> $$
> **(⊇)** For $a, b \in \mathbb{R}$:
> $$
> a(\mathbf{v}_1 + \mathbf{v}_2) + b(\mathbf{v}_1 - \mathbf{v}_2) = (a + b)\mathbf{v}_1 + (a - b)\mathbf{v}_2 \in \operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2)
> $$
> Each span is a subset of the other, so $\operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2) = \operatorname{sp}(\mathbf{v}_1 + \mathbf{v}_2, \mathbf{v}_1 - \mathbf{v}_2)$. $\blacksquare$
>
> \# How to find the first line: add and subtract the new vectors. $(\mathbf{v}_1 + \mathbf{v}_2) + (\mathbf{v}_1 - \mathbf{v}_2) = 2\mathbf{v}_1$ and $(\mathbf{v}_1 + \mathbf{v}_2) - (\mathbf{v}_1 - \mathbf{v}_2) = 2\mathbf{v}_2$, then divide by $2$.
>
> \# Check with $r = 1$, $s = 0$: $\tfrac{1}{2}(\mathbf{v}_1 + \mathbf{v}_2) + \tfrac{1}{2}(\mathbf{v}_1 - \mathbf{v}_2) = \mathbf{v}_1$. In both a and b, each new spanning vector is a combination of the old ones and each old one is a combination of the new ones; that is exactly what makes the spans equal.
