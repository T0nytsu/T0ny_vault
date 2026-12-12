---
course: [CAL1]
semester: "115-1"
chapter: ["4.1"]
tags: [calculus, homework, solutions, integrals]
source:
  - "Own solutions; computations checked with sympy"
  - "Stewart, Calculus, §4.1, pp. 306-308, scanned PDF (right endpoints, Definition 2, sigma notation, Example 3)"
created: 2026-12-12
questions: "[[CAL1 HW 4.1 Questions]]"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
## Answer Key

| Exercise | Answer |
| --- | --- |
| [[CAL1 HW 4.1 Questions#ST 4.1.17\|ST 4.1.17]] | $A = \lim_{n \to \infty} \sum_{i=1}^{n} \left[2 + \sin^2\Big(\tfrac{i\pi}{n}\Big)\right]\tfrac{\pi}{n}$ |
| [[CAL1 HW 4.1 Questions#ST 4.1.19\|ST 4.1.19]] | $A = \lim_{n \to \infty} \sum_{i=1}^{n} \Big(1 + \tfrac{4i}{n}\Big)\sqrt{\Big(1 + \tfrac{4i}{n}\Big)^3 + 8}\cdot\tfrac{4}{n}$ |
| [[CAL1 HW 4.1 Questions#ST 4.1.21\|ST 4.1.21]] | The region under $y = \tfrac{1}{1 + x}$ from $x = 0$ to $x = 2$ (or under $y = \tfrac{1}{x}$ from $x = 1$ to $x = 3$) |
| [[CAL1 HW 4.1 Questions#ST 4.1.23\|ST 4.1.23]] | The region under $y = \tan x$ from $x = 0$ to $x = \tfrac{\pi}{4}$ |

## ST §4.1 The Area and Distance Problems

> [!note] Note
> The facts that the answers use, each under its name.
> - **Right endpoints** (p. 306): divide $[a, b]$ into $n$ strips of width $\Delta x = \dfrac{b - a}{n}$. The right endpoints are $x_i = a + i\,\Delta x$, so $x_0 = a$ and $x_n = b$. The sum $R_n = \sum_{i=1}^{n} f(x_i)\,\Delta x$ is a [[Riemann Sum]] with right endpoints (§4.2).
> - **Definition 2** (p. 307): the area $A$ of the region $S$ that lies under the graph of the continuous function $f$ is $A = \lim_{n \to \infty} R_n = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i)\,\Delta x$.
> - **Reading a limit backwards** (Exercises 20–23): write each term of the sum as $f(x_i) \cdot \Delta x$. Then $\Delta x = \dfrac{b - a}{n}$ gives the length $b - a$, the form $x_i = a + i\,\Delta x$ gives $a$, and what is done to $x_i$ is $f$.
> - Each answer is written as on an exam paper and ends with a Hence line. In the figures the region is light blue and the rectangles of $R_4$ are red. A paragraph that starts with \# is a remark and is not part of the answer.

### ST 4.1.17
Question: [[CAL1 HW 4.1 Questions#ST 4.1.17|ST 4.1.17]]

> [!solution] Solution
> $f(x) = 2 + \sin^2 x$ is continuous on $[0, \pi]$, and $f(x) \ge 2 > 0$.
> $$
> \Delta x = \frac{\pi - 0}{n} = \frac{\pi}{n}, \quad x_i = 0 + i\,\Delta x = \frac{i\pi}{n}, \quad f(x_i) = 2 + \sin^2\Big(\frac{i\pi}{n}\Big)
> $$
> Hence, by Definition 2,
> $$
> A = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i)\,\Delta x = \lim_{n \to \infty} \sum_{i=1}^{n} \left[2 + \sin^2\Big(\frac{i\pi}{n}\Big)\right]\frac{\pi}{n}.
> $$
>
> \# The recipe of Definition 2: $\Delta x$ from the length of the interval, the right endpoints $x_i = a + i\,\Delta x$, then put $x_i$ into $f$. Check the last endpoint: $x_n = \tfrac{n\pi}{n} = \pi = b$. $\Delta x = \tfrac{\pi}{n}$ does not depend on $i$, so it may also stand in front of the sum, $A = \lim_{n \to \infty} \tfrac{\pi}{n}\sum_{i=1}^{n} \left[2 + \sin^2\big(\tfrac{i\pi}{n}\big)\right]$, as in Example 3. Definition 2 needs $f$ continuous, and $f > 0$ makes the region lie above the $x$-axis.

### ST 4.1.19
Question: [[CAL1 HW 4.1 Questions#ST 4.1.19|ST 4.1.19]]

> [!solution] Solution
> $f(x) = x\sqrt{x^3 + 8}$ is continuous on $[1, 5]$ ($x^3 + 8 > 0$ there), and $f(x) > 0$ there.
> $$
> \begin{aligned}
> &\Delta x = \frac{5 - 1}{n} = \frac{4}{n}, \quad x_i = 1 + i\,\Delta x = 1 + \frac{4i}{n} \\
> &f(x_i) = \Big(1 + \frac{4i}{n}\Big)\sqrt{\Big(1 + \frac{4i}{n}\Big)^3 + 8}
> \end{aligned}
> $$
> Hence, by Definition 2,
> $$
> A = \lim_{n \to \infty} \sum_{i=1}^{n} \Big(1 + \frac{4i}{n}\Big)\sqrt{\Big(1 + \frac{4i}{n}\Big)^3 + 8}\cdot\frac{4}{n}.
> $$
>
> \# The interval starts at $a = 1$, so $x_i = 1 + \tfrac{4i}{n}$, not $\tfrac{4i}{n}$: check $x_n = 1 + 4 = 5 = b$. Every $x$ in $f$ becomes the same $x_i$, the one inside the cube as well.

### ST 4.1.21
Question: [[CAL1 HW 4.1 Questions#ST 4.1.21|ST 4.1.21]]

> [!solution] Solution
> Read the sum as $\sum_{i=1}^{n} f(x_i)\,\Delta x$:
> $$
> \begin{aligned}
> &\frac{2}{n}\,\frac{1}{1 + (2i/n)} = \underbrace{\frac{1}{1 + \frac{2i}{n}}}_{f(x_i)} \cdot \underbrace{\frac{2}{n}}_{\Delta x} \\
> &\Delta x = \frac{2}{n} = \frac{b - a}{n} \implies b - a = 2, \qquad x_i = \frac{2i}{n} = 0 + i\,\Delta x \implies a = 0,\ b = 2 \\
> &f(x_i) = \frac{1}{1 + x_i} \implies f(x) = \frac{1}{1 + x}
> \end{aligned}
> $$
> $f(x) = \dfrac{1}{1 + x}$ is continuous and positive on $[0, 2]$, so by Definition 2 the limit is the area under its graph from $0$ to $2$.
>
> Hence the region is the one under the curve $y = \dfrac{1}{1 + x}$ and above the $x$-axis, from $x = 0$ to $x = 2$.
>
> ![ST 4.1.21 figure|440](../Attachments/CAL1%20HW%204.1%20Solutions%20fig%2021.png)
>
> \# The figure shows the region and the four rectangles of $R_4$ ($\Delta x = \tfrac{1}{2}$, heights at the right endpoints); as $n \to \infty$ their total area tends to the area of the region. The answer is not unique: with $a = 1$, $x_i = 1 + \tfrac{2i}{n}$ and $f(x) = \tfrac{1}{x}$ give the same terms, so the region under $y = \tfrac{1}{x}$ from $x = 1$ to $x = 3$ also works. It is the first region moved $1$ to the right.

### ST 4.1.23
Question: [[CAL1 HW 4.1 Questions#ST 4.1.23|ST 4.1.23]]

> [!solution] Solution
> Read the sum as $\sum_{i=1}^{n} f(x_i)\,\Delta x$:
> $$
> \begin{aligned}
> &\frac{\pi}{4n}\tan\frac{i\pi}{4n} = \underbrace{\tan\Big(i \cdot \frac{\pi}{4n}\Big)}_{f(x_i)} \cdot \underbrace{\frac{\pi}{4n}}_{\Delta x} \\
> &\Delta x = \frac{\pi}{4n}, \qquad x_i = i \cdot \frac{\pi}{4n} = 0 + i\,\Delta x \implies a = 0,\ b = x_n = \frac{\pi}{4} \\
> &f(x_i) = \tan x_i \implies f(x) = \tan x
> \end{aligned}
> $$
> $\tan x$ is continuous on $[0, \tfrac{\pi}{4}]$ ($\cos x > 0$ there) and $\tan x \ge 0$ there, so by Definition 2 the limit is the area under its graph from $0$ to $\tfrac{\pi}{4}$.
>
> Hence the region is the one under the curve $y = \tan x$ and above the $x$-axis, from $x = 0$ to $x = \tfrac{\pi}{4}$.
>
> ![ST 4.1.23 figure|360](../Attachments/CAL1%20HW%204.1%20Solutions%20fig%2023.png)
>
> \# The same $\tfrac{\pi}{4n}$ appears twice: once as the width $\Delta x$ and once as the step in $x_i = i\,\Delta x$. That is the sign that $a = 0$. Then $b$ is the last endpoint, $x_n = n \cdot \tfrac{\pi}{4n} = \tfrac{\pi}{4}$, which agrees with $\Delta x = \tfrac{b - a}{n} = \tfrac{\pi/4}{n}$.
