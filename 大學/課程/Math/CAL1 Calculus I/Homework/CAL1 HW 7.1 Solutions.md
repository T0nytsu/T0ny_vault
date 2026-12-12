---
course: [CAL1]
semester: "115-1"
chapter: ["7.1"]
tags: [calculus, homework, solutions, integration-techniques, integrals, volumes]
source:
  - "Own solutions; computations checked with sympy"
  - "Stewart, Calculus, §7.1, pp. 523-528, scanned PDF (the table of basic integrals, integration by parts for indefinite and definite integrals, Examples 1-6, reduction formulas)"
created: 2026-12-12
questions: "[[CAL1 HW 7.1 Questions]]"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
## Answer Key

| Exercise | Answer |
| --- | --- |
| [[CAL1 HW 7.1 Questions#ST 7.1.9\|ST 7.1.9]] | $\tfrac{w^2}{2}\ln w - \tfrac{w^2}{4} + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.11\|ST 7.1.11]] | $(x^2 + 2x - 2)\sin x + 2(x + 1)\cos x + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.13\|ST 7.1.13]] | $x\cos^{-1}x - \sqrt{1 - x^2} + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.15\|ST 7.1.15]] | $\tfrac{t^5}{5}\ln t - \tfrac{t^5}{25} + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.17\|ST 7.1.17]] | $-t\cot t + \ln\lvert \sin t \rvert + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.19\|ST 7.1.19]] | $x(\ln x)^2 - 2x\ln x + 2x + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.21\|ST 7.1.21]] | $\tfrac{1}{10}e^{3x}(\sin x + 3\cos x) + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.29\|ST 7.1.29]] | $\tfrac{3}{\ln 3} - \tfrac{2}{(\ln 3)^2} \approx 1.074$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.31\|ST 7.1.31]] | $2\cosh 2 - \sinh 2 \approx 3.898$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.33\|ST 7.1.33]] | $\tfrac{4 - \ln 5}{5} \approx 0.478$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.35\|ST 7.1.35]] | $-\tfrac{\pi}{4}$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.37\|ST 7.1.37]] | $\tfrac{2}{e} - \tfrac{6}{e^5} \approx 0.695$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.39\|ST 7.1.39]] | $\tfrac{1}{2}(\ln 2 - 1) \approx -0.153$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.41\|ST 7.1.41]] | $-\tfrac{1}{2}(\cosh\pi + 1) \approx -6.296$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.43\|ST 7.1.43]] | $2(\sqrt{x} - 1)e^{\sqrt{x}} + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.45\|ST 7.1.45]] | $-\tfrac{\pi}{4} - \tfrac{1}{2} \approx -1.285$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.47\|ST 7.1.47]] | $\tfrac{1}{2}(x^2 - 1)\ln(1 + x) - \tfrac{x^2}{4} + \tfrac{x}{2} + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.53\|ST 7.1.53]] | (a) Proof; (b) $-\tfrac{1}{4}\sin^3 x\cos x + \tfrac{3x}{8} - \tfrac{3\sin 2x}{16} + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.57\|ST 7.1.57]] | Proof |
| [[CAL1 HW 7.1 Questions#ST 7.1.59\|ST 7.1.59]] | Proof |
| [[CAL1 HW 7.1 Questions#ST 7.1.61\|ST 7.1.61]] | $x(\ln x)^3 - 3x(\ln x)^2 + 6x\ln x - 6x + C$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.63\|ST 7.1.63]] | $\tfrac{16}{3}\ln 2 - \tfrac{29}{9} \approx 0.475$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.67\|ST 7.1.67]] | $4 - \tfrac{8}{\pi} \approx 1.454$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.69\|ST 7.1.69]] | $2\pi e \approx 17.08$ |
| [[CAL1 HW 7.1 Questions#ST 7.1.77\|ST 7.1.77]] | $2$ |

## ST §7.1 Integration by Parts

> [!note] Note
> The facts that the answers use, each under its name.
> - **[[Integration by Parts]]** (textbook p. 524): from the [[Product Rule]], $\displaystyle\int u\,dv = uv - \int v\,du$. Write the pattern first, as in the margin of p. 525: $u = \square$, $dv = \square$, then $du = \square$, $v = \square$.
> - **Choosing $u$** (p. 525): take as $u$ the factor that gets simpler when differentiated, and as $dv$ a factor you can integrate. A common rule of thumb (not in the book) is the order L–I–A–T–E for $u$: logarithmic, inverse trigonometric, algebraic (powers), trigonometric, exponential.
> - **Definite integrals** (p. 527): $\displaystyle\int_a^b u\,dv = \Big[uv\Big]_a^b - \int_a^b v\,du$, for $f'$ and $g'$ continuous.
> - **Solving for the integral** (Example 4, pp. 526-527): when two integrations by parts bring back the original integral $I$, move it to the left side and divide. Keep the same kind of function as $u$ in both steps.
> - **[[Reduction Formula]]** (Example 6, p. 528): for integers $n \ge 2$, $\displaystyle\int \sin^n x\,dx = -\frac{1}{n}\cos x\sin^{n-1}x + \frac{n-1}{n}\int \sin^{n-2}x\,dx$.
> - **Basic integrals** (table, p. 523): $\displaystyle\int b^x\,dx = \frac{b^x}{\ln b} + C$, $\displaystyle\int \csc^2 x\,dx = -\cot x + C$, $\displaystyle\int \cot x\,dx = \ln\lvert \sin x \rvert + C$, $\displaystyle\int \sinh x\,dx = \cosh x + C$, $\displaystyle\int \cosh x\,dx = \sinh x + C$. Also $\dfrac{d}{dx}\cos^{-1}x = -\dfrac{1}{\sqrt{1 - x^2}}$.
> - **[[Substitution Rule]]** (§4.5), **[[Area Between Curves]]** (§5.1): $A = \int_a^b (y_T - y_B)\,dx$, and the **[[Method of Cylindrical Shells]]** (§5.3): $V = \int_a^b 2\pi r h\,dx$.
> - Each answer is written as on an exam paper and ends with a Hence line. In the figures the region is light blue and a typical shell is red. A paragraph that starts with \# is a remark and is not part of the answer.

### ST 7.1.9
Question: [[CAL1 HW 7.1 Questions#ST 7.1.9|ST 7.1.9]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = \ln w \qquad & dv = w\,dw \\
> du = \dfrac{1}{w}\,dw \qquad & v = \dfrac{w^2}{2}
> \end{array}
> $$
> $$
> \int w\ln w\,dw = \frac{w^2}{2}\ln w - \int \frac{w^2}{2} \cdot \frac{1}{w}\,dw = \frac{w^2}{2}\ln w - \frac{1}{2}\int w\,dw = \frac{w^2}{2}\ln w - \frac{w^2}{4} + C
> $$
> Hence $\displaystyle\int w\ln w\,dw = \frac{w^2}{2}\ln w - \frac{w^2}{4} + C$.
>
> \# $\ln w$ becomes simpler when differentiated ($\tfrac{1}{w}$), and $w$ is easy to integrate. With $u = w$ instead, we would need $v = \int \ln w\,dw$, which is harder. Check: $\dfrac{d}{dw}\Big[\dfrac{w^2}{2}\ln w - \dfrac{w^2}{4}\Big] = w\ln w + \dfrac{w}{2} - \dfrac{w}{2} = w\ln w$.

### ST 7.1.11
Question: [[CAL1 HW 7.1 Questions#ST 7.1.11|ST 7.1.11]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = x^2 + 2x \qquad & dv = \cos x\,dx \\
> du = (2x + 2)\,dx \qquad & v = \sin x
> \end{array}
> $$
> $$
> \int (x^2 + 2x)\cos x\,dx = (x^2 + 2x)\sin x - \int (2x + 2)\sin x\,dx
> $$
> Again, $u = 2x + 2$, $dv = \sin x\,dx$, so $du = 2\,dx$, $v = -\cos x$:
> $$
> \int (2x + 2)\sin x\,dx = -(2x + 2)\cos x + \int 2\cos x\,dx = -(2x + 2)\cos x + 2\sin x
> $$
> $$
> \int (x^2 + 2x)\cos x\,dx = (x^2 + 2x)\sin x + (2x + 2)\cos x - 2\sin x + C
> $$
> Hence $\displaystyle\int (x^2 + 2x)\cos x\,dx = (x^2 + 2x - 2)\sin x + 2(x + 1)\cos x + C$.
>
> \# The polynomial is $u$ each time, and every integration by parts lowers its degree by one: $x^2 + 2x \to 2x + 2 \to 2$. Watch the signs: the minus in front of $\int v\,du$ and $v = -\cos x$ make $+(2x + 2)\cos x$.

### ST 7.1.13
Question: [[CAL1 HW 7.1 Questions#ST 7.1.13|ST 7.1.13]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = \cos^{-1}x \qquad & dv = dx \\
> du = -\dfrac{1}{\sqrt{1 - x^2}}\,dx \qquad & v = x
> \end{array}
> $$
> $$
> \int \cos^{-1}x\,dx = x\cos^{-1}x + \int \frac{x}{\sqrt{1 - x^2}}\,dx
> $$
> Let $t = 1 - x^2$. Then $dt = -2x\,dx$:
> $$
> \int \frac{x}{\sqrt{1 - x^2}}\,dx = -\frac{1}{2}\int t^{-1/2}\,dt = -t^{1/2} + C = -\sqrt{1 - x^2} + C
> $$
> Hence $\displaystyle\int \cos^{-1}x\,dx = x\cos^{-1}x - \sqrt{1 - x^2} + C$.
>
> \# With a single function, take $dv = dx$, as for $\int \ln x\,dx$ (Example 2): the derivative of $\cos^{-1}x$ is algebraic, which is simpler. The new letter $t$ keeps it apart from $u$. Here $-1 \le x \le 1$.

### ST 7.1.15
Question: [[CAL1 HW 7.1 Questions#ST 7.1.15|ST 7.1.15]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = \ln t \qquad & dv = t^4\,dt \\
> du = \dfrac{1}{t}\,dt \qquad & v = \dfrac{t^5}{5}
> \end{array}
> $$
> $$
> \int t^4\ln t\,dt = \frac{t^5}{5}\ln t - \int \frac{t^5}{5} \cdot \frac{1}{t}\,dt = \frac{t^5}{5}\ln t - \frac{1}{5}\int t^4\,dt = \frac{t^5}{5}\ln t - \frac{t^5}{25} + C
> $$
> Hence $\displaystyle\int t^4\ln t\,dt = \frac{t^5}{5}\ln t - \frac{t^5}{25} + C$.
>
> \# The same pattern as Exercise 9: a power times $\ln$, so $u = \ln t$. In general $\int t^k\ln t\,dt = \dfrac{t^{k+1}}{k+1}\ln t - \dfrac{t^{k+1}}{(k+1)^2} + C$ for $k \ne -1$.

### ST 7.1.17
Question: [[CAL1 HW 7.1 Questions#ST 7.1.17|ST 7.1.17]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = t \qquad & dv = \csc^2 t\,dt \\
> du = dt \qquad & v = -\cot t
> \end{array}
> $$
> $$
> \int t\csc^2 t\,dt = -t\cot t + \int \cot t\,dt = -t\cot t + \ln\lvert \sin t \rvert + C
> $$
> Hence $\displaystyle\int t\csc^2 t\,dt = -t\cot t + \ln\lvert \sin t \rvert + C$.
>
> \# $\int \csc^2 t\,dt = -\cot t$ because $(\cot t)' = -\csc^2 t$. $\int \cot t\,dt = \int \dfrac{\cos t}{\sin t}\,dt = \ln\lvert \sin t \rvert$, by the substitution $w = \sin t$.

### ST 7.1.19
Question: [[CAL1 HW 7.1 Questions#ST 7.1.19|ST 7.1.19]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = (\ln x)^2 \qquad & dv = dx \\
> du = 2\ln x \cdot \dfrac{1}{x}\,dx \qquad & v = x
> \end{array}
> $$
> $$
> \begin{aligned}
> \int (\ln x)^2\,dx &= x(\ln x)^2 - \int x \cdot \frac{2\ln x}{x}\,dx = x(\ln x)^2 - 2\int \ln x\,dx \\
> &= x(\ln x)^2 - 2(x\ln x - x) + C
> \end{aligned}
> $$
> Hence $\displaystyle\int (\ln x)^2\,dx = x(\ln x)^2 - 2x\ln x + 2x + C$.
>
> \# $\int \ln x\,dx = x\ln x - x + C$ is Example 2. Differentiating $(\ln x)^2$ lowers the power of $\ln$ by one; this is Exercise 57 with $n = 2$.

### ST 7.1.21
Question: [[CAL1 HW 7.1 Questions#ST 7.1.21|ST 7.1.21]]

> [!solution] Solution
> Let $I = \displaystyle\int e^{3x}\cos x\,dx$.
>
> $u = e^{3x}$, $dv = \cos x\,dx$, so $du = 3e^{3x}\,dx$, $v = \sin x$:
> $$
> I = e^{3x}\sin x - 3\int e^{3x}\sin x\,dx
> $$
> $u = e^{3x}$, $dv = \sin x\,dx$, so $du = 3e^{3x}\,dx$, $v = -\cos x$:
> $$
> \int e^{3x}\sin x\,dx = -e^{3x}\cos x + 3\int e^{3x}\cos x\,dx = -e^{3x}\cos x + 3I
> $$
> $$
> I = e^{3x}\sin x + 3e^{3x}\cos x - 9I \implies 10I = e^{3x}(\sin x + 3\cos x)
> $$
> Hence $\displaystyle\int e^{3x}\cos x\,dx = \frac{1}{10}e^{3x}(\sin x + 3\cos x) + C$.
>
> \# As in Example 4, the original integral comes back after two steps, so solve for $I$. Keep $u = e^{3x}$ in both steps: choosing $u = \sin x$ in the second step would undo the first and give $I = I$. Check: $\dfrac{d}{dx}\big[e^{3x}(\sin x + 3\cos x)\big] = 3e^{3x}(\sin x + 3\cos x) + e^{3x}(\cos x - 3\sin x) = 10e^{3x}\cos x$.

### ST 7.1.29
Question: [[CAL1 HW 7.1 Questions#ST 7.1.29|ST 7.1.29]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = x \qquad & dv = 3^x\,dx \\
> du = dx \qquad & v = \dfrac{3^x}{\ln 3}
> \end{array}
> $$
> $$
> \begin{aligned}
> \int_0^1 x\,3^x\,dx &= \Big[\frac{x\,3^x}{\ln 3}\Big]_0^1 - \frac{1}{\ln 3}\int_0^1 3^x\,dx = \frac{3}{\ln 3} - \frac{1}{\ln 3}\Big[\frac{3^x}{\ln 3}\Big]_0^1 \\
> &= \frac{3}{\ln 3} - \frac{3 - 1}{(\ln 3)^2}
> \end{aligned}
> $$
> Hence $\displaystyle\int_0^1 x\,3^x\,dx = \frac{3}{\ln 3} - \frac{2}{(\ln 3)^2} \approx 1.074$.
>
> \# $\int b^x\,dx = \dfrac{b^x}{\ln b} + C$ because $(b^x)' = b^x\ln b$. At the lower limit $x\,3^x = 0$, and $3^0 = 1$.

### ST 7.1.31
Question: [[CAL1 HW 7.1 Questions#ST 7.1.31|ST 7.1.31]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = y \qquad & dv = \sinh y\,dy \\
> du = dy \qquad & v = \cosh y
> \end{array}
> $$
> $$
> \int_0^2 y\sinh y\,dy = \Big[y\cosh y\Big]_0^2 - \int_0^2 \cosh y\,dy = 2\cosh 2 - \Big[\sinh y\Big]_0^2 = 2\cosh 2 - \sinh 2
> $$
> Hence $\displaystyle\int_0^2 y\sinh y\,dy = 2\cosh 2 - \sinh 2 = \frac{1}{2}e^2 + \frac{3}{2}e^{-2} \approx 3.898$.
>
> \# $(\cosh y)' = \sinh y$ and $(\sinh y)' = \cosh y$, with no minus sign, unlike $\cos$ and $\sin$; $\sinh 0 = 0$. In exponentials, $2\cosh 2 = e^2 + e^{-2}$ and $\sinh 2 = \tfrac{1}{2}(e^2 - e^{-2})$.

### ST 7.1.33
Question: [[CAL1 HW 7.1 Questions#ST 7.1.33|ST 7.1.33]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = \ln R \qquad & dv = R^{-2}\,dR \\
> du = \dfrac{1}{R}\,dR \qquad & v = -\dfrac{1}{R}
> \end{array}
> $$
> $$
> \int_1^5 \frac{\ln R}{R^2}\,dR = \Big[-\frac{\ln R}{R}\Big]_1^5 + \int_1^5 R^{-2}\,dR = -\frac{\ln 5}{5} + \Big[-\frac{1}{R}\Big]_1^5 = -\frac{\ln 5}{5} + 1 - \frac{1}{5}
> $$
> Hence $\displaystyle\int_1^5 \frac{\ln R}{R^2}\,dR = \frac{4 - \ln 5}{5} \approx 0.478$.
>
> \# At $R = 1$ the boundary term is $0$ because $\ln 1 = 0$. $-\int v\,du = -\int \big(-\tfrac{1}{R}\big)\tfrac{1}{R}\,dR = +\int R^{-2}\,dR$.

### ST 7.1.35
Question: [[CAL1 HW 7.1 Questions#ST 7.1.35|ST 7.1.35]]

> [!solution] Solution
> $\sin x\cos x = \tfrac{1}{2}\sin 2x$, so $\displaystyle\int_0^{\pi} x\sin x\cos x\,dx = \frac{1}{2}\int_0^{\pi} x\sin 2x\,dx$.
> $$
> \begin{array}{ll}
> u = x \qquad & dv = \sin 2x\,dx \\
> du = dx \qquad & v = -\dfrac{1}{2}\cos 2x
> \end{array}
> $$
> $$
> \frac{1}{2}\int_0^{\pi} x\sin 2x\,dx = \frac{1}{2}\Big(\Big[-\frac{x}{2}\cos 2x\Big]_0^{\pi} + \frac{1}{2}\int_0^{\pi} \cos 2x\,dx\Big) = \frac{1}{2}\Big(-\frac{\pi}{2} + \frac{1}{2}\Big[\frac{\sin 2x}{2}\Big]_0^{\pi}\Big) = \frac{1}{2}\Big(-\frac{\pi}{2} + 0\Big)
> $$
> Hence $\displaystyle\int_0^{\pi} x\sin x\cos x\,dx = -\frac{\pi}{4}$.
>
> \# The double-angle formula $\sin 2x = 2\sin x\cos x$ turns the product into one trigonometric function. $\cos 2\pi = 1$ and $\sin 2\pi = \sin 0 = 0$. The answer is negative: $\sin x\cos x < 0$ on $(\tfrac{\pi}{2}, \pi)$, where the factor $x$ is larger.

### ST 7.1.37
Question: [[CAL1 HW 7.1 Questions#ST 7.1.37|ST 7.1.37]]

> [!solution] Solution
> $\dfrac{M}{e^M} = Me^{-M}$.
> $$
> \begin{array}{ll}
> u = M \qquad & dv = e^{-M}\,dM \\
> du = dM \qquad & v = -e^{-M}
> \end{array}
> $$
> $$
> \begin{aligned}
> \int_1^5 Me^{-M}\,dM &= \Big[-Me^{-M}\Big]_1^5 + \int_1^5 e^{-M}\,dM = (-5e^{-5} + e^{-1}) + \Big[-e^{-M}\Big]_1^5 \\
> &= -5e^{-5} + e^{-1} - e^{-5} + e^{-1}
> \end{aligned}
> $$
> Hence $\displaystyle\int_1^5 \frac{M}{e^M}\,dM = \frac{2}{e} - \frac{6}{e^5} \approx 0.695$.
>
> \# Write $\tfrac{1}{e^M}$ as $e^{-M}$ first; then $\int e^{-M}\,dM = -e^{-M}$.

### ST 7.1.39
Question: [[CAL1 HW 7.1 Questions#ST 7.1.39|ST 7.1.39]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = \ln(\cos x) \qquad & dv = \sin x\,dx \\
> du = \dfrac{-\sin x}{\cos x}\,dx = -\tan x\,dx \qquad & v = -\cos x
> \end{array}
> $$
> $$
> \begin{aligned}
> \int_0^{\pi/3} \sin x\ln(\cos x)\,dx &= \Big[-\cos x\ln(\cos x)\Big]_0^{\pi/3} - \int_0^{\pi/3} (-\cos x)(-\tan x)\,dx \\
> &= \Big(-\frac{1}{2}\ln\frac{1}{2} - 0\Big) - \int_0^{\pi/3} \sin x\,dx = \frac{1}{2}\ln 2 - \Big[-\cos x\Big]_0^{\pi/3} = \frac{1}{2}\ln 2 - \frac{1}{2}
> \end{aligned}
> $$
> Hence $\displaystyle\int_0^{\pi/3} \sin x\ln(\cos x)\,dx = \frac{1}{2}(\ln 2 - 1) \approx -0.153$.
>
> \# $\cos x\tan x = \sin x$, $-\tfrac{1}{2}\ln\tfrac{1}{2} = \tfrac{1}{2}\ln 2$, and $\ln 1 = 0$. Another way: substitute $t = \cos x$ first ($dt = -\sin x\,dx$); the integral becomes $\int_{1/2}^{1} \ln t\,dt = \big[t\ln t - t\big]_{1/2}^{1}$, the same value. It is negative because $0 < \cos x \le 1$ makes $\ln(\cos x) \le 0$.

### ST 7.1.41
Question: [[CAL1 HW 7.1 Questions#ST 7.1.41|ST 7.1.41]]

> [!solution] Solution
> Let $I = \displaystyle\int_0^{\pi} \cos x\sinh x\,dx$.
>
> $u = \cos x$, $dv = \sinh x\,dx$, so $du = -\sin x\,dx$, $v = \cosh x$:
> $$
> I = \Big[\cos x\cosh x\Big]_0^{\pi} + \int_0^{\pi} \sin x\cosh x\,dx = (-\cosh\pi - 1) + \int_0^{\pi} \sin x\cosh x\,dx
> $$
> $u = \sin x$, $dv = \cosh x\,dx$, so $du = \cos x\,dx$, $v = \sinh x$:
> $$
> \int_0^{\pi} \sin x\cosh x\,dx = \Big[\sin x\sinh x\Big]_0^{\pi} - \int_0^{\pi} \cos x\sinh x\,dx = 0 - I
> $$
> $$
> I = -\cosh\pi - 1 - I \implies 2I = -(\cosh\pi + 1)
> $$
> Hence $\displaystyle\int_0^{\pi} \cos x\sinh x\,dx = -\frac{1}{2}(\cosh\pi + 1) \approx -6.296$.
>
> \# Like Exercise 21: keep the trigonometric function as $u$ in both steps; the integral comes back with a minus sign, so solve for $I$. $\cos\pi = -1$, $\cosh 0 = 1$, $\sin 0 = \sin\pi = 0$. Since $\cosh\pi = \tfrac{1}{2}(e^{\pi} + e^{-\pi})$, the value is $-\tfrac{1}{4}(e^{\pi} + e^{-\pi} + 2)$.

### ST 7.1.43
Question: [[CAL1 HW 7.1 Questions#ST 7.1.43|ST 7.1.43]]

> [!solution] Solution
> Let $t = \sqrt{x}$. Then $x = t^2$, $dx = 2t\,dt$:
> $$
> \int e^{\sqrt{x}}\,dx = \int e^t \cdot 2t\,dt = 2\int te^t\,dt
> $$
> $u = t$, $dv = e^t\,dt$, so $du = dt$, $v = e^t$:
> $$
> 2\int te^t\,dt = 2\Big(te^t - \int e^t\,dt\Big) = 2(te^t - e^t) + C = 2(t - 1)e^t + C
> $$
> Hence $\displaystyle\int e^{\sqrt{x}}\,dx = 2(\sqrt{x} - 1)e^{\sqrt{x}} + C$.
>
> \# After the substitution the integrand is a power times $e^t$, as in Example 3. Return to $x$ at the end. Check: $\dfrac{d}{dx}\big[2(\sqrt{x} - 1)e^{\sqrt{x}}\big] = \dfrac{e^{\sqrt{x}}}{\sqrt{x}} + 2(\sqrt{x} - 1)e^{\sqrt{x}} \cdot \dfrac{1}{2\sqrt{x}} = e^{\sqrt{x}}$.

### ST 7.1.45
Question: [[CAL1 HW 7.1 Questions#ST 7.1.45|ST 7.1.45]]

> [!solution] Solution
> Let $t = \theta^2$. Then $dt = 2\theta\,d\theta$, so $\theta^3\,d\theta = \theta^2 \cdot \theta\,d\theta = \tfrac{1}{2}t\,dt$. When $\theta = \sqrt{\pi/2}$, $t = \tfrac{\pi}{2}$; when $\theta = \sqrt{\pi}$, $t = \pi$:
> $$
> \int_{\sqrt{\pi/2}}^{\sqrt{\pi}} \theta^3\cos(\theta^2)\,d\theta = \frac{1}{2}\int_{\pi/2}^{\pi} t\cos t\,dt
> $$
> $u = t$, $dv = \cos t\,dt$, so $du = dt$, $v = \sin t$:
> $$
> \frac{1}{2}\int_{\pi/2}^{\pi} t\cos t\,dt = \frac{1}{2}\Big(\Big[t\sin t\Big]_{\pi/2}^{\pi} - \int_{\pi/2}^{\pi} \sin t\,dt\Big) = \frac{1}{2}\Big(\Big(0 - \frac{\pi}{2}\Big) + \Big[\cos t\Big]_{\pi/2}^{\pi}\Big) = \frac{1}{2}\Big(-\frac{\pi}{2} - 1\Big)
> $$
> Hence $\displaystyle\int_{\sqrt{\pi/2}}^{\sqrt{\pi}} \theta^3\cos(\theta^2)\,d\theta = -\frac{\pi}{4} - \frac{1}{2} \approx -1.285$.
>
> \# Split $\theta^3 = \theta^2 \cdot \theta$: the factor $\theta\,d\theta$ goes into $dt$ and $\theta^2$ becomes $t$. $-\int \sin t\,dt = \big[\cos t\big]$, and $\cos\pi - \cos\tfrac{\pi}{2} = -1$.

### ST 7.1.47
Question: [[CAL1 HW 7.1 Questions#ST 7.1.47|ST 7.1.47]]

> [!solution] Solution
> Let $t = 1 + x$ ($x > -1$). Then $x = t - 1$, $dx = dt$:
> $$
> \int x\ln(1 + x)\,dx = \int (t - 1)\ln t\,dt
> $$
> $u = \ln t$, $dv = (t - 1)\,dt$, so $du = \tfrac{1}{t}\,dt$, $v = \tfrac{t^2}{2} - t$:
> $$
> \int (t - 1)\ln t\,dt = \Big(\frac{t^2}{2} - t\Big)\ln t - \int \Big(\frac{t}{2} - 1\Big)\,dt = \Big(\frac{t^2}{2} - t\Big)\ln t - \frac{t^2}{4} + t + C
> $$
> Back to $x$: $\tfrac{t^2}{2} - t = \tfrac{1}{2}t(t - 2) = \tfrac{1}{2}(x + 1)(x - 1) = \tfrac{1}{2}(x^2 - 1)$ and $-\tfrac{t^2}{4} + t = -\tfrac{(1 + x)^2}{4} + 1 + x = -\tfrac{x^2}{4} + \tfrac{x}{2} + \tfrac{3}{4}$.
> Hence $\displaystyle\int x\ln(1 + x)\,dx = \frac{1}{2}(x^2 - 1)\ln(1 + x) - \frac{x^2}{4} + \frac{x}{2} + C$.
>
> \# The constant $\tfrac{3}{4}$ goes into $C$. $v\,du = \big(\tfrac{t^2}{2} - t\big)\tfrac{1}{t}\,dt = \big(\tfrac{t}{2} - 1\big)\,dt$. Without the substitution: $u = \ln(1 + x)$, $dv = x\,dx$, and choosing the antiderivative $v = \tfrac{x^2 - 1}{2}$ makes $v\,du = \tfrac{x - 1}{2}\,dx$, which gives the same answer.

### ST 7.1.53
Question: [[CAL1 HW 7.1 Questions#ST 7.1.53|ST 7.1.53]]

> [!solution] Solution
> **(a)** The reduction formula with $n = 2$:
> $$
> \int \sin^2 x\,dx = -\frac{1}{2}\cos x\sin x + \frac{1}{2}\int \sin^0 x\,dx = -\frac{1}{2}\sin x\cos x + \frac{x}{2} + C
> $$
> $\sin x\cos x = \tfrac{1}{2}\sin 2x$, so $-\tfrac{1}{2}\sin x\cos x = -\tfrac{\sin 2x}{4}$.
> Hence $\displaystyle\int \sin^2 x\,dx = \frac{x}{2} - \frac{\sin 2x}{4} + C$.
>
> **(b)** The reduction formula with $n = 4$, then part (a):
> $$
> \int \sin^4 x\,dx = -\frac{1}{4}\cos x\sin^3 x + \frac{3}{4}\int \sin^2 x\,dx = -\frac{1}{4}\cos x\sin^3 x + \frac{3}{4}\Big(\frac{x}{2} - \frac{\sin 2x}{4}\Big) + C
> $$
> Hence $\displaystyle\int \sin^4 x\,dx = -\frac{1}{4}\sin^3 x\cos x + \frac{3x}{8} - \frac{3\sin 2x}{16} + C$.
>
> \# $\sin^0 x = 1$, so the last integral in (a) is $\int dx = x$. Each use of the reduction formula lowers the power by $2$: $\sin^4 \to \sin^2 \to \sin^0$. Part (a) agrees with the half-angle identity $\sin^2 x = \tfrac{1}{2}(1 - \cos 2x)$.

### ST 7.1.57
Question: [[CAL1 HW 7.1 Questions#ST 7.1.57|ST 7.1.57]]

> [!proof] Proof
> $$
> \begin{array}{ll}
> u = (\ln x)^n \qquad & dv = dx \\
> du = n(\ln x)^{n-1} \cdot \dfrac{1}{x}\,dx \qquad & v = x
> \end{array}
> $$
> $$
> \int (\ln x)^n\,dx = x(\ln x)^n - \int x \cdot n(\ln x)^{n-1} \cdot \frac{1}{x}\,dx = x(\ln x)^n - n\int (\ln x)^{n-1}\,dx \qquad \blacksquare
> $$
>
> \# Chain Rule: $\dfrac{d}{dx}(\ln x)^n = n(\ln x)^{n-1} \cdot \dfrac{1}{x}$, and the factor $\tfrac{1}{x}$ cancels with $v = x$. Each use lowers the power of $\ln x$ by one.

### ST 7.1.59
Question: [[CAL1 HW 7.1 Questions#ST 7.1.59|ST 7.1.59]]

> [!proof] Proof
> Since $\tan^2 x = \sec^2 x - 1$,
> $$
> \int \tan^n x\,dx = \int \tan^{n-2}x\,(\sec^2 x - 1)\,dx = \int \tan^{n-2}x\sec^2 x\,dx - \int \tan^{n-2}x\,dx \qquad (1)
> $$
> Let $J = \displaystyle\int \tan^{n-2}x\sec^2 x\,dx$.
> $$
> \begin{array}{ll}
> u = \tan^{n-2}x \qquad & dv = \sec^2 x\,dx \\
> du = (n - 2)\tan^{n-3}x\sec^2 x\,dx \qquad & v = \tan x
> \end{array}
> $$
> $$
> J = \tan^{n-1}x - (n - 2)\int \tan^{n-2}x\sec^2 x\,dx = \tan^{n-1}x - (n - 2)J
> $$
> $$
> \implies (n - 1)J = \tan^{n-1}x \implies J = \frac{\tan^{n-1}x}{n - 1} \quad (n \ne 1)
> $$
> Put $J$ into (1): $\displaystyle\int \tan^n x\,dx = \frac{\tan^{n-1}x}{n - 1} - \int \tan^{n-2}x\,dx$. $\blacksquare$
>
> \# $v\,du = \tan x \cdot (n - 2)\tan^{n-3}x\sec^2 x\,dx = (n - 2)\tan^{n-2}x\sec^2 x\,dx$, so $J$ comes back and we solve for it, as in Example 4. Dividing by $n - 1$ is where $n \ne 1$ is needed. The substitution $w = \tan x$, $dw = \sec^2 x\,dx$ gives $J = \int w^{n-2}\,dw = \tfrac{w^{n-1}}{n-1}$ faster, but the exercise asks for integration by parts. For $n = 2$: $\int \tan^2 x\,dx = \tan x - x + C$.

### ST 7.1.61
Question: [[CAL1 HW 7.1 Questions#ST 7.1.61|ST 7.1.61]]

> [!solution] Solution
> Exercise 57 with $n = 3$, $n = 2$, $n = 1$:
> $$
> \begin{aligned}
> \int (\ln x)^3\,dx &= x(\ln x)^3 - 3\int (\ln x)^2\,dx \\
> &= x(\ln x)^3 - 3\Big[x(\ln x)^2 - 2\int \ln x\,dx\Big] \\
> &= x(\ln x)^3 - 3x(\ln x)^2 + 6\Big[x\ln x - \int dx\Big] \\
> &= x(\ln x)^3 - 3x(\ln x)^2 + 6x\ln x - 6x + C
> \end{aligned}
> $$
> Hence $\displaystyle\int (\ln x)^3\,dx = x(\ln x)^3 - 3x(\ln x)^2 + 6x\ln x - 6x + C$.
>
> \# $n = 1$ gives $\int \ln x\,dx = x\ln x - \int (\ln x)^0\,dx = x\ln x - x$, which is Example 2. The coefficients $1, -3, 6, -6$ come from $3$, $3 \cdot 2$, $3 \cdot 2 \cdot 1$ with alternating signs.

### ST 7.1.63
Question: [[CAL1 HW 7.1 Questions#ST 7.1.63|ST 7.1.63]]

> [!solution] Solution
> ![ST 7.1.63 figure|420](../Attachments/CAL1%20HW%207.1%20Solutions%20fig%2063.png)
>
> Intersections ($x > 0$): $x^2\ln x = 4\ln x \iff (x^2 - 4)\ln x = 0 \iff x = 1$ or $x = 2$.
> On $1 < x < 2$: $\ln x > 0$ and $x^2 < 4$, so $4\ln x > x^2\ln x$; the top curve is $y = 4\ln x$.
> $$
> A = \int_1^2 (4\ln x - x^2\ln x)\,dx = \int_1^2 (4 - x^2)\ln x\,dx
> $$
> $u = \ln x$, $dv = (4 - x^2)\,dx$, so $du = \tfrac{1}{x}\,dx$, $v = 4x - \tfrac{x^3}{3}$:
> $$
> \begin{aligned}
> A &= \Big[\Big(4x - \frac{x^3}{3}\Big)\ln x\Big]_1^2 - \int_1^2 \Big(4 - \frac{x^2}{3}\Big)\,dx = \Big(8 - \frac{8}{3}\Big)\ln 2 - \Big[4x - \frac{x^3}{9}\Big]_1^2 \\
> &= \frac{16}{3}\ln 2 - \Big[\Big(8 - \frac{8}{9}\Big) - \Big(4 - \frac{1}{9}\Big)\Big] = \frac{16}{3}\ln 2 - \frac{29}{9}
> \end{aligned}
> $$
> Hence the area is $\dfrac{16}{3}\ln 2 - \dfrac{29}{9} \approx 0.475$.
>
> \# Factor instead of dividing by $\ln x$: dividing would lose $x = 1$, where $\ln x = 0$ ($x = -2$ is outside the domain). For $0 < x < 1$ the curves do not meet again, and $4\ln x \to -\infty$ as $x \to 0^{+}$, so the bounded region lies between $x = 1$ and $x = 2$. $v\,du = \big(4 - \tfrac{x^2}{3}\big)\,dx$.

### ST 7.1.67
Question: [[CAL1 HW 7.1 Questions#ST 7.1.67|ST 7.1.67]]

> [!solution] Solution
> ![ST 7.1.67 figure|400](../Attachments/CAL1%20HW%207.1%20Solutions%20fig%2067.png)
>
> Shell at $x$: $r = x$, $h = \cos\tfrac{\pi x}{2}$, $0 \le x \le 1$.
> $$
> V = \int_0^1 2\pi x\cos\frac{\pi x}{2}\,dx
> $$
> $u = x$, $dv = \cos\tfrac{\pi x}{2}\,dx$, so $du = dx$, $v = \tfrac{2}{\pi}\sin\tfrac{\pi x}{2}$:
> $$
> \int_0^1 x\cos\frac{\pi x}{2}\,dx = \Big[\frac{2x}{\pi}\sin\frac{\pi x}{2}\Big]_0^1 - \frac{2}{\pi}\int_0^1 \sin\frac{\pi x}{2}\,dx = \frac{2}{\pi} - \frac{2}{\pi}\Big[-\frac{2}{\pi}\cos\frac{\pi x}{2}\Big]_0^1 = \frac{2}{\pi} - \frac{4}{\pi^2}
> $$
> $$
> V = 2\pi\Big(\frac{2}{\pi} - \frac{4}{\pi^2}\Big) = 4 - \frac{8}{\pi}
> $$
> Hence $V = 4 - \dfrac{8}{\pi} \approx 1.454$.
>
> \# $\int \cos kx\,dx = \tfrac{1}{k}\sin kx$ with $k = \tfrac{\pi}{2}$, so $\tfrac{1}{k} = \tfrac{2}{\pi}$. $\sin\tfrac{\pi}{2} = 1$, $\cos\tfrac{\pi}{2} = 0$, $\cos 0 = 1$, so $\big[-\tfrac{2}{\pi}\cos\tfrac{\pi x}{2}\big]_0^1 = \tfrac{2}{\pi}$.

### ST 7.1.69
Question: [[CAL1 HW 7.1 Questions#ST 7.1.69|ST 7.1.69]]

> [!solution] Solution
> ![ST 7.1.69 figure|420](../Attachments/CAL1%20HW%207.1%20Solutions%20fig%2069.png)
>
> The axis $x = 1$ is to the right of the region $-1 \le x \le 0$. Shell at $x$: $r = 1 - x$, $h = e^{-x}$.
> $$
> V = \int_{-1}^{0} 2\pi(1 - x)e^{-x}\,dx
> $$
> $u = 1 - x$, $dv = e^{-x}\,dx$, so $du = -dx$, $v = -e^{-x}$:
> $$
> \int (1 - x)e^{-x}\,dx = -(1 - x)e^{-x} - \int e^{-x}\,dx = -(1 - x)e^{-x} + e^{-x} + C = xe^{-x} + C
> $$
> $$
> V = 2\pi\Big[xe^{-x}\Big]_{-1}^{0} = 2\pi\big(0 - (-1)e^{1}\big) = 2\pi e
> $$
> Hence $V = 2\pi e \approx 17.08$.
>
> \# $r$ is the distance from the shell to the axis, $1 - x$, not $x$. $-\int v\,du = -\int (-e^{-x})(-dx) = -\int e^{-x}\,dx = e^{-x}$. Check: $(xe^{-x})' = e^{-x} - xe^{-x} = (1 - x)e^{-x}$.

### ST 7.1.77
Question: [[CAL1 HW 7.1 Questions#ST 7.1.77|ST 7.1.77]]

> [!solution] Solution
> $$
> \begin{array}{ll}
> u = x \qquad & dv = f''(x)\,dx \\
> du = dx \qquad & v = f'(x)
> \end{array}
> $$
> $$
> \begin{aligned}
> \int_1^4 xf''(x)\,dx &= \Big[xf'(x)\Big]_1^4 - \int_1^4 f'(x)\,dx = \big(4f'(4) - 1 \cdot f'(1)\big) - \big(f(4) - f(1)\big) \\
> &= (12 - 5) - (7 - 2) = 2
> \end{aligned}
> $$
> Hence $\displaystyle\int_1^4 xf''(x)\,dx = 2$.
>
> \# $\int_1^4 f'(x)\,dx = f(4) - f(1)$ by the [[Fundamental Theorem of Calculus]], which needs $f'$ continuous; it is, because $f'$ is differentiable. Integration by parts for definite integrals needs $u' = 1$ and $v' = f''$ continuous, which is why the exercise assumes $f''$ continuous. The formula of $f$ is never needed, only the values of $f$ and $f'$ at $1$ and $4$.
