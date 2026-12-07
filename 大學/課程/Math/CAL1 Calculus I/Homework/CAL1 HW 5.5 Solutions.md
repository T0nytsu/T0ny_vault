---
course: [CAL1]
semester: "115-1"
chapter: ["5.5"]
tags: [calculus, homework, solutions, integrals]
source:
  - "Own solutions; computations checked with sympy"
  - "Stewart, Calculus, §5.5, pp. 401-403, scanned PDF (the average value of a function, the Mean Value Theorem for Integrals, Examples 1-3)"
created: 2026-12-01
questions: "[[CAL1 HW 5.5 Questions]]"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
## Answer Key

| Exercise | Answer |
| --- | --- |
| [[CAL1 HW 5.5 Questions#ST 5.5.1\|ST 5.5.1]] | $7$ |
| [[CAL1 HW 5.5 Questions#ST 5.5.3\|ST 5.5.3]] | $\tfrac{6}{\pi} \approx 1.91$ |
| [[CAL1 HW 5.5 Questions#ST 5.5.7\|ST 5.5.7]] | $\tfrac{2}{5\pi} \approx 0.127$ |
| [[CAL1 HW 5.5 Questions#ST 5.5.13\|ST 5.5.13]] | Proof (Mean Value Theorem for Integrals: $f(c) = \tfrac{8}{2} = 4$) |
| [[CAL1 HW 5.5 Questions#ST 5.5.15\|ST 5.5.15]] | $\tfrac{9}{8}$ |
| [[CAL1 HW 5.5 Questions#ST 5.5.17\|ST 5.5.17]] | $10 + \tfrac{8}{\pi} \approx 12.5$ °C |
| [[CAL1 HW 5.5 Questions#ST 5.5.19\|ST 5.5.19]] | $6$ kg/m |
| [[CAL1 HW 5.5 Questions#ST 5.5.23\|ST 5.5.23]] | Proof: $f$ lies above its tangent line at $\tfrac{a + b}{2}$, and the tangent line has average value $f\big(\tfrac{a + b}{2}\big)$ |
| [[CAL1 HW 5.5 Questions#ST 5.5.24\|ST 5.5.24]] | Proof: $\int_a^b f = \int_a^c f + \int_c^b f$ |
| [[CAL1 HW 5.5 Questions#ST 5.5.25\|ST 5.5.25]] | Proof: $f_{\mathrm{avg}}[a, a + h] = f(c_h)$ with $a \le c_h \le a + h$, then continuity of $f$ at $a$ |

## ST §5.5 Average Value of a Function

> [!note] Note
> The facts that the answers use, each under its name.
> - **[[Average Value of a Function|Average value]]** (textbook p. 401): the average value of $f$ on $[a, b]$ is $f_{\mathrm{avg}} = \dfrac{1}{b - a}\displaystyle\int_a^b f(x)\,dx$. For a positive function: area divided by width is the average height.
> - **[[Mean Value Theorem for Integrals]]** (p. 402): if $f$ is continuous on $[a, b]$, then there is a number $c$ in $[a, b]$ such that $f(c) = f_{\mathrm{avg}}$, that is, $\int_a^b f(x)\,dx = f(c)(b - a)$.
> - **[[Definite Integral|The integral as net area]]** (§4.2): $\int_a^b f$ is the area above the $x$-axis minus the area below it. For a graph made of line segments, it is a sum of triangles, rectangles and trapezoids.
> - **[[Properties of the Definite Integral]]** (§4.2): $\int_a^c f + \int_c^b f = \int_a^b f$. **[[Comparison Properties of the Integral]]**: if $f(x) \ge g(x)$ on $[a, b]$, then $\int_a^b f \ge \int_a^b g$; if $m \le f(x)$ on $[a, b]$, then $\int_a^b f \ge m(b - a)$.
> - **[[Concavity]]** (§3.3): $f$ is concave upward on $I$ if its graph lies above all of its tangents on $I$.
> - **Limit of a composite** (§1.8, Theorem 8): $f$ continuous at $b$, $\lim_{x \to a} g(x) = b$ $\implies$ $\lim_{x \to a} f(g(x)) = f(b)$. **[[Squeeze Theorem]]**: if $f(x) \le g(x) \le h(x)$ near $a$ and $\lim f = \lim h = L$, then $\lim g = L$.
> - **[[Substitution Rule]]** for definite integrals (§4.5), for Exercise 7. **Antiderivatives**: $\sin kt \to -\tfrac{1}{k}\cos kt$, $\cos x \to \sin x$, $(x + 1)^{-1/2} \to 2(x + 1)^{1/2}$.
> - Each answer is written as on an exam paper: $b - a$, the integral, the computation, then the conclusion on a Hence line. In each figure the red dashed line is the average value, and the shaded region is the area under the graph (red where it counts negatively); the rectangle under the dashed line has the same net area. A paragraph that starts with \# is a remark and is not part of the answer.

### ST 5.5.1
Question: [[CAL1 HW 5.5 Questions#ST 5.5.1|ST 5.5.1]]

> [!solution] Solution
> ![ST 5.5.1 figure|400](../Attachments/CAL1%20HW%205.5%20Solutions%20fig%201.png)
>
> $a = -1$, $b = 2$, $b - a = 3$.
> $$
> f_{\mathrm{avg}} = \frac{1}{3}\int_{-1}^{2} (3x^2 + 8x)\,dx = \frac{1}{3}\Big[x^3 + 4x^2\Big]_{-1}^{2} = \frac{1}{3}\big[(8 + 16) - (-1 + 4)\big] = \frac{1}{3} \cdot 21 = 7
> $$
> Hence $f_{\mathrm{avg}} = 7$.
>
> \# $3x^2 + 8x = x(3x + 8) < 0$ on $(-1, 0)$, so that part of the area (red) is subtracted. The rectangle with base $[-1, 2]$ and height $7$ has area $21$, the same as the net area under the graph.

### ST 5.5.3
Question: [[CAL1 HW 5.5 Questions#ST 5.5.3|ST 5.5.3]]

> [!solution] Solution
> ![ST 5.5.3 figure|400](../Attachments/CAL1%20HW%205.5%20Solutions%20fig%203.png)
>
> $b - a = \tfrac{\pi}{2} - \big(-\tfrac{\pi}{2}\big) = \pi$.
> $$
> g_{\mathrm{avg}} = \frac{1}{\pi}\int_{-\pi/2}^{\pi/2} 3\cos x\,dx = \frac{3}{\pi}\Big[\sin x\Big]_{-\pi/2}^{\pi/2} = \frac{3}{\pi}\big[1 - (-1)\big] = \frac{6}{\pi}
> $$
> Hence $g_{\mathrm{avg}} = \tfrac{6}{\pi} \approx 1.91$.
>
> \# The length of the interval is $\pi$, not $\tfrac{\pi}{2}$. Since $3\cos x$ is even, $\int_{-\pi/2}^{\pi/2} 3\cos x\,dx = 2\int_0^{\pi/2} 3\cos x\,dx = 6$ as well.

### ST 5.5.7
Question: [[CAL1 HW 5.5 Questions#ST 5.5.7|ST 5.5.7]]

> [!solution] Solution
> ![ST 5.5.7 figure|400](../Attachments/CAL1%20HW%205.5%20Solutions%20fig%207.png)
>
> Let $u = \cos x$. Then $du = -\sin x\,dx$. When $x = 0$, $u = 1$; when $x = \pi$, $u = -1$.
> $$
> \int_0^{\pi} \cos^4 x\,\sin x\,dx = \int_1^{-1} u^4\,(-du) = \int_{-1}^{1} u^4\,du = \Big[\frac{u^5}{5}\Big]_{-1}^{1} = \frac{1}{5} - \Big(-\frac{1}{5}\Big) = \frac{2}{5}
> $$
> $$
> h_{\mathrm{avg}} = \frac{1}{\pi - 0} \cdot \frac{2}{5} = \frac{2}{5\pi}
> $$
> Hence $h_{\mathrm{avg}} = \tfrac{2}{5\pi} \approx 0.127$.
>
> \# The minus sign from $du = -\sin x\,dx$ is removed by swapping the limits $1$ and $-1$. Check: $\frac{d}{dx}\big(-\tfrac{1}{5}\cos^5 x\big) = \cos^4 x\,\sin x$, and $\big[-\tfrac{1}{5}\cos^5 x\big]_0^{\pi} = \tfrac{1}{5} + \tfrac{1}{5} = \tfrac{2}{5}$.

### ST 5.5.13
Question: [[CAL1 HW 5.5 Questions#ST 5.5.13|ST 5.5.13]]

> [!proof] Proof
> Since $f$ is continuous on $[1, 3]$, the Mean Value Theorem for Integrals gives a number $c$ in $[1, 3]$ such that
> $$
> f(c) = f_{\mathrm{avg}} = \frac{1}{3 - 1}\int_1^3 f(x)\,dx = \frac{8}{2} = 4.
> $$
> Hence $f$ takes on the value $4$ at least once on $[1, 3]$, namely at $x = c$. $\blacksquare$
>
> \# The number $4$ is the average value of $f$ on $[1, 3]$, and a continuous function takes on its average value. Continuity is needed: the step function equal to $2$ on $[1, 2)$ and $6$ on $[2, 3]$ has $\int_1^3 f(x)\,dx = 2 + 6 = 8$ but never equals $4$.

### ST 5.5.15
Question: [[CAL1 HW 5.5 Questions#ST 5.5.15|ST 5.5.15]]

> [!solution] Solution
> ![ST 5.5.15 figure|460](../Attachments/CAL1%20HW%205.5%20Solutions%20fig%2015.png)
>
> From the graph, $f$ consists of line segments joining $(0, -1)$, $(1, 0)$, $(2, 1)$, $(3, 0)$, $(4, 2)$, $(6, 2)$, $(7, 1)$, $(8, 3)$. The integral is the net area:
>
> | Interval | Region | Signed area |
> | --- | --- | --- |
> | $[0, 1]$ | triangle below the $x$-axis, base $1$, height $1$ | $-\tfrac{1}{2}$ |
> | $[1, 2]$ | triangle, base $1$, height $1$ | $\tfrac{1}{2}$ |
> | $[2, 3]$ | triangle, base $1$, height $1$ | $\tfrac{1}{2}$ |
> | $[3, 4]$ | triangle, base $1$, height $2$ | $1$ |
> | $[4, 6]$ | rectangle, $2 \times 2$ | $4$ |
> | $[6, 7]$ | trapezoid, width $1$, heights $2$ and $1$ | $\tfrac{3}{2}$ |
> | $[7, 8]$ | trapezoid, width $1$, heights $1$ and $3$ | $2$ |
>
> $$
> \int_0^8 f(x)\,dx = -\frac{1}{2} + \frac{1}{2} + \frac{1}{2} + 1 + 4 + \frac{3}{2} + 2 = 9, \qquad f_{\mathrm{avg}} = \frac{1}{8 - 0} \cdot 9 = \frac{9}{8}
> $$
> Hence $f_{\mathrm{avg}} = \tfrac{9}{8}$.
>
> \# The piece below the axis on $[0, 1]$ counts negatively and cancels the triangle on $[1, 2]$. A trapezoid has area (width) $\times$ (average of the two heights): $1 \cdot \tfrac{2 + 1}{2} = \tfrac{3}{2}$ and $1 \cdot \tfrac{1 + 3}{2} = 2$.

### ST 5.5.17
Question: [[CAL1 HW 5.5 Questions#ST 5.5.17|ST 5.5.17]]

> [!solution] Solution
> ![ST 5.5.17 figure|440](../Attachments/CAL1%20HW%205.5%20Solutions%20fig%2017.png)
>
> From 9 AM to 9 PM: $0 \le t \le 12$, $b - a = 12$.
> $$
> \begin{aligned}
> T_{\mathrm{avg}} &= \frac{1}{12}\int_0^{12} \Big(10 + 4\sin\frac{\pi t}{12}\Big)\,dt = \frac{1}{12}\Big[10t - \frac{48}{\pi}\cos\frac{\pi t}{12}\Big]_0^{12} \\
> &= \frac{1}{12}\Big[\Big(120 - \frac{48}{\pi}\cos\pi\Big) - \Big(0 - \frac{48}{\pi}\cos 0\Big)\Big] = \frac{1}{12}\Big(120 + \frac{96}{\pi}\Big) = 10 + \frac{8}{\pi}
> \end{aligned}
> $$
> Hence the average temperature is $10 + \tfrac{8}{\pi} \approx 12.5$ °C.
>
> \# $\int 4\sin\frac{\pi t}{12}\,dt = 4 \cdot \big(-\tfrac{12}{\pi}\big)\cos\frac{\pi t}{12} = -\tfrac{48}{\pi}\cos\frac{\pi t}{12}$. On $(0, 12)$ the sine is positive (the temperature rises to $14$ °C at 3 PM, $t = 6$, and falls back to $10$ °C at 9 PM), so the average is above $10$ °C.

### ST 5.5.19
Question: [[CAL1 HW 5.5 Questions#ST 5.5.19|ST 5.5.19]]

> [!solution] Solution
> ![ST 5.5.19 figure|400](../Attachments/CAL1%20HW%205.5%20Solutions%20fig%2019.png)
>
> Density $\rho(x) = \dfrac{12}{\sqrt{x + 1}}$, $0 \le x \le 8$, $b - a = 8$.
> $$
> \rho_{\mathrm{avg}} = \frac{1}{8}\int_0^8 \frac{12}{\sqrt{x + 1}}\,dx = \frac{12}{8}\Big[2\sqrt{x + 1}\Big]_0^8 = \frac{3}{2}\,(2 \cdot 3 - 2 \cdot 1) = 6
> $$
> Hence the average density of the rod is $6$ kg/m.
>
> \# $\frac{d}{dx}\,2\sqrt{x + 1} = \frac{1}{\sqrt{x + 1}}$. The integral $\int_0^8 \rho(x)\,dx = 48$ kg is the mass of the rod, so the average density is mass divided by length: $\tfrac{48}{8} = 6$.

### ST 5.5.23
Question: [[CAL1 HW 5.5 Questions#ST 5.5.23|ST 5.5.23]]

> [!proof] Proof
> ![ST 5.5.23 figure|360](../Attachments/CAL1%20HW%205.5%20Solutions%20fig%2023.png)
>
> Since $f$ has a tangent line at every point of $[a, b]$, $f$ is differentiable, hence continuous, on $[a, b]$. Let $m = \tfrac{a + b}{2}$ and let
> $$
> L(x) = f(m) + f'(m)(x - m)
> $$
> be the tangent line at $m$ (red in the diagram).
>
> The area under $L$ equals the area of the rectangle with base $[a, b]$ and height $f(m)$. Since $b - m = m - a = \tfrac{b - a}{2}$,
> $$
> \int_a^b (x - m)\,dx = \Big[\frac{(x - m)^2}{2}\Big]_a^b = \frac{(b - m)^2 - (a - m)^2}{2} = 0,
> $$
> so $\int_a^b L(x)\,dx = f(m)(b - a) + f'(m) \cdot 0 = f(m)(b - a)$. In the diagram, the two red triangles are congruent: what $L$ loses on $[a, m]$ it gains on $[m, b]$.
>
> The graph of $f$ lies above $L$. Since $f$ is concave upward on $[a, b]$, its graph lies above its tangent line at $m$ and touches it only at $(m, f(m))$: $g(x) := f(x) - L(x) > 0$ for $x \ne m$ in $[a, b]$. The function $g$ is continuous and $g(b) > 0$, so there is a $\delta$ with $0 < \delta < b - m$ such that $g(x) > \tfrac{1}{2}g(b)$ for $b - \delta \le x \le b$. By the comparison properties,
> $$
> \int_a^b g(x)\,dx = \int_a^{b - \delta} g(x)\,dx + \int_{b - \delta}^{b} g(x)\,dx \ge 0 + \tfrac{1}{2}g(b)\,\delta > 0.
> $$
> Hence $\int_a^b f(x)\,dx > \int_a^b L(x)\,dx = f(m)(b - a)$. Dividing by $b - a > 0$,
> $$
> f_{\mathrm{avg}} = \frac{1}{b - a}\int_a^b f(x)\,dx > f(m) = f\Big(\frac{a + b}{2}\Big). \qquad \blacksquare
> $$
>
> \# In the diagram: the area under $f$ is the area under $L$ (the rectangle, by the congruent triangles) plus the blue region between $f$ and $L$, which is positive. "Lies above" is read as in the textbook's figures: the graph meets a tangent line only at the point of tangency. If one only knew $f \ge L$ (a straight line is the extreme case), the same argument would give $f_{\mathrm{avg}} \ge f\big(\tfrac{a + b}{2}\big)$, with equality for a linear $f$.

### ST 5.5.24
Question: [[CAL1 HW 5.5 Questions#ST 5.5.24|ST 5.5.24]]

> [!proof] Proof
> Let $f$ be integrable on $[a, b]$ (for example, continuous), as the averages require. Since $a < c < b$, $c - a > 0$ and $b - c > 0$, so $f_{\mathrm{avg}}[a, c]$ and $f_{\mathrm{avg}}[c, b]$ are defined. Then
> $$
> \begin{aligned}
> &\Big(\frac{c - a}{b - a}\Big) f_{\mathrm{avg}}[a, c] + \Big(\frac{b - c}{b - a}\Big) f_{\mathrm{avg}}[c, b] \\
> &\qquad = \frac{c - a}{b - a} \cdot \frac{1}{c - a}\int_a^c f(x)\,dx + \frac{b - c}{b - a} \cdot \frac{1}{b - c}\int_c^b f(x)\,dx && \text{(definition of the average value)} \\
> &\qquad = \frac{1}{b - a}\Big(\int_a^c f(x)\,dx + \int_c^b f(x)\,dx\Big) && \text{(\(c - a \ne 0\), \(b - c \ne 0\) cancel)} \\
> &\qquad = \frac{1}{b - a}\int_a^b f(x)\,dx && \text{(\(\int_a^c + \int_c^b = \int_a^b\))} \\
> &\qquad = f_{\mathrm{avg}}[a, b]. && \text{(definition of the average value)} \qquad \blacksquare
> \end{aligned}
> $$
>
> \# $f_{\mathrm{avg}}[a, b]$ is a weighted average of the averages on the two pieces, each weighted by the fraction of $[a, b]$ that its piece covers; the weights $\tfrac{c - a}{b - a} + \tfrac{b - c}{b - a} = 1$. For $c = \tfrac{a + b}{2}$ it is the plain mean of the two averages.

### ST 5.5.25
Question: [[CAL1 HW 5.5 Questions#ST 5.5.25|ST 5.5.25]]

> [!proof] Proof
> Let $f$ be continuous on $[a, a + h_0]$ for some $h_0 > 0$. For each $h$ with $0 < h \le h_0$, $f$ is continuous on $[a, a + h]$, so by the Mean Value Theorem for Integrals there is a number $c_h$ in $[a, a + h]$ such that
> $$
> f_{\mathrm{avg}}[a, a + h] = f(c_h).
> $$
> Since $a \le c_h \le a + h$ and $\lim_{h \to 0^+} a = \lim_{h \to 0^+} (a + h) = a$, the Squeeze Theorem gives $\lim_{h \to 0^+} c_h = a$. Since $f$ is continuous at $a$, the limit of a composite gives
> $$
> \lim_{h \to 0^+} f_{\mathrm{avg}}[a, a + h] = \lim_{h \to 0^+} f(c_h) = f\Big(\lim_{h \to 0^+} c_h\Big) = f(a). \qquad \blacksquare
> $$
>
> \# $c_h$ depends on $h$, which is why its limit needs the Squeeze Theorem. Another proof: with $F(x) = \int_a^x f(t)\,dt$, $f_{\mathrm{avg}}[a, a + h] = \dfrac{F(a + h) - F(a)}{h}$ is a difference quotient, and by the [[Fundamental Theorem of Calculus]] (Part 1) its limit is $F'(a) = f(a)$. Over a very short interval, the average of a continuous function is close to its value at the left end.
