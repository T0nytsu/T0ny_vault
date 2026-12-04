---
course: [CAL1]
semester: "115-1"
chapter: ["6.1"]
tags: [calculus, homework, solutions, inverse-functions, derivatives]
source:
  - "Own solutions; computations checked with sympy"
  - "Stewart, Calculus, §6.1, pp. 412-418, scanned PDF (one-to-one functions, the Horizontal Line Test, inverse functions and their graphs, the derivative of an inverse function)"
created: 2026-12-04
questions: "[[CAL1 HW 6.1 Questions]]"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
## Answer Key

| Exercise | Answer |
| --- | --- |
| [[CAL1 HW 6.1 Questions#ST 6.1.3\|ST 6.1.3]] | Not one-to-one: $f(2) = f(6) = 2.0$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.5\|ST 6.1.5]] | Not one-to-one: a horizontal line meets the graph twice |
| [[CAL1 HW 6.1 Questions#ST 6.1.7\|ST 6.1.7]] | One-to-one: the graph is decreasing |
| [[CAL1 HW 6.1 Questions#ST 6.1.13\|ST 6.1.13]] | Not one-to-one: $g(0) = g(\pi) = 1$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.17\|ST 6.1.17]] | (a) $f^{-1}(17) = 6$; (b) $f(2) = 3$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.19\|ST 6.1.19]] | $h^{-1}(6) = 4$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.23\|ST 6.1.23]] | $f^{-1}(x) = \tfrac{5 - x}{4}$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.25\|ST 6.1.25]] | $f^{-1}(x) = \sqrt{1 - x}$, $x \le 1$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.27\|ST 6.1.27]] | $g^{-1}(x) = (x - 2)^2 - 1$, $x \ge 2$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.29\|ST 6.1.29]] | $f^{-1}(x) = \big(\sqrt[5]{x} - 2\big)^{3}$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.33\|ST 6.1.33]] | Sketch: segments joining $(-2, -1)$, $(-1, 1)$, $(2, 2)$, $(3, 3)$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.34\|ST 6.1.34]] | Sketch: decreasing curve through $(1, 0)$ and $(0, 2)$, vertical tangent at $(1, 0)$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.35\|ST 6.1.35]] | (a) $f^{-1}(x) = \sqrt{1 - x^2}$, so $f^{-1} = f$; (b) a quarter of the unit circle, symmetric about $y = x$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.41\|ST 6.1.41]] | $\tfrac{1}{6}$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.43\|ST 6.1.43]] | $\tfrac{2}{\pi}$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.45\|ST 6.1.45]] | $\tfrac{3}{2}$ |
| [[CAL1 HW 6.1 Questions#ST 6.1.47\|ST 6.1.47]] | $\tfrac{\sqrt{7}}{14}$ |

## ST §6.1 Inverse Functions and Their Derivatives

> [!note] Note
> The facts that the answers use, each under its name.
> - **[[One-to-One Function]]** (definition, textbook p. 412): $f$ is one-to-one if $f(x_1) \ne f(x_2)$ whenever $x_1 \ne x_2$. To show that $f$ is **not** one-to-one, one pair $x_1 \ne x_2$ with $f(x_1) = f(x_2)$ is enough. An increasing or a decreasing function is one-to-one, and $f' > 0$ on an interval makes $f$ increasing there ([[Increasing and Decreasing Test]], §3.3).
> - **[[Horizontal Line Test]]** (p. 412): a function is one-to-one if and only if no horizontal line intersects its graph more than once.
> - **[[Inverse Function]]** (definition, p. 413): for a one-to-one $f$ with domain $A$ and range $B$, $f^{-1}(y) = x \iff f(x) = y$ for $y$ in $B$. The domain of $f^{-1}$ is the range of $f$, and the range of $f^{-1}$ is the domain of $f$.
> - **How to find $f^{-1}$** (p. 414): write $y = f(x)$, solve for $x$ in terms of $y$, then interchange $x$ and $y$. A condition such as $x \ge 0$ chooses the sign of a square root, and the range of $f$ becomes the domain of $f^{-1}$.
> - **Graph of $f^{-1}$** (p. 415): reflect the graph of $f$ about the line $y = x$; $(a, b)$ is on the graph of $f$ $\iff$ $(b, a)$ is on the graph of $f^{-1}$.
> - **[[Derivative of an Inverse Function]]** (p. 416): if $f$ is one-to-one and differentiable and $f'\big(f^{-1}(a)\big) \ne 0$, then $(f^{-1})'(a) = \dfrac{1}{f'\big(f^{-1}(a)\big)}$. In practice: find $b$ with $f(b) = a$, then $(f^{-1})'(a) = \dfrac{1}{f'(b)}$.
> - **[[Fundamental Theorem of Calculus]]**, Part 1 (§4.3): if $f$ is continuous, then $\dfrac{d}{dx}\displaystyle\int_a^x f(t)\,dt = f(x)$.
> - Each answer is written as on an exam paper and ends with a Hence line. In the figures $f$ is blue, $f^{-1}$ red, and $y = x$ gray dashed; in Exercises 5, 7 and 13 the red dashed lines are horizontal lines. A paragraph that starts with \# is a remark and is not part of the answer.

### ST 6.1.3
Question: [[CAL1 HW 6.1 Questions#ST 6.1.3|ST 6.1.3]]

> [!solution] Solution
> $f(2) = 2.0 = f(6)$, but $2 \ne 6$.
> Hence $f$ is not one-to-one.
>
> \# One-to-one means that no value appears twice in the row of $f(x)$. The value $2.0$ appears at $x = 2$ and at $x = 6$, so $f^{-1}(2.0)$ could not decide between $2$ and $6$.

### ST 6.1.5
Question: [[CAL1 HW 6.1 Questions#ST 6.1.5|ST 6.1.5]]

> [!solution] Solution
> ![ST 6.1.5 figure|400](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%205.png)
>
> The horizontal line $y = c$ meets the graph at two points: $f(x_1) = f(x_2) = c$ with $x_1 \ne x_2$.
> Hence, by the Horizontal Line Test, $f$ is not one-to-one.
>
> \# The graph rises to its highest point on the $y$-axis and then falls, so every height a little below the top is reached once on the left and once on the right. One such pair $x_1 \ne x_2$ already breaks the definition.

### ST 6.1.7
Question: [[CAL1 HW 6.1 Questions#ST 6.1.7|ST 6.1.7]]

> [!solution] Solution
> ![ST 6.1.7 figure|400](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%207.png)
>
> The graph falls from left to right ($f$ is decreasing), so every horizontal line meets it at most once.
> Hence, by the Horizontal Line Test, $f$ is one-to-one.
>
> \# Decreasing means $x_1 < x_2 \implies f(x_1) > f(x_2)$, so $f(x_1) \ne f(x_2)$: this is exactly the definition of one-to-one. On the right the graph flattens but keeps falling, so it never returns to a height it had before. Compare Exercise 5, where the graph rises and then falls.

### ST 6.1.13
Question: [[CAL1 HW 6.1 Questions#ST 6.1.13|ST 6.1.13]]

> [!solution] Solution
> $g(0) = 1 - \sin 0 = 1$ and $g(\pi) = 1 - \sin \pi = 1$, but $0 \ne \pi$.
> Hence $g$ is not one-to-one.
>
> ![ST 6.1.13 figure|480](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%2013.png)
>
> \# One pair of inputs with the same output is enough. The graph of $1 - \sin x$ is the sine curve turned upside down and moved up by $1$; because it repeats every $2\pi$, the line $y = 1$ meets it at $x = 0, \pi, 2\pi, \dots$ (red points).

### ST 6.1.17
Question: [[CAL1 HW 6.1 Questions#ST 6.1.17|ST 6.1.17]]

> [!solution] Solution
> **(a)** $f(6) = 17 \iff f^{-1}(17) = 6$. Hence $f^{-1}(17) = 6$.
>
> **(b)** $f^{-1}(3) = 2 \iff f(2) = 3$. Hence $f(2) = 3$.
>
> \# Both parts use only the definition $f^{-1}(y) = x \iff f(x) = y$: the inverse sends each output of $f$ back to its input. Because $f$ is one-to-one, this input is unique, so $f^{-1}$ is defined.

### ST 6.1.19
Question: [[CAL1 HW 6.1 Questions#ST 6.1.19|ST 6.1.19]]

> [!solution] Solution
> $h^{-1}(6) = x \iff h(x) = 6$, where $x \ge 0$. Let $t = \sqrt{x} \ge 0$:
> $$
> x + \sqrt{x} = 6 \implies t^2 + t - 6 = 0 \implies (t + 3)(t - 2) = 0 \implies t = 2 \ \ (t \ge 0) \implies x = 4
> $$
> Check: $h(4) = 4 + 2 = 6$. Hence $h^{-1}(6) = 4$.
>
> \# Instead of finding a formula for $h^{-1}$, solve $h(x) = 6$. The substitution $t = \sqrt{x}$ turns the equation into a quadratic, and $t = -3$ is rejected because $\sqrt{x} \ge 0$. Since $h$ is increasing on $[0, \infty)$ (a sum of two increasing functions), it is one-to-one and $x = 4$ is the only solution.

### ST 6.1.23
Question: [[CAL1 HW 6.1 Questions#ST 6.1.23|ST 6.1.23]]

> [!solution] Solution
> $$
> y = 5 - 4x \implies 4x = 5 - y \implies x = \frac{5 - y}{4}
> $$
> Interchange $x$ and $y$: $y = \dfrac{5 - x}{4}$.
> Hence $f^{-1}(x) = \dfrac{5 - x}{4}$.
>
> ![ST 6.1.23 figure|360](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%2023.png)
>
> \# Check: $f\big(f^{-1}(x)\big) = 5 - 4 \cdot \frac{5 - x}{4} = 5 - (5 - x) = x$. The two lines are reflections of each other about $y = x$: the $y$-intercept $(0, 5)$ of $f$ becomes the $x$-intercept $(5, 0)$ of $f^{-1}$, and they meet on $y = x$ at $(1, 1)$, since $f(1) = 1$.

### ST 6.1.25
Question: [[CAL1 HW 6.1 Questions#ST 6.1.25|ST 6.1.25]]

> [!solution] Solution
> $x \ge 0 \implies x^2 \ge 0 \implies y = 1 - x^2 \le 1$, so the range of $f$ is $(-\infty, 1]$.
> $$
> y = 1 - x^2 \implies x^2 = 1 - y \implies x = \sqrt{1 - y} \qquad (x \ge 0)
> $$
> Interchange $x$ and $y$: $y = \sqrt{1 - x}$.
> Hence $f^{-1}(x) = \sqrt{1 - x}$, $x \le 1$.
>
> ![ST 6.1.25 figure|360](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%2025.png)
>
> \# The condition $x \ge 0$ makes $f$ one-to-one (only the right half of the parabola), and it chooses the sign of the root: $x = -\sqrt{1 - y}$ would give $x \le 0$, outside the domain. The domain of $f^{-1}$ is the range of $f$. Check: $f^{-1}\big(f(x)\big) = \sqrt{1 - (1 - x^2)} = \sqrt{x^2} = \lvert x \rvert = x$ because $x \ge 0$.

### ST 6.1.27
Question: [[CAL1 HW 6.1 Questions#ST 6.1.27|ST 6.1.27]]

> [!solution] Solution
> The domain of $g$ is $x \ge -1$. Since $\sqrt{x + 1} \ge 0$, $y = g(x) \ge 2$.
> $$
> y = 2 + \sqrt{x + 1} \implies y - 2 = \sqrt{x + 1} \implies (y - 2)^2 = x + 1 \implies x = (y - 2)^2 - 1
> $$
> Interchange $x$ and $y$: $y = (x - 2)^2 - 1$.
> Hence $g^{-1}(x) = (x - 2)^2 - 1 = x^2 - 4x + 3$, $x \ge 2$.
>
> ![ST 6.1.27 figure|360](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%2027.png)
>
> \# The condition $x \ge 2$ must be written: on all of $\mathbb{R}$, $(x - 2)^2 - 1$ is a whole parabola, which is not one-to-one, and $g^{-1}$ is only its right half. It comes from the range of $g$, which is $[2, \infty)$. Squaring $y - 2 = \sqrt{x + 1}$ loses nothing because both sides are $\ge 0$.

### ST 6.1.29
Question: [[CAL1 HW 6.1 Questions#ST 6.1.29|ST 6.1.29]]

> [!solution] Solution
> Let $f(x) = \big(2 + \sqrt[3]{x}\,\big)^{5}$.
> $$
> y = \big(2 + \sqrt[3]{x}\,\big)^{5} \implies \sqrt[5]{y} = 2 + \sqrt[3]{x} \implies \sqrt[3]{x} = \sqrt[5]{y} - 2 \implies x = \big(\sqrt[5]{y} - 2\big)^{3}
> $$
> Interchange $x$ and $y$: $y = \big(\sqrt[5]{x} - 2\big)^{3}$.
> Hence $f^{-1}(x) = \big(\sqrt[5]{x} - 2\big)^{3}$ for all real $x$.
>
> ![ST 6.1.29 figure|360](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%2029.png)
>
> \# $f$ is built in three steps: take $\sqrt[3]{x}$, add $2$, raise to the 5th power. The inverse undoes them in reverse order: take the 5th root, subtract $2$, cube. Odd roots and odd powers are defined and one-to-one on all of $\mathbb{R}$, so no step needs a condition. Check: $f(1) = 3^5 = 243$ and $f^{-1}(243) = (3 - 2)^3 = 1$.

### ST 6.1.33
Question: [[CAL1 HW 6.1 Questions#ST 6.1.33|ST 6.1.33]]

> [!solution] Solution
> ![ST 6.1.33 figure|400](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%2033.png)
>
> Reflect the graph of $f$ about $y = x$: each corner point $(a, b)$ read from the grid becomes $(b, a)$.
>
> | Graph | Corner points | | | |
> | --- | --- | --- | --- | --- |
> | $f$ | $(-1, -2)$ | $(1, -1)$ | $(2, 2)$ | $(3, 3)$ |
> | $f^{-1}$ | $(-2, -1)$ | $(-1, 1)$ | $(2, 2)$ | $(3, 3)$ |
>
> Join the points of $f^{-1}$ in order with line segments (red).
>
> \# Swapping the coordinates turns each slope into its reciprocal: $\tfrac{1}{2} \to 2$, $3 \to \tfrac{1}{3}$, $1 \to 1$. Points on the line $y = x$, such as $(2, 2)$ and $(3, 3)$, do not move, so the last segment belongs to both graphs (red and blue dashes).

### ST 6.1.34
Question: [[CAL1 HW 6.1 Questions#ST 6.1.34|ST 6.1.34]]

> [!solution] Solution
> ![ST 6.1.34 figure|400](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%2034.png)
>
> Reflect the graph of $f$ about $y = x$, point by point $(a, b) \to (b, a)$:
> - $(0, 1) \to (1, 0)$ and $(2, 0) \to (0, 2)$;
> - $f$ is decreasing, so $f^{-1}$ is decreasing too;
> - $f$ has a horizontal tangent at $(0, 1)$, so $f^{-1}$ has a vertical tangent at $(1, 0)$.
>
> \# Reflecting about $y = x$ swaps $x$ and $y$, so a slope $m$ becomes $\tfrac{1}{m}$, and a horizontal tangent (slope $0$) becomes a vertical one. The two graphs cross on the line $y = x$. Only $(0, 1)$ and $(2, 0)$ can be read exactly from the given graph; the rest of the sketch follows its shape.

### ST 6.1.35
Question: [[CAL1 HW 6.1 Questions#ST 6.1.35|ST 6.1.35]]

> [!solution] Solution
> **(a)** $0 \le x \le 1 \implies 0 \le 1 - x^2 \le 1 \implies 0 \le y \le 1$.
> $$
> y = \sqrt{1 - x^2} \implies y^2 = 1 - x^2 \implies x^2 = 1 - y^2 \implies x = \sqrt{1 - y^2} \qquad (x \ge 0)
> $$
> Interchange $x$ and $y$: $y = \sqrt{1 - x^2}$.
> Hence $f^{-1}(x) = \sqrt{1 - x^2}$, $0 \le x \le 1$, that is, $f^{-1} = f$.
>
> **(b)** $y = \sqrt{1 - x^2} \iff x^2 + y^2 = 1$ and $y \ge 0$. With $0 \le x \le 1$, the graph of $f$ is the quarter of the unit circle in the first quadrant.
> It is symmetric about $y = x$: $(a, b)$ on it $\implies a^2 + b^2 = 1$ with $a, b \ge 0$ $\implies b^2 + a^2 = 1 \implies (b, a)$ on it.
> Hence reflecting the graph about $y = x$ gives the same graph, so $f^{-1} = f$.
>
> ![ST 6.1.35 figure|360](../Attachments/CAL1%20HW%206.1%20Solutions%20fig%2035.png)
>
> \# The graph of $f^{-1}$ is always the reflection of the graph of $f$ about $y = x$, so a graph that is its own mirror image gives $f^{-1} = f$. Check: $f\big(f(x)\big) = \sqrt{1 - (1 - x^2)} = \sqrt{x^2} = x$ for $0 \le x \le 1$.

### ST 6.1.41
Question: [[CAL1 HW 6.1 Questions#ST 6.1.41|ST 6.1.41]]

> [!solution] Solution
> $f(0) = 5 \implies f^{-1}(5) = 0$.
> $f'(x) = 9x^2 + 8x + 6$, $f'(0) = 6 \ne 0$.
> $$
> (f^{-1})'(5) = \frac{1}{f'\big(f^{-1}(5)\big)} = \frac{1}{f'(0)} = \frac{1}{6}
> $$
> Hence $(f^{-1})'(5) = \tfrac{1}{6}$.
>
> \# The key step is to find $f^{-1}(5)$ without a formula for $f^{-1}$: look for $b$ with $f(b) = 5$, here $b = 0$ because the constant term of $f$ is $5$. $f$ is one-to-one: $f'(x) = 9x^2 + 8x + 6 > 0$ for all $x$ (discriminant $8^2 - 4 \cdot 9 \cdot 6 = -152 < 0$), so $f$ is increasing.

### ST 6.1.43
Question: [[CAL1 HW 6.1 Questions#ST 6.1.43|ST 6.1.43]]

> [!solution] Solution
> $f(0) = 3 + 0 + \tan 0 = 3 \implies f^{-1}(3) = 0$.
> $f'(x) = 2x + \dfrac{\pi}{2}\sec^2\dfrac{\pi x}{2}$, $f'(0) = 0 + \dfrac{\pi}{2} \cdot 1 = \dfrac{\pi}{2} \ne 0$.
> $$
> (f^{-1})'(3) = \frac{1}{f'\big(f^{-1}(3)\big)} = \frac{1}{f'(0)} = \frac{2}{\pi}
> $$
> Hence $(f^{-1})'(3) = \tfrac{2}{\pi}$.
>
> \# Chain Rule: $\frac{d}{dx}\tan\frac{\pi x}{2} = \sec^2\frac{\pi x}{2} \cdot \frac{\pi}{2}$. The exercise assumes that $f^{-1}$ exists, and indeed $f'(x) > 0$ on $(-1, 1)$: with $u = \tfrac{\pi x}{2}$, $\lvert \tan u \rvert \ge \lvert u \rvert$ for $\lvert u \rvert < \tfrac{\pi}{2}$ gives $\sec^2 u = 1 + \tan^2 u \ge 1 + u^2$, so $f'(x) \ge \tfrac{\pi^3}{8}x^2 + 2x + \tfrac{\pi}{2}$, a quadratic with discriminant $4 - \tfrac{\pi^4}{4} < 0$. Hence $f$ is increasing, so one-to-one.

### ST 6.1.45
Question: [[CAL1 HW 6.1 Questions#ST 6.1.45|ST 6.1.45]]

> [!solution] Solution
> $f(4) = 5 \implies f^{-1}(5) = 4$.
> $$
> (f^{-1})'(5) = \frac{1}{f'\big(f^{-1}(5)\big)} = \frac{1}{f'(4)} = \frac{1}{2/3} = \frac{3}{2}
> $$
> Hence $(f^{-1})'(5) = \tfrac{3}{2}$.
>
> \# The tangent line to $f$ at $(4, 5)$ has slope $\tfrac{2}{3}$; reflected about $y = x$ it becomes the tangent line to $f^{-1}$ at $(5, 4)$, with the reciprocal slope $\tfrac{3}{2}$. The formula needs $f'(4) \ne 0$, which holds.

### ST 6.1.47
Question: [[CAL1 HW 6.1 Questions#ST 6.1.47|ST 6.1.47]]

> [!solution] Solution
> $f(3) = \int_3^3 \sqrt{1 + t^3}\,dt = 0 \implies f^{-1}(0) = 3$.
> $f'(x) = \sqrt{1 + x^3}$ (Fundamental Theorem of Calculus, Part 1), $f'(3) = \sqrt{28} = 2\sqrt{7} \ne 0$.
> $$
> (f^{-1})'(0) = \frac{1}{f'\big(f^{-1}(0)\big)} = \frac{1}{f'(3)} = \frac{1}{2\sqrt{7}} = \frac{\sqrt{7}}{14}
> $$
> Hence $(f^{-1})'(0) = \tfrac{\sqrt{7}}{14}$.
>
> \# Here $a = 0$ is an output of $f$, and an integral from $3$ to $x$ is $0$ when $x = 3$. The Fundamental Theorem applies because $\sqrt{1 + t^3}$ is continuous on $[-1, \infty)$, where $1 + t^3 \ge 0$; there $f'(x) = \sqrt{1 + x^3} > 0$ for $x > -1$, so $f$ is increasing and one-to-one.
