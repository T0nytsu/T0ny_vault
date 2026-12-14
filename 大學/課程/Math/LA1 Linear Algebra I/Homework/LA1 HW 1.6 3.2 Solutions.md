---
course: [LA1]
semester: "115-1"
chapter: ["1.6", "3.2"]
tags: [linear-algebra, homework, solutions, vector-spaces]
source:
  - "Own solutions; computations checked with sympy"
created: 2026-12-14
questions: "[[LA1 HW 1.6 3.2 Questions]]"
up: "[[LA1 Index]]"
format: "math-notes 2.3"
---
## Answer Key

| Exercise | Answer |
| --- | --- |
| [[LA1 HW 1.6 3.2 Questions#FB 1.6.1\|FB 1.6.1]] | A subspace; $W = \operatorname{sp}([1, -1])$ |
| [[LA1 HW 1.6 3.2 Questions#FB 1.6.3\|FB 1.6.3]] | Not a subspace: $\tfrac{1}{2}[1, 0] = [\tfrac{1}{2}, 0] \notin W$ |
| [[LA1 HW 1.6 3.2 Questions#FB 1.6.5\|FB 1.6.5]] | Not a subspace: $\mathbf{0} \notin W$, since $0 \ne 3 \cdot 0 + 2$ |
| [[LA1 HW 1.6 3.2 Questions#FB 1.6.11\|FB 1.6.11]] | Proof |
| [[LA1 HW 1.6 3.2 Questions#FB 1.6.14\|FB 1.6.14]] | Proof: $\mathbf{0} = 0\mathbf{w} \in W$ |
| [[LA1 HW 1.6 3.2 Questions#FB 1.6.15\|FB 1.6.15]] | No: $\mathbf{0} = 1\mathbf{0} = 2\mathbf{0}$, so the expression is not unique |
| [[LA1 HW 1.6 3.2 Questions#FB 1.6.45\|FB 1.6.45]] | Proof (each span is a subset of the other) |
| [[LA1 HW 1.6 3.2 Questions#FB 3.2.28\|FB 3.2.28]] | $\{(3, 0, -1)\}$, so $W_1 \cap W_2 = \operatorname{sp}((3, 0, -1))$ |

## FB §1.6 Homogeneous Systems, Subspaces, and Bases

> [!note] Note
> The facts that the answers use.
> - **[[Subspace]]** of $\mathbb{R}^n$: a subset $W$ of $\mathbb{R}^n$ that is nonempty and closed under vector addition ($\mathbf{u}, \mathbf{v} \in W \implies \mathbf{u} + \mathbf{v} \in W$) and under scalar multiplication ($\mathbf{v} \in W$, $r \in \mathbb{R} \implies r\mathbf{v} \in W$).
> - Vectors in $\mathbb{R}^n$ are added and multiplied by scalars componentwise, so each closure check is a check on components, using the laws of $\mathbb{R}$.
> - Every subspace contains $\mathbf{0}$ (FB 1.6.14). So $\mathbf{0} \notin W$ shows at once that $W$ is not a subspace; $\mathbf{0} \in W$ alone does not show that it is.
> - To show that $W$ is **not** a subspace, one explicit failure of closure (or $\mathbf{0} \notin W$) is enough.
> - **[[Span]]**: $\operatorname{sp}(\mathbf{v}_1, \dots, \mathbf{v}_k) = \{r_1\mathbf{v}_1 + \cdots + r_k\mathbf{v}_k \mid r_1, \dots, r_k \in \mathbb{R}\}$, the set of all [[Linear Combination|linear combinations]] of $\mathbf{v}_1, \dots, \mathbf{v}_k$. Every span is a subspace.
> - **[[Basis]]**: a subset $\{\mathbf{w}_1, \dots, \mathbf{w}_k\}$ of a subspace $W$ is a basis for $W$ if every vector in $W$ can be expressed *uniquely* as a linear combination of $\mathbf{w}_1, \dots, \mathbf{w}_k$.
> - Each answer is written as on an exam paper. A paragraph that starts with \# is a remark and is not part of the answer.

### FB 1.6.1
Question: [[LA1 HW 1.6 3.2 Questions#FB 1.6.1|FB 1.6.1]]

> [!solution] Solution
> Yes, a subspace. Let $W = \{[r, -r] \mid r \in \mathbb{R}\}$. $[0, 0] = [0, -0] \in W$, so $W \ne \varnothing$. Let $[r, -r], [s, -s] \in W$ and $c \in \mathbb{R}$.
> $$
> \begin{aligned}
> [r, -r] + [s, -s] &= [r + s,\ -r - s] = [r + s,\ -(r + s)] \in W && \text{(distributive law in } \mathbb{R}\text{)} \\
> c[r, -r] &= [cr,\ c(-r)] = [cr,\ -(cr)] \in W && (c(-r) = -(cr) \text{ in } \mathbb{R})
> \end{aligned}
> $$
> $W$ is nonempty and closed under addition and scalar multiplication, so $W$ is a subspace of $\mathbb{R}^2$.
>
> \# A vector is in $W$ when its second component is minus its first. Both results pass this test: $-(r + s)$ is minus $r + s$, and $-(cr)$ is minus $cr$.
>
> \# Shortcut: $W = \{r[1, -1] \mid r \in \mathbb{R}\} = \operatorname{sp}([1, -1])$, and every span is a subspace. Geometrically, $W$ is the line $y = -x$ through the origin.

### FB 1.6.3
Question: [[LA1 HW 1.6 3.2 Questions#FB 1.6.3|FB 1.6.3]]

> [!solution] Solution
> Not a subspace: $W$ is not closed under scalar multiplication. $[1, 0] \in W$ ($1$ and $0$ are integers), but
> $$
> \tfrac{1}{2}[1, 0] = [\tfrac{1}{2}, 0] \notin W, \quad \text{since } \tfrac{1}{2} \text{ is not an integer.}
> $$
>
> \# $W$ is the grid of points with integer coordinates. It contains $\mathbf{0}$ and is closed under addition (integer + integer = integer), so those two tests cannot decide it. Scalars are all real numbers, and a scalar that is not an integer moves a grid point off the grid.

### FB 1.6.5
Question: [[LA1 HW 1.6 3.2 Questions#FB 1.6.5|FB 1.6.5]]

> [!solution] Solution
> Not a subspace. For $\mathbf{0} = [0, 0, 0]$: $3 \cdot 0 + 2 = 2 \ne 0$, so $\mathbf{0} \notin W$. But every subspace contains $\mathbf{0}$ ($\mathbf{w} \in W \implies 0\mathbf{w} = \mathbf{0} \in W$, FB 1.6.14). Hence $W$ is not a subspace of $\mathbb{R}^3$.
>
> \# Closure fails as well: $[0, 0, 2] \in W$, but $[0, 0, 2] + [0, 0, 2] = [0, 0, 4] \notin W$ because $4 \ne 3 \cdot 0 + 2$. Geometrically, $z = 3x + 2$ is a plane that misses the origin. The "$+2$" is what breaks it: the plane $z = 3x$ is a subspace.

### FB 1.6.11
Question: [[LA1 HW 1.6 3.2 Questions#FB 1.6.11|FB 1.6.11]]

> [!proof] Proof
> Write the line as $W = \{[x, mx] \mid x \in \mathbb{R}\}$. $[0, 0] = [0, m \cdot 0] \in W$, so $W \ne \varnothing$. Let $[a, ma], [b, mb] \in W$ and $r \in \mathbb{R}$.
> $$
> \begin{aligned}
> [a, ma] + [b, mb] &= [a + b,\ ma + mb] = [a + b,\ m(a + b)] \in W && \text{(distributive law in } \mathbb{R}\text{)} \\
> r[a, ma] &= [ra,\ r(ma)] = [ra,\ m(ra)] \in W && \text{(associativity and commutativity of multiplication in } \mathbb{R}\text{)}
> \end{aligned}
> $$
> $W$ is nonempty and closed under addition and scalar multiplication, so the line $y = mx$ is a subspace of $\mathbb{R}^2$. $\blacksquare$
>
> \# What "$\in W$" means here: the second component is $m$ times the first. In each line the first component is $a + b$ or $ra$, so the second component must be rewritten as $m(a + b)$ or $m(ra)$; the laws of $\mathbb{R}$ do exactly that. Here $m$ is one fixed number, and only $x$ varies.

### FB 1.6.14
Question: [[LA1 HW 1.6 3.2 Questions#FB 1.6.14|FB 1.6.14]]

> [!proof] Proof
> Let $W$ be a subspace of $\mathbb{R}^n$. $W$ is nonempty, so there is a vector $\mathbf{w} = [w_1, \dots, w_n] \in W$. $W$ is closed under scalar multiplication, so with the scalar $0$:
> $$
> 0\mathbf{w} = [0 \cdot w_1, \dots, 0 \cdot w_n] = [0, \dots, 0] = \mathbf{0} \in W. \qquad \blacksquare
> $$
>
> \# This is why the definition says "nonempty": the empty set is closed under both operations (there is nothing to check), but it contains no $\mathbf{0}$. Read backwards, the result is the test used in FB 1.6.5: $\mathbf{0} \notin W \implies W$ is not a subspace.

### FB 1.6.15
Question: [[LA1 HW 1.6 3.2 Questions#FB 1.6.15|FB 1.6.15]]

> [!solution] Solution
> No. For $\{\mathbf{0}\}$ to be a basis for $\{\mathbf{0}\}$, the vector $\mathbf{0}$ would have to be expressed *uniquely* as a linear combination of $\mathbf{0}$. But
> $$
> \mathbf{0} = 1\mathbf{0} = 2\mathbf{0}
> $$
> are two expressions with different coefficients ($1 \ne 2$). The expression is not unique, so $\{\mathbf{0}\}$ is not a basis for $\{\mathbf{0}\}$.
>
> \# In the language of §3.2: $\{\mathbf{0}\}$ spans $\{\mathbf{0}\}$ but is not independent, because $1\mathbf{0} = \mathbf{0}$ is a dependence relation (its coefficient $1$ is not $0$). The same argument shows that no set containing $\mathbf{0}$ is independent.
>
> \# FIS takes the empty set as the basis for $\{\mathbf{0}\}$: $\operatorname{span}(\varnothing) = \{\mathbf{0}\}$ and $\varnothing$ is independent, so $\dim\{\mathbf{0}\} = 0$.

### FB 1.6.45
Question: [[LA1 HW 1.6 3.2 Questions#FB 1.6.45|FB 1.6.45]]

> [!proof] Proof of a
> **(⊆)** Let $\mathbf{x} \in \operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2)$, so $\mathbf{x} = r\mathbf{v}_1 + s\mathbf{v}_2$ for some $r, s \in \mathbb{R}$. Since $\mathbf{v}_2 = (2\mathbf{v}_1 + \mathbf{v}_2) - 2\mathbf{v}_1$,
> $$
> \mathbf{x} = r\mathbf{v}_1 + s\big[(2\mathbf{v}_1 + \mathbf{v}_2) - 2\mathbf{v}_1\big] = (r - 2s)\mathbf{v}_1 + s(2\mathbf{v}_1 + \mathbf{v}_2) \in \operatorname{sp}(\mathbf{v}_1, 2\mathbf{v}_1 + \mathbf{v}_2).
> $$
> **(⊇)** Let $\mathbf{x} \in \operatorname{sp}(\mathbf{v}_1, 2\mathbf{v}_1 + \mathbf{v}_2)$, so $\mathbf{x} = r\mathbf{v}_1 + s(2\mathbf{v}_1 + \mathbf{v}_2)$ for some $r, s \in \mathbb{R}$.
> $$
> \mathbf{x} = (r + 2s)\mathbf{v}_1 + s\mathbf{v}_2 \in \operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2).
> $$
> Each span is contained in the other, so $\operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2) = \operatorname{sp}(\mathbf{v}_1, 2\mathbf{v}_1 + \mathbf{v}_2)$. $\blacksquare$

> [!proof] Proof of b
> Adding and subtracting $\mathbf{v}_1 + \mathbf{v}_2$ and $\mathbf{v}_1 - \mathbf{v}_2$ gives $2\mathbf{v}_1$ and $2\mathbf{v}_2$, so
> $$
> \mathbf{v}_1 = \tfrac{1}{2}(\mathbf{v}_1 + \mathbf{v}_2) + \tfrac{1}{2}(\mathbf{v}_1 - \mathbf{v}_2), \qquad \mathbf{v}_2 = \tfrac{1}{2}(\mathbf{v}_1 + \mathbf{v}_2) - \tfrac{1}{2}(\mathbf{v}_1 - \mathbf{v}_2).
> $$
> **(⊆)** Let $\mathbf{x} \in \operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2)$, so $\mathbf{x} = r\mathbf{v}_1 + s\mathbf{v}_2$ for some $r, s \in \mathbb{R}$. Substituting the two lines above,
> $$
> \mathbf{x} = \tfrac{r + s}{2}(\mathbf{v}_1 + \mathbf{v}_2) + \tfrac{r - s}{2}(\mathbf{v}_1 - \mathbf{v}_2) \in \operatorname{sp}(\mathbf{v}_1 + \mathbf{v}_2, \mathbf{v}_1 - \mathbf{v}_2).
> $$
> **(⊇)** Let $\mathbf{x} \in \operatorname{sp}(\mathbf{v}_1 + \mathbf{v}_2, \mathbf{v}_1 - \mathbf{v}_2)$, so $\mathbf{x} = a(\mathbf{v}_1 + \mathbf{v}_2) + b(\mathbf{v}_1 - \mathbf{v}_2)$ for some $a, b \in \mathbb{R}$.
> $$
> \mathbf{x} = (a + b)\mathbf{v}_1 + (a - b)\mathbf{v}_2 \in \operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2).
> $$
> Each span is contained in the other, so $\operatorname{sp}(\mathbf{v}_1, \mathbf{v}_2) = \operatorname{sp}(\mathbf{v}_1 + \mathbf{v}_2, \mathbf{v}_1 - \mathbf{v}_2)$. $\blacksquare$
>
> \# This is FB 3.2.9 with $V = \mathbb{R}^n$, see [[LA1 HW 3.1 3.2 Solutions#FB 3.2.9|FB 3.2.9]]. The rewriting uses only the rules of vector algebra (distributive laws, associativity, commutativity), which hold in $\mathbb{R}^n$ and in every vector space.
>
> \# The idea behind both parts: each new spanning vector is a linear combination of the old ones, and each old one is a linear combination of the new ones. A span contains every linear combination of its vectors, so then each span contains the other.

## FB §3.2 Basic Concepts of Vector Spaces

> [!note] Note
> The facts that the answer uses.
> - $W_1 \cap W_2$ is the set of vectors that lie in both $W_1$ and $W_2$. It is again a subspace (FB 3.2.27).
> - $\mathbf{v} \in \operatorname{sp}(\mathbf{u}_1, \mathbf{u}_2) \iff \mathbf{v} = a\mathbf{u}_1 + b\mathbf{u}_2$ for some $a, b \in \mathbb{R}$.
> - So $\mathbf{v} \in W_1 \cap W_2$ means that $\mathbf{v}$ has an expression from each span. Setting the two expressions equal gives a homogeneous linear system in the coefficients.
> - Each answer is written as on an exam paper. A paragraph that starts with \# is a remark and is not part of the answer.

### FB 3.2.28
Question: [[LA1 HW 1.6 3.2 Questions#FB 3.2.28|FB 3.2.28]]

> [!solution] Solution
> $\mathbf{v} \in W_1 \cap W_2 \iff \mathbf{v} = a(1, 2, 3) + b(2, 1, 1) = c(1, 0, 1) + d(3, 0, -1)$ for some $a, b, c, d \in \mathbb{R}$. Comparing components:
> $$
> \begin{cases} a + 2b = c + 3d & (1) \\ 2a + b = 0 & (2) \\ 3a + b = c - d & (3) \end{cases}
> $$
> $$
> \begin{aligned}
> (2) &\implies b = -2a \\
> (3) &\implies c = 3a + b + d = a + d \\
> (1) &\implies a - 4a = (a + d) + 3d \implies -4a = 4d \implies d = -a,\ c = 0
> \end{aligned}
> $$
> So the solutions are $(a, b, c, d) = (a, -2a, 0, -a)$ with $a \in \mathbb{R}$ free, and
> $$
> \mathbf{v} = a(1, 2, 3) - 2a(2, 1, 1) = (-3a, 0, a) = -a(3, 0, -1).
> $$
> $\therefore W_1 \cap W_2 = \{t(3, 0, -1) \mid t \in \mathbb{R}\} = \operatorname{sp}((3, 0, -1))$, and $\{(3, 0, -1)\}$ is a set of generating vectors for $W_1 \cap W_2$.
>
> \# Check: $(3, 0, -1)$ is the second generator of $W_2$, and $(3, 0, -1) = -(1, 2, 3) + 2(2, 1, 1) \in W_1$; this is the solution $a = -1$, $b = 2$, $c = 0$, $d = 1$. Any nonzero multiple, such as $(-3, 0, 1)$, generates $W_1 \cap W_2$ as well.
>
> \# Why $\mathbf{v}$ is computed from $a$ and $b$ only: $\mathbf{v}$ is $a(1, 2, 3) + b(2, 1, 1)$, so once $b = -2a$ is known, $c$ and $d$ are not needed. Computing $c(1, 0, 1) + d(3, 0, -1) = 0 + (-a)(3, 0, -1)$ gives the same vector, which checks the work.
>
> \# Picture: $W_1$ and $W_2$ are two different planes through the origin, so they meet in a line through the origin, and one generating vector is all one can expect. $W_2$ is the $xz$-plane (every vector in it has second component $0$), which is why equation (2) has $0$ on its right side.
