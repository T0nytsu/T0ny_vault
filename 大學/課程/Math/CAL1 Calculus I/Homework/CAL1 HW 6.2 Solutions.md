---
course: [CAL1]
semester: "115-1"
chapter: ["6.2"]
tags: [calculus, homework, solutions, logarithms, derivatives, integrals]
source:
  - "Own solutions; computations checked with sympy"
  - "Stewart, Calculus, §6.2*, pp. 451-457, scanned PDF (the natural logarithm as an integral, its derivative, the laws of logarithms, its limits and graph, integrals giving ln, logarithmic differentiation)"
created: 2026-12-07
questions: "[[CAL1 HW 6.2 Questions]]"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
## Answer Key

| Exercise | Answer |
| --- | --- |
| [[CAL1 HW 6.2 Questions#ST 6.2.5\|ST 6.2.5]] | (a) $\ln 6$; (b) $\ln\tfrac{\sqrt{x}}{x + 1}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.6\|ST 6.2.6]] | Sketch: $y = \ln x$ reflected about the $y$-axis; $x < 0$, through $(-1, 0)$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.7\|ST 6.2.7]] | Sketch: $y = \ln x$ reflected about the $x$-axis; $x > 0$, through $(1, 0)$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.8\|ST 6.2.8]] | Sketch: $y = \ln x$ and its mirror image in the $y$-axis; $x \ne 0$, through $(\pm 1, 0)$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.9\|ST 6.2.9]] | Sketch: $y = \ln x$ shifted $3$ units left; asymptote $x = -3$, through $(-2, 0)$ and $(0, \ln 3)$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.13\|ST 6.2.13]] | $\infty$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.14\|ST 6.2.14]] | $0$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.17\|ST 6.2.17]] | $f'(x) = \tfrac{2x + 3}{x^2 + 3x + 5}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.19\|ST 6.2.19]] | $f'(x) = \tfrac{\cos(\ln x)}{x}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.21\|ST 6.2.21]] | $f'(x) = -\tfrac{1}{x}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.22\|ST 6.2.22]] | $y' = -\tfrac{1}{x(\ln x)^2}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.25\|ST 6.2.25]] | $F'(t) = \tfrac{2\ln t\,\sin t}{t} + (\ln t)^2\cos t$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.26\|ST 6.2.26]] | $p'(t) = \tfrac{t}{t^2 + 1}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.27\|ST 6.2.27]] | $y' = \tfrac{2\sec^2 x\,\ln(\tan x)}{\tan x}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.28\|ST 6.2.28]] | $y' = \tfrac{2\sec^2 x}{\tan x} = 4\csc 2x$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.29\|ST 6.2.29]] | $f'(u) = \tfrac{1 + \ln 2}{u\,[1 + \ln(2u)]^2}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.31\|ST 6.2.31]] | $g'(t) = \tfrac{1}{t} + \tfrac{8t}{t^2 + 1} - \tfrac{2}{3(2t - 1)}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.35\|ST 6.2.35]] | Proof |
| [[CAL1 HW 6.2 Questions#ST 6.2.37\|ST 6.2.37]] | $y' = \tfrac{\ln x + 2}{2\sqrt{x}}$, $y'' = -\tfrac{\ln x}{4x^{3/2}}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.41\|ST 6.2.41]] | $f'(x) = \tfrac{2x - 1 - (x - 1)\ln(x - 1)}{(x - 1)[1 - \ln(x - 1)]^2}$; domain $(1, 1 + e) \cup (1 + e, \infty)$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.45\|ST 6.2.45]] | $f'(1) = 2$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.49\|ST 6.2.49]] | $y = 2x - 2$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.51\|ST 6.2.51]] | $y' = \tfrac{2x}{x^2 + y^2 - 2y}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.53\|ST 6.2.53]] | $f^{(n)}(x) = \tfrac{(-1)^{n-1}(n - 1)!}{(x - 1)^n}$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.57\|ST 6.2.57]] | Even, min $(0, 0)$, decreasing on $(-\infty, 0)$, increasing on $(0, \infty)$, CU on $(-1, 1)$, IP $(\pm 1, \ln 2)$, no asymptote |
| [[CAL1 HW 6.2 Questions#ST 6.2.63\|ST 6.2.63]] | $y' = (x^2 + 2)^2(x^4 + 4)^4\big[\tfrac{4x}{x^2 + 2} + \tfrac{16x^3}{x^4 + 4}\big]$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.65\|ST 6.2.65]] | $y' = \sqrt{\tfrac{x - 1}{x^4 + 1}}\,\big[\tfrac{1}{2(x - 1)} - \tfrac{2x^3}{x^4 + 1}\big]$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.71\|ST 6.2.71]] | $20 + \ln 3 \approx 21.10$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.73\|ST 6.2.73]] | $\tfrac{1}{3}(\ln x)^3 + C$ |
| [[CAL1 HW 6.2 Questions#ST 6.2.75\|ST 6.2.75]] | $-\ln(1 + \cos^2 x) + C$ |

## ST §6.2* The Natural Logarithmic Function

> [!note] Note
> The facts that the answers use, each under its name.
> - **[[Natural Logarithmic Function]]** (definition, textbook p. 451): $\ln x = \displaystyle\int_1^x \frac{1}{t}\,dt$ for $x > 0$. So $\ln 1 = 0$, and $e$ is the number with $\ln e = 1$ (p. 453).
> - **Derivative** (pp. 452, 454, 456): $\dfrac{d}{dx}\ln x = \dfrac{1}{x}$; with the [[Chain Rule]], $\dfrac{d}{dx}\ln u = \dfrac{1}{u}\dfrac{du}{dx} = \dfrac{u'}{u}$; and $\dfrac{d}{dx}\ln\lvert x \rvert = \dfrac{1}{x}$ for $x \ne 0$.
> - **[[Laws of Logarithms]]** (p. 452): for $x, y > 0$ and rational $r$, $\ln(xy) = \ln x + \ln y$, $\ln\dfrac{x}{y} = \ln x - \ln y$, $\ln(x^r) = r\ln x$. Expanding with them before differentiating saves the Quotient Rule.
> - **Limits and graph of $\ln x$** (p. 453, Figure 4): $\displaystyle\lim_{x \to \infty}\ln x = \infty$ and $\displaystyle\lim_{x \to 0^+}\ln x = -\infty$. The graph is increasing ($\tfrac{1}{x} > 0$), concave downward ($-\tfrac{1}{x^2} < 0$), passes through $(1, 0)$, and has the vertical asymptote $x = 0$. $\ln$ is continuous, so $\lim \ln g(x) = \ln\big(\lim g(x)\big)$ when $\lim g(x) > 0$.
> - **Transformations** (§1.3): $y = f(-x)$ reflects the graph of $y = f(x)$ about the $y$-axis, $y = -f(x)$ reflects it about the $x$-axis, and $y = f(x + c)$ with $c > 0$ shifts it $c$ units to the left.
> - **[[Logarithmic Differentiation]]** (p. 457): take $\ln$ of both sides of $y = f(x)$ and expand with the laws, differentiate implicitly with respect to $x$, then solve for $y'$ and replace $y$ by $f(x)$.
> - **Integral** (p. 456): $\displaystyle\int \frac{1}{x}\,dx = \ln\lvert x \rvert + C$; with the [[Substitution Rule]], $\displaystyle\int \frac{u'}{u}\,dx = \ln\lvert u \rvert + C$.
> - **[[Curve Sketching]]** (guidelines of §3.5): A domain, B intercepts, C symmetry, D asymptotes, E intervals of increase or decrease, F local maximum and minimum values, G concavity and points of inflection, H sketch.
> - Each answer is written as on an exam paper and ends with a Hence line. In Figures 6–9 the graph of $y = \ln x$ (Figure 4) is gray dashed, the new graph blue, and a vertical asymptote green dashed. A paragraph that starts with \# is a remark and is not part of the answer.

### ST 6.2.5
Question: [[CAL1 HW 6.2 Questions#ST 6.2.5|ST 6.2.5]]

> [!solution] Solution
> **(a)**
> $$
> \ln 3 + \frac{1}{3}\ln 8 = \ln 3 + \ln 8^{1/3} = \ln 3 + \ln 2 = \ln(3 \cdot 2) = \ln 6
> $$
> Hence $\ln 3 + \tfrac{1}{3}\ln 8 = \ln 6$.
>
> **(b)** $\ln x$ needs $x > 0$, so $x + 2 > 0$ and $x^2 + 3x + 2 = (x + 1)(x + 2) > 0$.
> $$
> \begin{aligned}
> \frac{1}{3}\ln(x + 2)^3 + \frac{1}{2}\big[\ln x - \ln(x^2 + 3x + 2)^2\big] &= \ln(x + 2) + \frac{1}{2}\ln x - \ln(x^2 + 3x + 2) \\
> &= \ln(x + 2) + \ln\sqrt{x} - \ln\big[(x + 1)(x + 2)\big] \\
> &= \ln\frac{(x + 2)\sqrt{x}}{(x + 1)(x + 2)} = \ln\frac{\sqrt{x}}{x + 1}
> \end{aligned}
> $$
> Hence the expression equals $\ln\dfrac{\sqrt{x}}{x + 1}$.
>
> \# Order: first pull every coefficient into an exponent ($r\ln a = \ln a^r$), then turn $+$ into a product and $-$ into a quotient. The laws need positive numbers, which is why the domain $x > 0$ is checked first. Factor $x^2 + 3x + 2$ to see the factor $x + 2$ cancel.

### ST 6.2.6
Question: [[CAL1 HW 6.2 Questions#ST 6.2.6|ST 6.2.6]]

> [!solution] Solution
> ![ST 6.2.6 figure|400](../Attachments/CAL1%20HW%206.2%20Solutions%20fig%206.png)
>
> $y = \ln(-x)$: replace $x$ by $-x$ in $y = \ln x$, so reflect the graph of $y = \ln x$ about the $y$-axis.
> - Domain: $-x > 0 \iff x < 0$.
> - $\ln(-x) = 0 \iff -x = 1 \iff x = -1$: through $(-1, 0)$.
> - $\displaystyle\lim_{x \to 0^-}\ln(-x) = -\infty$: vertical asymptote $x = 0$.
>
> Hence the graph is the blue curve: decreasing on $(-\infty, 0)$, through $(-1, 0)$, falling to $-\infty$ as $x \to 0^-$.
>
> \# Each point $(a, b)$ on $y = \ln x$ gives the point $(-a, b)$ on $y = \ln(-x)$, since $\ln\big(-(-a)\big) = \ln a = b$. The curve is still concave downward; it decreases because the reflection reverses left and right.

### ST 6.2.7
Question: [[CAL1 HW 6.2 Questions#ST 6.2.7|ST 6.2.7]]

> [!solution] Solution
> ![ST 6.2.7 figure|360](../Attachments/CAL1%20HW%206.2%20Solutions%20fig%207.png)
>
> $y = -\ln x$: multiply the $y$-values of $y = \ln x$ by $-1$, so reflect the graph about the $x$-axis.
> - Domain: $x > 0$.
> - $-\ln x = 0 \iff x = 1$: through $(1, 0)$.
> - $\displaystyle\lim_{x \to 0^+}(-\ln x) = \infty$: vertical asymptote $x = 0$; $\displaystyle\lim_{x \to \infty}(-\ln x) = -\infty$.
>
> Hence the graph is the blue curve: decreasing and concave upward on $(0, \infty)$, through $(1, 0)$.
>
> \# Each point $(a, b)$ on $y = \ln x$ becomes $(a, -b)$. The two graphs cross only at $(1, 0)$, where $\ln x = 0$. Since $-\ln x = \ln\tfrac{1}{x}$, this is also the graph of Exercise 21.

### ST 6.2.8
Question: [[CAL1 HW 6.2 Questions#ST 6.2.8|ST 6.2.8]]

> [!solution] Solution
> ![ST 6.2.8 figure|400](../Attachments/CAL1%20HW%206.2%20Solutions%20fig%208.png)
>
> $$
> y = \ln\lvert x \rvert = \begin{cases} \ln x & \text{if } x > 0 \\ \ln(-x) & \text{if } x < 0 \end{cases}
> $$
> - Domain: $x \ne 0$.
> - $\ln\lvert -x \rvert = \ln\lvert x \rvert$: even, so the graph is symmetric about the $y$-axis.
> - For $x > 0$ it is $y = \ln x$; for $x < 0$ it is its reflection about the $y$-axis (Exercise 6).
> - Through $(\pm 1, 0)$; vertical asymptote $x = 0$ from both sides.
>
> Hence the graph is the blue curve: the graph of $y = \ln x$ together with its mirror image in the $y$-axis.
>
> \# This is the graph of the function whose derivative is $\tfrac{1}{x}$ on both sides of $0$: on the left it decreases, and $\tfrac{1}{x} < 0$ there.

### ST 6.2.9
Question: [[CAL1 HW 6.2 Questions#ST 6.2.9|ST 6.2.9]]

> [!solution] Solution
> ![ST 6.2.9 figure|400](../Attachments/CAL1%20HW%206.2%20Solutions%20fig%209.png)
>
> $y = \ln(x + 3)$: replace $x$ by $x + 3$, so shift the graph of $y = \ln x$ $3$ units to the left.
> - Domain: $x + 3 > 0 \iff x > -3$.
> - Vertical asymptote $x = -3$: $\displaystyle\lim_{x \to -3^+}\ln(x + 3) = -\infty$.
> - $x$-intercept: $x + 3 = 1 \iff x = -2$. $y$-intercept: $\ln 3 \approx 1.1$.
>
> Hence the graph is the blue curve: increasing, concave downward, through $(-2, 0)$ and $(0, \ln 3)$, with asymptote $x = -3$.
>
> \# Every point moves $3$ to the left: $(1, 0) \to (-2, 0)$, and the asymptote $x = 0$ moves to $x = -3$. A common slip is to shift to the right; check with one point: $\ln(-2 + 3) = \ln 1 = 0$.

### ST 6.2.13
Question: [[CAL1 HW 6.2 Questions#ST 6.2.13|ST 6.2.13]]

> [!solution] Solution
> $$
> \ln(1 + x^2) - \ln(1 + x) = \ln\frac{1 + x^2}{1 + x}, \qquad \frac{1 + x^2}{1 + x} = \frac{\frac{1}{x} + x}{\frac{1}{x} + 1} \to \infty \ \text{ as } x \to \infty
> $$
> and $\ln t \to \infty$ as $t \to \infty$.
> Hence $\displaystyle\lim_{x \to \infty}\big[\ln(1 + x^2) - \ln(1 + x)\big] = \infty$.
>
> \# Both logarithms go to $\infty$, so the difference is the indeterminate form $\infty - \infty$: combine them into one logarithm first. Dividing numerator and denominator by $x$ shows the numerator grows like $x$ while the denominator tends to $1$.

### ST 6.2.14
Question: [[CAL1 HW 6.2 Questions#ST 6.2.14|ST 6.2.14]]

> [!solution] Solution
> $$
> \ln(2 + x) - \ln(1 + x) = \ln\frac{2 + x}{1 + x}, \qquad \frac{2 + x}{1 + x} = \frac{\frac{2}{x} + 1}{\frac{1}{x} + 1} \to 1 \ \text{ as } x \to \infty
> $$
> $\ln$ is continuous at $1$, so the limit is $\ln 1 = 0$.
> Hence $\displaystyle\lim_{x \to \infty}\big[\ln(2 + x) - \ln(1 + x)\big] = 0$.
>
> \# Same form $\infty - \infty$ as Exercise 13, with a different answer: here the quotient tends to $1$, not to $\infty$. This is why $\infty - \infty$ has no value until you compute.

### ST 6.2.17
Question: [[CAL1 HW 6.2 Questions#ST 6.2.17|ST 6.2.17]]

> [!solution] Solution
> $$
> f'(x) = \frac{1}{x^2 + 3x + 5} \cdot (2x + 3) = \frac{2x + 3}{x^2 + 3x + 5}
> $$
> Hence $f'(x) = \dfrac{2x + 3}{x^2 + 3x + 5}$.
>
> \# $\dfrac{d}{dx}\ln u = \dfrac{u'}{u}$: the derivative of the inside over the inside. $x^2 + 3x + 5 > 0$ for every $x$ (discriminant $9 - 20 < 0$), so $f$ is defined on all of $\mathbb{R}$.

### ST 6.2.19
Question: [[CAL1 HW 6.2 Questions#ST 6.2.19|ST 6.2.19]]

> [!solution] Solution
> $$
> f'(x) = \cos(\ln x) \cdot \frac{1}{x} = \frac{\cos(\ln x)}{x}
> $$
> Hence $f'(x) = \dfrac{\cos(\ln x)}{x}$.
>
> \# Here $\ln x$ is the inner function and $\sin$ the outer one: differentiate $\sin$ (keeping $\ln x$ inside), then multiply by $(\ln x)' = \tfrac{1}{x}$. The domain is $x > 0$.

### ST 6.2.21
Question: [[CAL1 HW 6.2 Questions#ST 6.2.21|ST 6.2.21]]

> [!solution] Solution
> $x > 0$: $f(x) = \ln\dfrac{1}{x} = \ln 1 - \ln x = -\ln x$.
> $$
> f'(x) = -\frac{1}{x}
> $$
> Hence $f'(x) = -\dfrac{1}{x}$.
>
> \# Simplify with the laws first. The Chain Rule gives the same: $\dfrac{1}{1/x} \cdot \Big(-\dfrac{1}{x^2}\Big) = x \cdot \Big(-\dfrac{1}{x^2}\Big) = -\dfrac{1}{x}$.

### ST 6.2.22
Question: [[CAL1 HW 6.2 Questions#ST 6.2.22|ST 6.2.22]]

> [!solution] Solution
> $y = (\ln x)^{-1}$.
> $$
> y' = -(\ln x)^{-2} \cdot \frac{1}{x} = -\frac{1}{x(\ln x)^2}
> $$
> Hence $y' = -\dfrac{1}{x(\ln x)^2}$.
>
> \# Power rule on $(\ln x)^{-1}$, then the Chain Rule. The domain is $x > 0$, $x \ne 1$ (where $\ln x = 0$).

### ST 6.2.25
Question: [[CAL1 HW 6.2 Questions#ST 6.2.25|ST 6.2.25]]

> [!solution] Solution
> Product Rule, with $\big[(\ln t)^2\big]' = 2\ln t \cdot \dfrac{1}{t}$:
> $$
> F'(t) = \frac{2\ln t}{t}\,\sin t + (\ln t)^2\cos t = \frac{\ln t\,(2\sin t + t\ln t\,\cos t)}{t}
> $$
> Hence $F'(t) = \dfrac{2\ln t\,\sin t}{t} + (\ln t)^2\cos t$.
>
> \# $(\ln t)^2$ is the square of $\ln t$, not $\ln(t^2)$; so its derivative uses the Chain Rule ($2u \cdot u'$ with $u = \ln t$), not the law $\ln t^2 = 2\ln t$.

### ST 6.2.26
Question: [[CAL1 HW 6.2 Questions#ST 6.2.26|ST 6.2.26]]

> [!solution] Solution
> $p(t) = \ln(t^2 + 1)^{1/2} = \dfrac{1}{2}\ln(t^2 + 1)$.
> $$
> p'(t) = \frac{1}{2} \cdot \frac{2t}{t^2 + 1} = \frac{t}{t^2 + 1}
> $$
> Hence $p'(t) = \dfrac{t}{t^2 + 1}$.
>
> \# Bringing the exponent $\tfrac{1}{2}$ down first avoids differentiating the square root. $t^2 + 1 > 0$, so the law applies for every $t$.

### ST 6.2.27
Question: [[CAL1 HW 6.2 Questions#ST 6.2.27|ST 6.2.27]]

> [!solution] Solution
> $$
> y' = 2\ln(\tan x) \cdot \frac{1}{\tan x} \cdot \sec^2 x = \frac{2\sec^2 x\,\ln(\tan x)}{\tan x}
> $$
> Hence $y' = \dfrac{2\sec^2 x\,\ln(\tan x)}{\tan x}$.
>
> \# Three layers: square, then $\ln$, then $\tan$; the Chain Rule multiplies one derivative per layer. Since $\dfrac{\sec^2 x}{\tan x} = \dfrac{1}{\sin x\cos x} = \dfrac{2}{\sin 2x}$, also $y' = \dfrac{4\ln(\tan x)}{\sin 2x}$. The domain is where $\tan x > 0$.

### ST 6.2.28
Question: [[CAL1 HW 6.2 Questions#ST 6.2.28|ST 6.2.28]]

> [!solution] Solution
> $$
> y' = \frac{1}{\tan^2 x} \cdot 2\tan x\,\sec^2 x = \frac{2\sec^2 x}{\tan x}
> $$
> Hence $y' = \dfrac{2\sec^2 x}{\tan x} = \dfrac{2}{\sin x\cos x} = 4\csc 2x$.
>
> \# Compare Exercise 27: here the square is inside the $\ln$. One may also write $\ln(\tan^2 x) = 2\ln\lvert \tan x \rvert$ (absolute value, because $\tan x$ can be negative) and use $\dfrac{d}{dx}\ln\lvert u \rvert = \dfrac{u'}{u}$: the result is the same.

### ST 6.2.29
Question: [[CAL1 HW 6.2 Questions#ST 6.2.29|ST 6.2.29]]

> [!solution] Solution
> $\big[\ln(2u)\big]' = \dfrac{2}{2u} = \dfrac{1}{u}$. Quotient Rule:
> $$
> f'(u) = \frac{\frac{1}{u}\big[1 + \ln(2u)\big] - \ln u \cdot \frac{1}{u}}{\big[1 + \ln(2u)\big]^2} = \frac{1 + \ln(2u) - \ln u}{u\,\big[1 + \ln(2u)\big]^2} = \frac{1 + \ln 2}{u\,\big[1 + \ln(2u)\big]^2}
> $$
> Hence $f'(u) = \dfrac{1 + \ln 2}{u\,[1 + \ln(2u)]^2}$.
>
> \# The last step uses $\ln(2u) - \ln u = \ln\dfrac{2u}{u} = \ln 2$. Note that $\ln(2u)$ and $\ln u$ have the same derivative $\tfrac{1}{u}$, because they differ by the constant $\ln 2$.

### ST 6.2.31
Question: [[CAL1 HW 6.2 Questions#ST 6.2.31|ST 6.2.31]]

> [!solution] Solution
> Expand first:
> $$
> g(t) = \ln\lvert t \rvert + 4\ln(t^2 + 1) - \frac{1}{3}\ln\lvert 2t - 1 \rvert
> $$
> $$
> g'(t) = \frac{1}{t} + 4 \cdot \frac{2t}{t^2 + 1} - \frac{1}{3} \cdot \frac{2}{2t - 1} = \frac{1}{t} + \frac{8t}{t^2 + 1} - \frac{2}{3(2t - 1)}
> $$
> Hence $g'(t) = \dfrac{1}{t} + \dfrac{8t}{t^2 + 1} - \dfrac{2}{3(2t - 1)}$.
>
> \# Expanding avoids the Quotient Rule completely; $\sqrt[3]{2t - 1} = (2t - 1)^{1/3}$ gives the coefficient $\tfrac{1}{3}$. The argument of $\ln$ is positive when $t > \tfrac{1}{2}$ or $t < 0$; for $t < 0$ both $t$ and $2t - 1$ are negative, which is why the expansion uses $\lvert t \rvert$ and $\lvert 2t - 1 \rvert$. Their derivatives are still $\tfrac{1}{t}$ and $\tfrac{2}{2t - 1}$.

### ST 6.2.35
Question: [[CAL1 HW 6.2 Questions#ST 6.2.35|ST 6.2.35]]

> [!proof] Proof
> For every $x$, $\sqrt{x^2 + 1} > \sqrt{x^2} = \lvert x \rvert \ge -x$, so $x + \sqrt{x^2 + 1} > 0$ and the $\ln$ is defined.
> $\big(\sqrt{x^2 + 1}\,\big)' = \dfrac{2x}{2\sqrt{x^2 + 1}} = \dfrac{x}{\sqrt{x^2 + 1}}$. Then
> $$
> \frac{d}{dx}\ln\big(x + \sqrt{x^2 + 1}\,\big) = \frac{1 + \frac{x}{\sqrt{x^2 + 1}}}{x + \sqrt{x^2 + 1}} = \frac{\frac{\sqrt{x^2 + 1} + x}{\sqrt{x^2 + 1}}}{x + \sqrt{x^2 + 1}} = \frac{1}{\sqrt{x^2 + 1}}. \qquad \blacksquare
> $$
>
> \# The key step is to write $1 + \dfrac{x}{\sqrt{x^2 + 1}}$ as one fraction: its numerator is exactly the argument of $\ln$, which cancels. Read backwards, $\ln\big(x + \sqrt{x^2 + 1}\,\big)$ is an antiderivative of $\dfrac{1}{\sqrt{x^2 + 1}}$; it comes back in §6.7 as $\sinh^{-1} x$.

### ST 6.2.37
Question: [[CAL1 HW 6.2 Questions#ST 6.2.37|ST 6.2.37]]

> [!solution] Solution
> $x > 0$. Product Rule:
> $$
> y' = \frac{1}{2\sqrt{x}}\ln x + \sqrt{x} \cdot \frac{1}{x} = \frac{\ln x}{2\sqrt{x}} + \frac{1}{\sqrt{x}} = \frac{\ln x + 2}{2\sqrt{x}} = \frac{1}{2}x^{-1/2}(\ln x + 2)
> $$
> $$
> y'' = -\frac{1}{4}x^{-3/2}(\ln x + 2) + \frac{1}{2}x^{-1/2} \cdot \frac{1}{x} = x^{-3/2}\Big[-\frac{1}{4}(\ln x + 2) + \frac{1}{2}\Big] = -\frac{\ln x}{4x^{3/2}}
> $$
> Hence $y' = \dfrac{\ln x + 2}{2\sqrt{x}}$ and $y'' = -\dfrac{\ln x}{4x^{3/2}}$.
>
> \# Writing $y'$ as $\tfrac{1}{2}x^{-1/2}(\ln x + 2)$ lets the second derivative use the Product Rule instead of the Quotient Rule; then factor out the lowest power $x^{-3/2}$. Note $\sqrt{x} \cdot \tfrac{1}{x} = x^{-1/2}$.

### ST 6.2.41
Question: [[CAL1 HW 6.2 Questions#ST 6.2.41|ST 6.2.41]]

> [!solution] Solution
> Domain: $x - 1 > 0$ and $1 - \ln(x - 1) \ne 0$.
> $\ln(x - 1) = 1 \iff x - 1 = e \iff x = 1 + e$.
> So the domain is $(1, 1 + e) \cup (1 + e, \infty)$.
>
> Quotient Rule, with $\big[1 - \ln(x - 1)\big]' = -\dfrac{1}{x - 1}$:
> $$
> \begin{aligned}
> f'(x) &= \frac{1 \cdot \big[1 - \ln(x - 1)\big] - x \cdot \Big(-\frac{1}{x - 1}\Big)}{\big[1 - \ln(x - 1)\big]^2} = \frac{1 - \ln(x - 1) + \frac{x}{x - 1}}{\big[1 - \ln(x - 1)\big]^2} \\
> &= \frac{(x - 1)\big[1 - \ln(x - 1)\big] + x}{(x - 1)\big[1 - \ln(x - 1)\big]^2} = \frac{2x - 1 - (x - 1)\ln(x - 1)}{(x - 1)\big[1 - \ln(x - 1)\big]^2}
> \end{aligned}
> $$
> Hence $f'(x) = \dfrac{2x - 1 - (x - 1)\ln(x - 1)}{(x - 1)[1 - \ln(x - 1)]^2}$ on $(1, 1 + e) \cup (1 + e, \infty)$.
>
> \# Two conditions make the domain: the $\ln$ needs a positive input, and the denominator must not be $0$. $\ln(x - 1) = 1$ has the single solution $x - 1 = e$ because $\ln e = 1$ and $\ln$ is increasing, hence one-to-one. In the last step, multiply numerator and denominator by $x - 1$ to clear the small fraction.

### ST 6.2.45
Question: [[CAL1 HW 6.2 Questions#ST 6.2.45|ST 6.2.45]]

> [!solution] Solution
> $$
> f'(x) = \frac{1 + \frac{1}{x}}{x + \ln x}, \qquad f'(1) = \frac{1 + 1}{1 + \ln 1} = \frac{2}{1 + 0} = 2
> $$
> Hence $f'(1) = 2$.
>
> \# The inside is $u = x + \ln x$ with $u' = 1 + \tfrac{1}{x}$. At $x = 1$, $u = 1 > 0$, so $f$ is defined there.

### ST 6.2.49
Question: [[CAL1 HW 6.2 Questions#ST 6.2.49|ST 6.2.49]]

> [!solution] Solution
> $$
> y' = \cos(2\ln x) \cdot \frac{2}{x}, \qquad y'(1) = \cos 0 \cdot 2 = 2
> $$
> Tangent line at $(1, 0)$: $y - 0 = 2(x - 1)$.
> Hence $y = 2x - 2$.
>
> ![ST 6.2.49 figure|400](../Attachments/CAL1%20HW%206.2%20Solutions%20fig%2049.png)
>
> \# $(2\ln x)' = \tfrac{2}{x}$ and $\ln 1 = 0$, so $\cos(2\ln 1) = \cos 0 = 1$. In the figure the curve is blue and the tangent line red; the curve oscillates more and more often as $x \to 0^+$, because $2\ln x \to -\infty$.

### ST 6.2.51
Question: [[CAL1 HW 6.2 Questions#ST 6.2.51|ST 6.2.51]]

> [!solution] Solution
> Differentiate both sides with respect to $x$ ($y$ is a function of $x$):
> $$
> y' = \frac{2x + 2yy'}{x^2 + y^2} \implies (x^2 + y^2)\,y' = 2x + 2yy' \implies (x^2 + y^2 - 2y)\,y' = 2x
> $$
> Hence $y' = \dfrac{2x}{x^2 + y^2 - 2y}$.
>
> \# [[Implicit Differentiation]]: $\dfrac{d}{dx}(y^2) = 2y\,y'$ by the Chain Rule. Collect every $y'$ on one side before dividing.

### ST 6.2.53
Question: [[CAL1 HW 6.2 Questions#ST 6.2.53|ST 6.2.53]]

> [!solution] Solution
> $$
> \begin{aligned}
> f'(x) &= (x - 1)^{-1} \\
> f''(x) &= -1 \cdot (x - 1)^{-2} \\
> f'''(x) &= (-1)(-2)(x - 1)^{-3} = 2!\,(x - 1)^{-3} \\
> f^{(4)}(x) &= (-1)(-2)(-3)(x - 1)^{-4} = -3!\,(x - 1)^{-4}
> \end{aligned}
> $$
> Each step multiplies by the exponent and lowers it by $1$, so $f^{(n)}(x) = (-1)^{n-1}(n - 1)!\,(x - 1)^{-n}$.
> Check $n \to n + 1$: $\big[(-1)^{n-1}(n - 1)!\,(x - 1)^{-n}\big]' = (-1)^{n-1}(n - 1)! \cdot (-n)(x - 1)^{-n-1} = (-1)^{n}\,n!\,(x - 1)^{-(n+1)}$, which is the formula for $n + 1$.
> Hence $f^{(n)}(x) = \dfrac{(-1)^{n-1}(n - 1)!}{(x - 1)^n}$.
>
> \# Two things change at each step: the sign flips (factor $(-1)^{n-1}$) and the factors $1, 2, 3, \dots$ pile up into $(n - 1)!$. The check line is an induction step; together with $n = 1$ it proves the formula for every $n$.

### ST 6.2.57
Question: [[CAL1 HW 6.2 Questions#ST 6.2.57|ST 6.2.57]]

> [!solution] Solution
> **A. Domain:** $1 + x^2 > 0$ for all $x$, so the domain is $\mathbb{R}$.
>
> **B. Intercepts:** $y(0) = \ln 1 = 0$; $\ln(1 + x^2) = 0 \iff 1 + x^2 = 1 \iff x = 0$. The only intercept is $(0, 0)$.
>
> **C. Symmetry:** $y(-x) = \ln(1 + x^2) = y(x)$: even, symmetric about the $y$-axis.
>
> **D. Asymptotes:** continuous on $\mathbb{R}$, so no vertical asymptote. $\displaystyle\lim_{x \to \pm\infty}\ln(1 + x^2) = \infty$, so no horizontal asymptote.
>
> **E. Increase or decrease:**
> $$
> y' = \frac{2x}{1 + x^2}
> $$
> $y' < 0$ for $x < 0$ and $y' > 0$ for $x > 0$: decreasing on $(-\infty, 0)$, increasing on $(0, \infty)$.
>
> **F. Local extreme values:** $y'$ changes from $-$ to $+$ at $0$: local minimum $y(0) = 0$. No local maximum.
>
> **G. Concavity:**
> $$
> y'' = \frac{2(1 + x^2) - 2x \cdot 2x}{(1 + x^2)^2} = \frac{2(1 - x^2)}{(1 + x^2)^2}
> $$
> $y'' > 0$ for $-1 < x < 1$ and $y'' < 0$ for $\lvert x \rvert > 1$: CU on $(-1, 1)$, CD on $(-\infty, -1)$ and $(1, \infty)$. Inflection points $(\pm 1, \ln 2)$.
>
> **H. Sketch:**
>
> ![ST 6.2.57 figure|440](../Attachments/CAL1%20HW%206.2%20Solutions%20fig%2057.png)
>
> Hence the curve is even, has minimum $(0, 0)$, inflection points $(\pm 1, \ln 2)$, and rises to $\infty$ on both sides without an asymptote.
>
> \# $\ln 2 \approx 0.69$, and the slope at the inflection points is $y'(\pm 1) = \pm 1$. For large $\lvert x \rvert$, $\ln(1 + x^2) \approx 2\ln\lvert x \rvert$: the graph grows slowly but without bound, so it has no horizontal asymptote. In the figure the inflection points are red.

### ST 6.2.63
Question: [[CAL1 HW 6.2 Questions#ST 6.2.63|ST 6.2.63]]

> [!solution] Solution
> $y > 0$ for all $x$.
> $$
> \ln y = 2\ln(x^2 + 2) + 4\ln(x^4 + 4)
> $$
> $$
> \frac{y'}{y} = 2 \cdot \frac{2x}{x^2 + 2} + 4 \cdot \frac{4x^3}{x^4 + 4} = \frac{4x}{x^2 + 2} + \frac{16x^3}{x^4 + 4}
> $$
> Hence $y' = (x^2 + 2)^2(x^4 + 4)^4\Big[\dfrac{4x}{x^2 + 2} + \dfrac{16x^3}{x^4 + 4}\Big]$.
>
> \# The three steps of logarithmic differentiation: take $\ln$ and expand, differentiate (the left side gives $\tfrac{y'}{y}$ by the Chain Rule), multiply by $y$. Multiplied out, $y' = 4x(x^2 + 2)(x^4 + 4)^3(5x^4 + 8x^2 + 4)$; the Product Rule gives the same.

### ST 6.2.65
Question: [[CAL1 HW 6.2 Questions#ST 6.2.65|ST 6.2.65]]

> [!solution] Solution
> $\dfrac{x - 1}{x^4 + 1} \ge 0 \iff x \ge 1$; for $x > 1$, $y > 0$.
> $$
> \ln y = \frac{1}{2}\ln(x - 1) - \frac{1}{2}\ln(x^4 + 1)
> $$
> $$
> \frac{y'}{y} = \frac{1}{2(x - 1)} - \frac{1}{2} \cdot \frac{4x^3}{x^4 + 1} = \frac{1}{2(x - 1)} - \frac{2x^3}{x^4 + 1}
> $$
> Hence $y' = \sqrt{\dfrac{x - 1}{x^4 + 1}}\,\Big[\dfrac{1}{2(x - 1)} - \dfrac{2x^3}{x^4 + 1}\Big]$ for $x > 1$.
>
> \# $\ln y$ needs $y > 0$, which leaves out $x = 1$ (there $y = 0$). Combined into one fraction, $y' = \dfrac{1 + 4x^3 - 3x^4}{2\sqrt{x - 1}\,(x^4 + 1)^{3/2}}$.

### ST 6.2.71
Question: [[CAL1 HW 6.2 Questions#ST 6.2.71|ST 6.2.71]]

> [!solution] Solution
> $$
> \begin{aligned}
> \int_1^3 \frac{3x^2 + 4x + 1}{x}\,dx &= \int_1^3 \Big(3x + 4 + \frac{1}{x}\Big)\,dx = \Big[\frac{3}{2}x^2 + 4x + \ln\lvert x \rvert\Big]_1^3 \\
> &= \Big(\frac{27}{2} + 12 + \ln 3\Big) - \Big(\frac{3}{2} + 4 + \ln 1\Big) = 20 + \ln 3
> \end{aligned}
> $$
> Hence the integral equals $20 + \ln 3 \approx 21.10$.
>
> \# Divide each term by $x$ first; only the last term needs $\int \tfrac{1}{x}\,dx = \ln\lvert x \rvert$. On $[1, 3]$, $x > 0$, so $\ln\lvert x \rvert = \ln x$.

### ST 6.2.73
Question: [[CAL1 HW 6.2 Questions#ST 6.2.73|ST 6.2.73]]

> [!solution] Solution
> Let $u = \ln x$. Then $du = \dfrac{1}{x}\,dx$.
> $$
> \int \frac{(\ln x)^2}{x}\,dx = \int u^2\,du = \frac{u^3}{3} + C = \frac{(\ln x)^3}{3} + C
> $$
> Hence $\displaystyle\int \frac{(\ln x)^2}{x}\,dx = \frac{1}{3}(\ln x)^3 + C$.
>
> \# The factor $\tfrac{1}{x}$ is the derivative of $\ln x$, which is the sign to substitute $u = \ln x$. Check: $\Big[\tfrac{1}{3}(\ln x)^3\Big]' = (\ln x)^2 \cdot \tfrac{1}{x}$.

### ST 6.2.75
Question: [[CAL1 HW 6.2 Questions#ST 6.2.75|ST 6.2.75]]

> [!solution] Solution
> Let $u = 1 + \cos^2 x$. Then $du = 2\cos x\,(-\sin x)\,dx = -\sin 2x\,dx$.
> $$
> \int \frac{\sin 2x}{1 + \cos^2 x}\,dx = -\int \frac{du}{u} = -\ln\lvert u \rvert + C = -\ln(1 + \cos^2 x) + C
> $$
> Hence $\displaystyle\int \frac{\sin 2x}{1 + \cos^2 x}\,dx = -\ln(1 + \cos^2 x) + C$.
>
> \# $\sin 2x = 2\sin x\cos x$ is, up to the sign, the derivative of the denominator, so the integral has the form $\int \tfrac{u'}{u} = \ln\lvert u \rvert$. The absolute value can be dropped because $1 + \cos^2 x \ge 1 > 0$.
