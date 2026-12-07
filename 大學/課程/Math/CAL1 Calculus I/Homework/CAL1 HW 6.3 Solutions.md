---
course: [CAL1]
semester: "115-1"
chapter: ["6.3"]
tags: [calculus, homework, solutions, exponentials, derivatives, integrals]
source:
  - "Own solutions; computations checked with sympy"
  - "Stewart, Calculus, §6.3*, pp. 460-464, scanned PDF (the definition of e^x as the inverse of ln, its properties, laws of exponents, derivative and integral)"
created: 2026-12-07
questions: "[[CAL1 HW 6.3 Questions]]"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
## Answer Key

| Exercise | Answer |
| --- | --- |
| [[CAL1 HW 6.3 Questions#ST 6.3.5\|ST 6.3.5]] | (a) $x = \tfrac{e^3 - 2}{4} \approx 4.521$; (b) $x = \tfrac{3 + \ln 12}{2} \approx 2.742$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.7\|ST 6.3.7]] | (a) $x = \tfrac{1 + \sqrt{5}}{2} \approx 1.618$; (b) $x = -\tfrac{1}{2}\ln(e - 1) \approx -0.271$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.9\|ST 6.3.9]] | (a) $x = 0$ or $x = \ln 2$; (b) $x = \ln(\ln 10)$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.13\|ST 6.3.13]] | (a) $0 < x < 1$; (b) $x > \ln 5$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.19\|ST 6.3.19]] | (a) $\big(-\infty, \tfrac{1}{2}\ln 3\big]$; (b) $f^{-1}(x) = \tfrac{1}{2}\ln(3 - x^2)$, domain $[0, \sqrt{3})$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.21\|ST 6.3.21]] | $f^{-1}(x) = 2 + e^{x/3}$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.23\|ST 6.3.23]] | $f^{-1}(x) = 1 - \ln x$, $x > 0$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.27\|ST 6.3.27]] | $0$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.29\|ST 6.3.29]] | $0$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.37\|ST 6.3.37]] | $y' = e^{\tan\theta}\sec^2\theta$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.39\|ST 6.3.39]] | $f'(x) = \dfrac{xe^x(x^3 + 2e^x)}{(x^2 + e^x)^2}$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.43\|ST 6.3.43]] | $f'(t) = e^{at}(a\sin bt + b\cos bt)$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.47\|ST 6.3.47]] | $g'(u) = u\tan(u^2)\sqrt{\sec(u^2)}\,e^{\sqrt{\sec(u^2)}}$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.49\|ST 6.3.49]] | $g'(x) = \dfrac{e^x}{(1 + e^x)^2}\cos\Big(\dfrac{e^x}{1 + e^x}\Big)$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.51\|ST 6.3.51]] | $y = 2x + 1$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.53\|ST 6.3.53]] | $y' = \dfrac{y(y - e^{x/y})}{y^2 - xe^{x/y}}$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.57\|ST 6.3.57]] | $r = -2$ or $r = -4$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.59\|ST 6.3.59]] | $f^{(n)}(x) = 2^{n}e^{2x}$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.67\|ST 6.3.67]] | $f(0) = -1$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.83\|ST 6.3.83]] | $\tfrac{2}{3}(1 + e^x)^{3/2} + C$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.85\|ST 6.3.85]] | $\tfrac{1}{2}e^{2x} + 2x - \tfrac{1}{2}e^{-2x} + C$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.87\|ST 6.3.87]] | $\dfrac{1}{1 - e^u} + C$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.89\|ST 6.3.89]] | $e - \sqrt{e} \approx 1.070$ |
| [[CAL1 HW 6.3 Questions#ST 6.3.92\|ST 6.3.92]] | $e - \tfrac{1}{e} + \tfrac{10}{3} \approx 5.684$ |

## ST §6.3* The Natural Exponential Function

> [!note] Note
> The facts that the answers use, each under its name.
> - **[[Natural Exponential Function]]** (definition, textbook p. 460): $\ln$ is increasing, so it has an inverse, and $e^x$ is defined as that inverse: $e^x = y \iff \ln y = x$. The cancellation equations are $e^{\ln x} = x$ for $x > 0$ and $\ln(e^x) = x$ for all $x$. In particular $e^0 = 1$ and $\ln e = 1$.
> - **Properties of $e^x$** (p. 461): $e^x$ is increasing and continuous, with domain $\mathbb{R}$ and range $(0, \infty)$, so $e^x > 0$ for all $x$; $\lim_{x \to -\infty} e^x = 0$ and $\lim_{x \to \infty} e^x = \infty$. In the same way $\ln x$ is increasing, with domain $(0, \infty)$ and range $\mathbb{R}$.
> - **Increasing functions keep inequalities**: $a < b \iff e^a < e^b$, and $a < b \iff \ln a < \ln b$ for $a, b > 0$. So $\ln x < 0 \iff 0 < x < 1$.
> - **[[Laws of Logarithms]]** (§6.2*): $\ln(xy) = \ln x + \ln y$ for $x, y > 0$. **Laws of exponents** (p. 462): $e^{x + y} = e^xe^y$, $e^{x - y} = \dfrac{e^x}{e^y}$, $(e^x)^r = e^{rx}$.
> - **Derivative** (pp. 462-463): $\dfrac{d}{dx}(e^x) = e^x$, and with the [[Chain Rule]] $\dfrac{d}{dx}(e^u) = e^u\dfrac{du}{dx}$: copy the exponential, then multiply by the derivative of the exponent.
> - **Integral** (p. 464): $\displaystyle\int e^x\,dx = e^x + C$. With the [[Substitution Rule]] (§4.5), $\displaystyle\int e^{kx}\,dx = \tfrac{1}{k}e^{kx} + C$ for $k \ne 0$.
> - **[[Inverse Function|Finding an inverse]]** (§6.1): write $y = f(x)$, solve for $x$, interchange $x$ and $y$; the domain of $f^{-1}$ is the range of $f$.
> - **[[Squeeze Theorem]]** (§1.6), **[[Implicit Differentiation]]** (§2.6), **[[First Derivative Test for Absolute Extreme Values]]** (§3.7), and the **[[Area Between Curves|area between curves]]** with respect to $y$ (§5.1): $A = \int_c^d (x_R - x_L)\,dy$.
> - Each answer is written as on an exam paper and ends with a Hence line. In the figures $f$ is blue, $f^{-1}$ red, and $y = x$ gray dashed; dotted lines are asymptotes. A paragraph that starts with \# is a remark and is not part of the answer.

### ST 6.3.5
Question: [[CAL1 HW 6.3 Questions#ST 6.3.5|ST 6.3.5]]

> [!solution] Solution
> **(a)** The equation needs $4x + 2 > 0$.
> $$
> \ln(4x + 2) = 3 \iff 4x + 2 = e^3 \iff x = \frac{e^3 - 2}{4}
> $$
> Here $4x + 2 = e^3 > 0$. Hence $x = \dfrac{e^3 - 2}{4} \approx 4.521$.
>
> **(b)**
> $$
> e^{2x - 3} = 12 \iff 2x - 3 = \ln 12 \iff x = \frac{3 + \ln 12}{2}
> $$
> Hence $x = \dfrac{3 + \ln 12}{2} \approx 2.742$.
>
> \# Both parts use $\ln y = x \iff e^x = y$. In (a) the unknown is inside $\ln$, so apply $e$ to both sides: $e^{\ln(4x + 2)} = 4x + 2$. In (b) the unknown is in the exponent, so take $\ln$ of both sides: $\ln(e^{2x - 3}) = 2x - 3$. Decimals: $e^3 \approx 20.0855$ and $\ln 12 \approx 2.4849$.

### ST 6.3.7
Question: [[CAL1 HW 6.3 Questions#ST 6.3.7|ST 6.3.7]]

> [!solution] Solution
> **(a)** Domain: $x > 0$ and $x - 1 > 0$, so $x > 1$.
> $$
> \begin{aligned}
> \ln x + \ln(x - 1) = 0 &\implies \ln\big(x(x - 1)\big) = 0 \implies x^2 - x = e^0 = 1 \\
> &\implies x^2 - x - 1 = 0 \implies x = \frac{1 \pm \sqrt{5}}{2}
> \end{aligned}
> $$
> $x > 1$, so $x = \dfrac{1 - \sqrt{5}}{2} \approx -0.618$ is rejected.
> Hence $x = \dfrac{1 + \sqrt{5}}{2} \approx 1.618$.
>
> **(b)**
> $$
> e - e^{-2x} = 1 \implies e^{-2x} = e - 1 \implies -2x = \ln(e - 1) \implies x = -\frac{1}{2}\ln(e - 1)
> $$
> ($e - 1 > 0$, so $\ln(e - 1)$ is defined.) Hence $x = -\tfrac{1}{2}\ln(e - 1) \approx -0.271$.
>
> \# In (a) the law $\ln a + \ln b = \ln(ab)$ holds only for $a, b > 0$, so find the domain first; it is what rejects the negative root. In (b) the first $e$ is a number, $e \approx 2.718$, so $e - 1 \approx 1.718$ and $\ln(e - 1) \approx 0.541$.

### ST 6.3.9
Question: [[CAL1 HW 6.3 Questions#ST 6.3.9|ST 6.3.9]]

> [!solution] Solution
> **(a)** Let $t = e^x > 0$. Then $e^{2x} = (e^x)^2 = t^2$:
> $$
> t^2 - 3t + 2 = 0 \implies (t - 1)(t - 2) = 0 \implies t = 1 \ \text{or} \ t = 2
> $$
> $e^x = 1 \implies x = \ln 1 = 0$; $e^x = 2 \implies x = \ln 2$.
> Hence $x = 0$ or $x = \ln 2$.
>
> **(b)**
> $$
> e^{e^x} = 10 \implies e^x = \ln 10 \implies x = \ln(\ln 10)
> $$
> ($\ln 10 > 0$, so $\ln(\ln 10)$ is defined.) Hence $x = \ln(\ln 10) \approx 0.834$.
>
> \# (a) is a quadratic equation in $e^x$. Both roots $t = 1, 2$ are positive, so both give a solution; a root $t \le 0$ would have to be rejected because $e^x > 0$. In (b) take $\ln$ twice: $\ln(e^{e^x}) = e^x$, then $\ln(e^x) = x$.

### ST 6.3.13
Question: [[CAL1 HW 6.3 Questions#ST 6.3.13|ST 6.3.13]]

> [!solution] Solution
> **(a)** Domain: $x > 0$. Since $\ln$ is increasing and $\ln 1 = 0$,
> $$
> \ln x < 0 = \ln 1 \iff x < 1
> $$
> Hence $0 < x < 1$, that is, $x \in (0, 1)$.
>
> **(b)** Since $\ln$ is increasing,
> $$
> e^x > 5 \iff \ln(e^x) > \ln 5 \iff x > \ln 5
> $$
> Hence $x > \ln 5$, that is, $x \in (\ln 5, \infty)$.
>
> \# Applying an increasing function to both sides keeps the direction of the inequality. In (a) the condition $x > 0$ belongs to the answer, because $\ln x$ is not defined for $x \le 0$. $\ln 5 \approx 1.609$.

### ST 6.3.19
Question: [[CAL1 HW 6.3 Questions#ST 6.3.19|ST 6.3.19]]

> [!solution] Solution
> **(a)**
> $$
> 3 - e^{2x} \ge 0 \iff e^{2x} \le 3 \iff 2x \le \ln 3 \iff x \le \frac{1}{2}\ln 3
> $$
> Hence the domain of $f$ is $\big(-\infty, \tfrac{1}{2}\ln 3\big]$.
>
> **(b)** Range of $f$: $x \le \tfrac{1}{2}\ln 3 \implies 0 < e^{2x} \le 3 \implies 0 \le 3 - e^{2x} < 3 \implies 0 \le y < \sqrt{3}$.
> $$
> y = \sqrt{3 - e^{2x}} \implies y^2 = 3 - e^{2x} \implies e^{2x} = 3 - y^2 \implies x = \frac{1}{2}\ln(3 - y^2)
> $$
> Interchange $x$ and $y$: $y = \tfrac{1}{2}\ln(3 - x^2)$.
> Hence $f^{-1}(x) = \tfrac{1}{2}\ln(3 - x^2)$, with domain $[0, \sqrt{3})$.
>
> ![ST 6.3.19 figure|400](../Attachments/CAL1%20HW%206.3%20Solutions%20fig%2019.png)
>
> \# $f$ is one-to-one: $e^{2x}$ is increasing, so $3 - e^{2x}$ and its square root are decreasing. The domain of $f^{-1}$ is the range of $f$, not the set where the formula makes sense: $\tfrac{1}{2}\ln(3 - x^2)$ is defined on $(-\sqrt{3}, \sqrt{3})$, but $f(x) \ge 0$. The value $\sqrt{3}$ is never reached because $e^{2x} > 0$; $f(x) \to \sqrt{3}$ as $x \to -\infty$, and reflected about $y = x$ this asymptote becomes the vertical asymptote $x = \sqrt{3}$ of $f^{-1}$.

### ST 6.3.21
Question: [[CAL1 HW 6.3 Questions#ST 6.3.21|ST 6.3.21]]

> [!solution] Solution
> Let $f(x) = 3\ln(x - 2)$, $x > 2$.
> $$
> y = 3\ln(x - 2) \implies \ln(x - 2) = \frac{y}{3} \implies x - 2 = e^{y/3} \implies x = 2 + e^{y/3}
> $$
> Interchange $x$ and $y$: $y = 2 + e^{x/3}$.
> Hence $f^{-1}(x) = 2 + e^{x/3}$ for all real $x$.
>
> ![ST 6.3.21 figure|400](../Attachments/CAL1%20HW%206.3%20Solutions%20fig%2021.png)
>
> \# The range of $\ln$ is $\mathbb{R}$, so the range of $f$, and with it the domain of $f^{-1}$, is all of $\mathbb{R}$. Check: $f^{-1}\big(f(x)\big) = 2 + e^{\ln(x - 2)} = 2 + (x - 2) = x$. The vertical asymptote $x = 2$ of $f$ reflects into the horizontal asymptote $y = 2$ of $f^{-1}$.

### ST 6.3.23
Question: [[CAL1 HW 6.3 Questions#ST 6.3.23|ST 6.3.23]]

> [!solution] Solution
> Let $f(x) = e^{1 - x}$. Its range is $(0, \infty)$.
> $$
> y = e^{1 - x} \implies \ln y = 1 - x \implies x = 1 - \ln y
> $$
> Interchange $x$ and $y$: $y = 1 - \ln x$.
> Hence $f^{-1}(x) = 1 - \ln x$, $x > 0$.
>
> ![ST 6.3.23 figure|400](../Attachments/CAL1%20HW%206.3%20Solutions%20fig%2023.png)
>
> \# $e^{\text{anything}} > 0$, so the range of $f$, which is the domain of $f^{-1}$, is $(0, \infty)$. Check: $f\big(f^{-1}(x)\big) = e^{1 - (1 - \ln x)} = e^{\ln x} = x$ for $x > 0$. The graphs meet on $y = x$ at $(1, 1)$, since $f(1) = e^0 = 1$.

### ST 6.3.27
Question: [[CAL1 HW 6.3 Questions#ST 6.3.27|ST 6.3.27]]

> [!solution] Solution
> As $x \to 2^{+}$: $2 - x \to 0^{-}$, so $t = \dfrac{3}{2 - x} \to -\infty$.
> $$
> \lim_{x \to 2^{+}} e^{3/(2 - x)} = \lim_{t \to -\infty} e^{t} = 0
> $$
> Hence $\displaystyle\lim_{x \to 2^{+}} e^{3/(2 - x)} = 0$.
>
> \# The sign decides everything. For $x$ a little larger than $2$, say $x = 2.01$: $2 - x = -0.01$ and $\tfrac{3}{-0.01} = -300$, and $e^{-300}$ is almost $0$. From the left (Exercise 28) the exponent tends to $+\infty$ and the limit is $\infty$, so the two-sided limit at $2$ does not exist.

### ST 6.3.29
Question: [[CAL1 HW 6.3 Questions#ST 6.3.29|ST 6.3.29]]

> [!solution] Solution
> $-1 \le \cos x \le 1$ and $e^{-2x} > 0$, so
> $$
> -e^{-2x} \le e^{-2x}\cos x \le e^{-2x}
> $$
> Let $t = -2x$. As $x \to \infty$, $t \to -\infty$, so $\displaystyle\lim_{x \to \infty} e^{-2x} = \lim_{t \to -\infty} e^{t} = 0$, and $\displaystyle\lim_{x \to \infty} (-e^{-2x}) = 0$.
> Hence, by the Squeeze Theorem, $\displaystyle\lim_{x \to \infty} (e^{-2x}\cos x) = 0$.
>
> ![ST 6.3.29 figure|440](../Attachments/CAL1%20HW%206.3%20Solutions%20fig%2029.png)
>
> \# The product law cannot be used, because $\lim_{x \to \infty} \cos x$ does not exist. Multiplying $-1 \le \cos x \le 1$ by $e^{-2x}$ keeps both inequalities because $e^{-2x} > 0$. In the figure the graph stays between the two red dashed curves, which both go to $0$.

### ST 6.3.37
Question: [[CAL1 HW 6.3 Questions#ST 6.3.37|ST 6.3.37]]

> [!solution] Solution
> Chain Rule with $u = \tan\theta$:
> $$
> y' = e^{\tan\theta} \cdot \frac{d}{d\theta}(\tan\theta) = e^{\tan\theta}\sec^2\theta
> $$
> Hence $y' = e^{\tan\theta}\sec^2\theta$.
>
> \# $\dfrac{d}{d\theta}(e^u) = e^u\dfrac{du}{d\theta}$: the exponential stays as it is, and the derivative of the exponent comes down as a factor.

### ST 6.3.39
Question: [[CAL1 HW 6.3 Questions#ST 6.3.39|ST 6.3.39]]

> [!solution] Solution
> $(x^2e^x)' = 2xe^x + x^2e^x = xe^x(x + 2)$ and $(x^2 + e^x)' = 2x + e^x$. Quotient Rule:
> $$
> \begin{aligned}
> f'(x) &= \frac{xe^x(x + 2)(x^2 + e^x) - x^2e^x(2x + e^x)}{(x^2 + e^x)^2} \\
> &= \frac{xe^x\big[(x + 2)(x^2 + e^x) - x(2x + e^x)\big]}{(x^2 + e^x)^2} \\
> &= \frac{xe^x\big[x^3 + xe^x + 2x^2 + 2e^x - 2x^2 - xe^x\big]}{(x^2 + e^x)^2} = \frac{xe^x(x^3 + 2e^x)}{(x^2 + e^x)^2}
> \end{aligned}
> $$
> Hence $f'(x) = \dfrac{xe^x(x^3 + 2e^x)}{(x^2 + e^x)^2}$.
>
> \# Factor $xe^x$ out of both terms of the numerator before expanding; then $xe^x$ and $2x^2$ cancel inside the bracket.

### ST 6.3.43
Question: [[CAL1 HW 6.3 Questions#ST 6.3.43|ST 6.3.43]]

> [!solution] Solution
> Product Rule, and the Chain Rule for each factor:
> $$
> f'(t) = (e^{at})'\sin bt + e^{at}(\sin bt)' = ae^{at}\sin bt + e^{at} \cdot b\cos bt
> $$
> Hence $f'(t) = e^{at}(a\sin bt + b\cos bt)$.
>
> \# $a$ and $b$ are constants: $(e^{at})' = e^{at} \cdot a$ and $(\sin bt)' = \cos bt \cdot b$.

### ST 6.3.47
Question: [[CAL1 HW 6.3 Questions#ST 6.3.47|ST 6.3.47]]

> [!solution] Solution
> $\sec u^2$ means $\sec(u^2)$. Chain Rule, from the outside in:
> $$
> \begin{aligned}
> g'(u) &= e^{\sqrt{\sec(u^2)}} \cdot \frac{d}{du}\sqrt{\sec(u^2)} \\
> &= e^{\sqrt{\sec(u^2)}} \cdot \frac{1}{2\sqrt{\sec(u^2)}} \cdot \frac{d}{du}\sec(u^2) \\
> &= e^{\sqrt{\sec(u^2)}} \cdot \frac{1}{2\sqrt{\sec(u^2)}} \cdot \sec(u^2)\tan(u^2) \cdot 2u
> \end{aligned}
> $$
> Simplify with $\dfrac{\sec(u^2)}{\sqrt{\sec(u^2)}} = \sqrt{\sec(u^2)}$ and $\dfrac{2u}{2} = u$.
> Hence $g'(u) = u\tan(u^2)\sqrt{\sec(u^2)}\,e^{\sqrt{\sec(u^2)}}$.
>
> \# Four layers: $e^{\square}$, $\sqrt{\square}$, $\sec\square$, $u^2$. Each layer gives one factor: $e^{\square}$, $\tfrac{1}{2\sqrt{\square}}$, $\sec\square\tan\square$, $2u$. Where $g$ is defined, $\sec(u^2) > 0$, so the last simplification is allowed.

### ST 6.3.49
Question: [[CAL1 HW 6.3 Questions#ST 6.3.49|ST 6.3.49]]

> [!solution] Solution
> Quotient Rule for the inside:
> $$
> \frac{d}{dx}\Big(\frac{e^x}{1 + e^x}\Big) = \frac{e^x(1 + e^x) - e^x \cdot e^x}{(1 + e^x)^2} = \frac{e^x}{(1 + e^x)^2}
> $$
> Chain Rule:
> $$
> g'(x) = \cos\Big(\frac{e^x}{1 + e^x}\Big) \cdot \frac{e^x}{(1 + e^x)^2}
> $$
> Hence $g'(x) = \dfrac{e^x}{(1 + e^x)^2}\cos\Big(\dfrac{e^x}{1 + e^x}\Big)$.
>
> \# In the numerator, $e^x + e^{2x} - e^{2x} = e^x$, using $e^x \cdot e^x = e^{2x}$.

### ST 6.3.51
Question: [[CAL1 HW 6.3 Questions#ST 6.3.51|ST 6.3.51]]

> [!solution] Solution
> $(0, 1)$ is on the curve: $e^0\cos 0 + \sin 0 = 1$.
> $$
> y' = e^x\cos x - e^x\sin x + \cos x, \qquad y'(0) = 1 - 0 + 1 = 2
> $$
> Tangent line: $y - 1 = 2(x - 0)$.
> Hence $y = 2x + 1$.
>
> ![ST 6.3.51 figure|340](../Attachments/CAL1%20HW%206.3%20Solutions%20fig%2051.png)
>
> \# Product Rule: $(e^x\cos x)' = e^x\cos x + e^x(-\sin x)$.

### ST 6.3.53
Question: [[CAL1 HW 6.3 Questions#ST 6.3.53|ST 6.3.53]]

> [!solution] Solution
> Differentiate both sides with respect to $x$, where $y = y(x)$, using $\big(\tfrac{x}{y}\big)' = \tfrac{1 \cdot y - x \cdot y'}{y^2}$:
> $$
> e^{x/y} \cdot \frac{y - xy'}{y^2} = 1 - y'
> $$
> Multiply by $y^2$ and collect the $y'$ terms:
> $$
> \begin{aligned}
> ye^{x/y} - xe^{x/y}\,y' &= y^2 - y^2y' \\
> y^2y' - xe^{x/y}\,y' &= y^2 - ye^{x/y} \\
> y'\big(y^2 - xe^{x/y}\big) &= y\big(y - e^{x/y}\big)
> \end{aligned}
> $$
> Hence $y' = \dfrac{y(y - e^{x/y})}{y^2 - xe^{x/y}}$.
>
> \# On the curve $e^{x/y} = x - y$, so the answer can also be written without exponentials: $y - e^{x/y} = 2y - x$ and $y^2 - x(x - y) = y^2 + xy - x^2$, so $y' = \dfrac{y(2y - x)}{y^2 + xy - x^2}$.

### ST 6.3.57
Question: [[CAL1 HW 6.3 Questions#ST 6.3.57|ST 6.3.57]]

> [!solution] Solution
> $y = e^{rx}$, $y' = re^{rx}$, $y'' = r^2e^{rx}$.
> $$
> y'' + 6y' + 8y = r^2e^{rx} + 6re^{rx} + 8e^{rx} = e^{rx}(r^2 + 6r + 8) = e^{rx}(r + 2)(r + 4)
> $$
> $e^{rx} > 0$, so $y'' + 6y' + 8y = 0$ for all $x$ $\iff (r + 2)(r + 4) = 0 \iff r = -2$ or $r = -4$.
> Hence $r = -2$ or $r = -4$.
>
> \# The factor $e^{rx}$ is never $0$, so the differential equation becomes the quadratic $r^2 + 6r + 8 = 0$. Check $r = -2$: $4e^{-2x} - 12e^{-2x} + 8e^{-2x} = 0$.

### ST 6.3.59
Question: [[CAL1 HW 6.3 Questions#ST 6.3.59|ST 6.3.59]]

> [!solution] Solution
> $f'(x) = 2e^{2x}$, $f''(x) = 2 \cdot 2e^{2x} = 2^2e^{2x}$, $f'''(x) = 2^3e^{2x}$: each derivative multiplies by $2$.
> Claim: $f^{(n)}(x) = 2^{n}e^{2x}$ for $n \ge 1$.
> - $n = 1$: $f'(x) = 2e^{2x}$.
> - If $f^{(k)}(x) = 2^{k}e^{2x}$, then $f^{(k + 1)}(x) = 2^{k} \cdot 2e^{2x} = 2^{k + 1}e^{2x}$.
>
> Hence $f^{(n)}(x) = 2^{n}e^{2x}$.
>
> \# Chain Rule: $(e^{2x})' = e^{2x} \cdot 2$. A pattern seen in three derivatives is not yet a proof; the step from $k$ to $k + 1$ (induction) proves it for every $n$.

### ST 6.3.67
Question: [[CAL1 HW 6.3 Questions#ST 6.3.67|ST 6.3.67]]

> [!solution] Solution
> Domain $\mathbb{R}$. $f'(x) = 1 - e^x = 0 \iff e^x = 1 \iff x = 0$.
> - $x < 0$: $e^x < 1 \implies f'(x) > 0$, $f$ increasing.
> - $x > 0$: $e^x > 1 \implies f'(x) < 0$, $f$ decreasing.
>
> By the First Derivative Test for Absolute Extreme Values, $f$ has its absolute maximum at $x = 0$: $f(0) = 0 - e^0 = -1$.
> Hence the absolute maximum value is $-1$.
>
> ![ST 6.3.67 figure|400](../Attachments/CAL1%20HW%206.3%20Solutions%20fig%2067.png)
>
> \# $f$ increases up to $x = 0$ and decreases after it, so $f(0)$ is the largest value on all of $\mathbb{R}$, not only near $0$. The signs of $f'$ come from $e^x$ being increasing: $e^x < e^0 = 1$ for $x < 0$.

### ST 6.3.83
Question: [[CAL1 HW 6.3 Questions#ST 6.3.83|ST 6.3.83]]

> [!solution] Solution
> Let $u = 1 + e^x$. Then $du = e^x\,dx$.
> $$
> \int e^x\sqrt{1 + e^x}\,dx = \int \sqrt{u}\,du = \frac{2}{3}u^{3/2} + C = \frac{2}{3}(1 + e^x)^{3/2} + C
> $$
> Hence $\displaystyle\int e^x\sqrt{1 + e^x}\,dx = \frac{2}{3}(1 + e^x)^{3/2} + C$.
>
> \# The factor $e^x$ outside the root is exactly $du$. Check: $\dfrac{d}{dx}\Big[\tfrac{2}{3}(1 + e^x)^{3/2}\Big] = \tfrac{2}{3} \cdot \tfrac{3}{2}(1 + e^x)^{1/2} \cdot e^x = e^x\sqrt{1 + e^x}$.

### ST 6.3.85
Question: [[CAL1 HW 6.3 Questions#ST 6.3.85|ST 6.3.85]]

> [!solution] Solution
> $(e^x + e^{-x})^2 = e^{2x} + 2e^xe^{-x} + e^{-2x} = e^{2x} + 2 + e^{-2x}$, since $e^xe^{-x} = e^{0} = 1$.
> $$
> \int (e^{2x} + 2 + e^{-2x})\,dx = \frac{1}{2}e^{2x} + 2x - \frac{1}{2}e^{-2x} + C
> $$
> Hence $\displaystyle\int (e^x + e^{-x})^2\,dx = \frac{1}{2}e^{2x} + 2x - \frac{1}{2}e^{-2x} + C$.
>
> \# $\int e^{kx}\,dx = \tfrac{1}{k}e^{kx} + C$, so $k = 2$ gives $\tfrac{1}{2}e^{2x}$ and $k = -2$ gives $-\tfrac{1}{2}e^{-2x}$. The middle term is the constant $2$, which integrates to $2x$.

### ST 6.3.87
Question: [[CAL1 HW 6.3 Questions#ST 6.3.87|ST 6.3.87]]

> [!solution] Solution
> Let $v = 1 - e^u$. Then $dv = -e^u\,du$, so $e^u\,du = -dv$.
> $$
> \int \frac{e^u}{(1 - e^u)^2}\,du = \int \frac{-dv}{v^2} = -\int v^{-2}\,dv = v^{-1} + C = \frac{1}{1 - e^u} + C
> $$
> Hence $\displaystyle\int \frac{e^u}{(1 - e^u)^2}\,du = \frac{1}{1 - e^u} + C$.
>
> \# The variable is already called $u$, so the new variable needs another name. $-\int v^{-2}\,dv = -\dfrac{v^{-1}}{-1} = v^{-1}$. Check: $\dfrac{d}{du}(1 - e^u)^{-1} = -(1 - e^u)^{-2} \cdot (-e^u) = \dfrac{e^u}{(1 - e^u)^2}$.

### ST 6.3.89
Question: [[CAL1 HW 6.3 Questions#ST 6.3.89|ST 6.3.89]]

> [!solution] Solution
> Let $u = \dfrac{1}{x}$. Then $du = -\dfrac{1}{x^2}\,dx$. When $x = 1$, $u = 1$; when $x = 2$, $u = \tfrac{1}{2}$.
> $$
> \int_1^2 \frac{e^{1/x}}{x^2}\,dx = \int_1^{1/2} e^u\,(-du) = \int_{1/2}^{1} e^u\,du = \Big[e^u\Big]_{1/2}^{1} = e - e^{1/2}
> $$
> Hence $\displaystyle\int_1^2 \frac{e^{1/x}}{x^2}\,dx = e - \sqrt{e} \approx 1.070$.
>
> \# Reversing the limits of integration removes the minus sign. The answer must be positive, because the integrand is positive on $[1, 2]$.

### ST 6.3.92
Question: [[CAL1 HW 6.3 Questions#ST 6.3.92|ST 6.3.92]]

> [!solution] Solution
> ![ST 6.3.92 figure|440](../Attachments/CAL1%20HW%206.3%20Solutions%20fig%2092.png)
>
> Both curves are given as $x = \dots$: integrate with respect to $y$, from $y = -1$ to $y = 1$.
> On $[-1, 1]$: $x_R = e^y$, $x_L = y^2 - 2$, since $y^2 - 2 \le -1 < 0 < e^y$.
> $$
> \begin{aligned}
> A &= \int_{-1}^{1} \big[e^y - (y^2 - 2)\big]\,dy = \Big[e^y - \frac{y^3}{3} + 2y\Big]_{-1}^{1} \\
> &= \Big(e - \frac{1}{3} + 2\Big) - \Big(e^{-1} + \frac{1}{3} - 2\Big) = e - \frac{1}{e} + \frac{10}{3}
> \end{aligned}
> $$
> Hence the area is $e - \dfrac{1}{e} + \dfrac{10}{3} \approx 5.684$.
>
> \# A horizontal strip at height $y$ has length $x_R - x_L$ and width $dy$. Here the limits $y = \pm 1$ come from the two horizontal lines in the figure, not from intersection points: the two curves cross only at $y \approx -1.49$, outside the region.
