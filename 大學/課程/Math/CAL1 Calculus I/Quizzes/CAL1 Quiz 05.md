---
course: [CAL1]
semester: "115-1"
chapter: ["4.1", "4.2", "4.3", "4.4"]
tags: [calculus, quiz, integrals]
source:
  - "CAL1 G-Quiz 5 (2026-11-23, sections 4.1-4.4), graded scan"
  - "[[CAL1 Quiz 05 p1.jpg]]"
  - "[[CAL1 Quiz 05 p2.jpg]]"
created: 2026-12-01
score: "10/12"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
> [!abstract] Result: 10/12
> - Q1 Derivative of an integral with variable limits: 2/2, by the [[Fundamental Theorem of Calculus]] and the chain rule.
> - Q2 Find $f$ and $a$: 1/2. $f(x) = -x^{7/2}$ is right; $a$ was not found ($a = 36$).
> - Q3 [[Riemann Sum]] as an integral: 2/2.
> - Q4 Evaluate the integral: 5/6. In (a) the antiderivative of $8x$ is written $4x$; the answer is $-19$, not $5$. In (b) the coefficient $2$ of $x^{-1/2}$ was dropped, so the last term should be $4x^{1/2}$ (not marked).
> - From the homework: Q1 is like [[CAL1 HW 4.3 Questions#ST 4.3.61|ST 4.3.61]]; Q2 is [[CAL1 HW 4.3 Questions#ST 4.3.81|ST 4.3.81]] with other numbers; Q3 is [[CAL1 HW 4.3 Questions#ST 4.3.73|ST 4.3.73]] with other terms; Q4 (a) is [[CAL1 HW 4.4 Questions#ST 4.4.45|ST 4.4.45]] with other numbers, and (c) is [[CAL1 HW 4.4 Questions#ST 4.4.18|ST 4.4.18]] as a definite integral.

## Q1 Derivative of an Integral

> [!question]
> 1. (2 points) Find the derivative of the function $f(x) = \int_{x^{3}}^{\sqrt{x}} \tan(t^{4})\,dt$.

> [!attempt] My answer: 2/2
> $$
> \begin{aligned}
> f'(x) &= \frac{d}{dx}\left(\int_{0}^{\sqrt{x}} \tan(t^{4})\,dt - \int_{0}^{x^{3}} \tan(t^{4})\,dt\right) \\
> &= \tan(\sqrt{x})^{4} \cdot \frac{1}{2}x^{-\frac{1}{2}} - \tan(x^{3})^{4} \cdot 3x^{2} \\
> &= \tan x^{2} \cdot \frac{1}{2}x^{-\frac{1}{2}} - \tan x^{12} \cdot 3x^{2}
> \end{aligned}
> $$
> The grader wrote −0 beside the last line and drew a ✓ under it.

> [!solution]- Solution
> $$
> \begin{aligned}
> f(x) &= \int_{0}^{\sqrt{x}} \tan(t^{4})\,dt - \int_{0}^{x^{3}} \tan(t^{4})\,dt \\
> f'(x) &= \tan\left((\sqrt{x})^{4}\right) \cdot (\sqrt{x})' - \tan\left((x^{3})^{4}\right) \cdot (x^{3})' \\
> &= \tan(x^{2}) \cdot \frac{1}{2\sqrt{x}} - \tan(x^{12}) \cdot 3x^{2}
> \end{aligned}
> $$
>
> \# The Fundamental Theorem of Calculus differentiates $\int_{0}^{u} \tan(t^{4})\,dt$ with respect to $u$, giving $\tan(u^{4})$; the chain rule then multiplies by $u'$. Splitting at a constant ($0$ here) first gives each integral a constant lower limit.

## Q2 Find f and a

> [!question]
> 2. (2 points) Find a function $f$ and a number $a$ such that
> $$
> \frac{1}{3} + \int_{a}^{x} \frac{f(t)}{t^{5}}\,dt = \frac{2}{\sqrt{x}} \qquad \text{for all } x > 0.
> $$

> [!attempt] My answer: 1/2
> $$
> \begin{aligned}
> &\frac{1}{3} + \int_{a}^{x} \frac{f(t)}{t^{5}}\,dt = \frac{2}{\sqrt{x}} \\
> &\implies \int_{a}^{x} \frac{f(t)}{t^{5}}\,dt = \frac{2}{\sqrt{x}} - \frac{1}{3} \\
> &\implies \frac{f(x)}{x^{5}} \cdot 1 = -x^{-\frac{3}{2}} \\
> &\implies f(x) = -x^{\frac{7}{2}},\quad a > 0
> \end{aligned}
> $$
> The grader wrote $\frac{d}{dx}$ over the third $\implies$, drew a ✓ at $f(x)$, and wrote "−1 $a = ?$" below.

> [!failure] Mistake: a is not found
> The question asks for a number $a$; "$a > 0$" only says where $a$ may lie. Differentiating removes the constant $\frac{1}{3}$, so it cannot give $a$. Put $x = a$ instead: $\int_{a}^{a} = 0$, so $\frac{1}{3} = \frac{2}{\sqrt{a}}$, $\sqrt{a} = 6$, $a = 36$.

> [!solution]- Solution
> $$
> \begin{aligned}
> &\frac{d}{dx}:\quad \frac{f(x)}{x^{5}} = \frac{d}{dx}\left(2x^{-\frac{1}{2}}\right) = -x^{-\frac{3}{2}} \implies f(x) = -x^{-\frac{3}{2}} \cdot x^{5} = -x^{\frac{7}{2}} \\[4pt]
> &x = a:\quad \frac{1}{3} + \int_{a}^{a} \frac{f(t)}{t^{5}}\,dt = \frac{1}{3} + 0 = \frac{2}{\sqrt{a}} \implies \sqrt{a} = 6 \implies a = 36
> \end{aligned}
> $$
> Hence $f(x) = -x^{\frac{7}{2}}$ and $a = 36$.
>
> \# Differentiating finds $f$; the value at the one point $x = a$, where the integral is $0$, finds $a$. Check: $\frac{1}{3} + \int_{36}^{x} \left(-t^{-\frac{3}{2}}\right) dt = \frac{1}{3} + \left[2t^{-\frac{1}{2}}\right]_{36}^{x} = \frac{1}{3} + \frac{2}{\sqrt{x}} - \frac{2}{6} = \frac{2}{\sqrt{x}}$.

## Q3 Riemann Sum

> [!question]
> 3. (2 points) Evaluate the limit by first recognizing the sum as a Riemann sum for a function defined on $[0, 1]$.
> $$
> \lim_{n \to \infty} \sum_{i=1}^{n} \left[\frac{3i^{4}}{n^{5}} - \frac{i}{n^{2}}\right]
> $$

> [!attempt] My answer: 2/2
> $$
> \begin{aligned}
> &\sum_{i=1}^{n} \left[\frac{3i^{4}}{n^{5}} - \frac{i}{n^{2}}\right] \\
> &\sum_{i=1}^{n} \frac{1}{n}\left[3 \cdot \frac{i^{4}}{n^{4}} - \frac{i}{n}\right] \\
> &= R_{n}
> \end{aligned}
> $$
> To the right, behind a vertical line:
> $$
> \begin{aligned}
> \lim_{n \to \infty} R_{n} &= \int_{0}^{1} (3x^{4} - x)\,dx \\
> &= \frac{3}{5}x^{5} - \frac{1}{2}x^{2}\,\Big|_{0}^{1} \\
> &= \frac{3}{5} - \frac{1}{2} \\
> &= \frac{1}{10}
> \end{aligned}
> $$
> The grader wrote −0 beside the left column and drew a ✓ under the integrand and at $\frac{1}{10}$.

> [!solution]- Solution
> $$
> \begin{aligned}
> \sum_{i=1}^{n} \left[\frac{3i^{4}}{n^{5}} - \frac{i}{n^{2}}\right] &= \sum_{i=1}^{n} \left[3\left(\frac{i}{n}\right)^{4} - \frac{i}{n}\right]\frac{1}{n} = \sum_{i=1}^{n} f(x_{i})\,\Delta x, \\
> &\qquad f(x) = 3x^{4} - x,\ \Delta x = \frac{1}{n},\ x_{i} = \frac{i}{n} \\[4pt]
> \lim_{n \to \infty} \sum_{i=1}^{n} \left[\frac{3i^{4}}{n^{5}} - \frac{i}{n^{2}}\right] &= \int_{0}^{1} (3x^{4} - x)\,dx = \left[\frac{3}{5}x^{5} - \frac{1}{2}x^{2}\right]_{0}^{1} = \frac{3}{5} - \frac{1}{2} = \frac{1}{10}
> \end{aligned}
> $$
>
> \# Take out $\frac{1}{n}$ as $\Delta x$; what is left must depend on $i$ only through $\frac{i}{n}$, and that is $f(x_{i})$ with the right endpoints $x_{i} = \frac{i}{n}$ of $[0, 1]$.

## Q4 Evaluate the Integral

> [!question]
> 4. (6 points) Evaluate the integral.
> - (a) $\int_{-2}^{1} (x - 7\lvert x \rvert)\,dx$
> - (b) $\int \frac{x^{3}+3x+2}{\sqrt{x}}\,dx$
> - (c) $\int_{\pi/6}^{\pi/3} \sec x\,(\sec x + \tan x)\,dx$

> [!attempt] My answer: 5/6
> **(a)**
> $$
> \begin{aligned}
> &= \int_{0}^{1} (x - 7x)\,dx + \int_{-2}^{0} (x - 7(-x))\,dx \\
> &= \int_{0}^{1} (-6x)\,dx + \int_{-2}^{0} 8x\,dx \\
> &= -3x^{2}\,\Big|_{0}^{1} + 4(x)\,\Big|_{-2}^{0} \\
> &= (-3) + (0 - (-8)) \\
> &= 5 \quad \text{✗}
> \end{aligned}
> $$
>
> **(b)**
> $$
> \begin{aligned}
> &= \int \left(x^{\frac{5}{2}} + 3x^{\frac{1}{2}} + x^{-\frac{1}{2}}\right) dx \\
> &= \frac{2}{7}x^{\frac{7}{2}} + 2x^{\frac{3}{2}} + 2x^{\frac{1}{2}} + C
> \end{aligned}
> $$
>
> **(c)**
> $$
> \begin{aligned}
> &= \int_{\frac{\pi}{6}}^{\frac{\pi}{3}} \sec^{2} x + \sec x \tan x\,dx \\
> &= \tan x + \sec x\,\Big|_{\frac{\pi}{6}}^{\frac{\pi}{3}} \\
> &= \left(\tan\frac{\pi}{3} + \sec\frac{\pi}{3}\right) - \left(\tan\frac{\pi}{6} + \sec\frac{\pi}{6}\right) \\
> &= (\sqrt{3} + 2) - \left(\frac{1}{\sqrt{3}} + \frac{2}{\sqrt{3}}\right) \\
> &= 2 + \sqrt{3} - \sqrt{3} \\
> &= 2
> \end{aligned}
> $$
> In (a) the grader drew a ✓ after $\int_{-2}^{0} 8x\,dx$, circled the $x$ of $4(x)$ and wrote $x^{2}$ over it, circled the $-8$ and wrote $16$ over it, wrote −1 in the margin, and marked the answer with ✗. In (b) and (c) the grader wrote −0 and drew a ✓.

> [!failure] Mistake: (a) the antiderivative of 8x is 4x², not 4x
> $\left(4x^{2}\right)' = 8x$, so $\int_{-2}^{0} 8x\,dx = 4x^{2}\,\Big|_{-2}^{0} = 0 - 16 = -16$, and the answer is $-3 - 16 = -19$. A quick check would have caught the $5$: $x - 7\lvert x \rvert \le \lvert x \rvert - 7\lvert x \rvert = -6\lvert x \rvert \le 0$, so the integral cannot be positive.

> [!failure] Mistake: (b) the 2 of 2/√x was dropped (not marked)
> $\frac{2}{\sqrt{x}} = 2x^{-\frac{1}{2}}$, not $x^{-\frac{1}{2}}$, so the last term is $\int 2x^{-\frac{1}{2}}\,dx = 4x^{\frac{1}{2}}$. Differentiating the answer shows it: $\left(2x^{\frac{1}{2}}\right)' = x^{-\frac{1}{2}} \ne \frac{2}{\sqrt{x}}$. The grader did not mark it.

> [!solution]- Solution
> **(a)** $\lvert x \rvert = -x$ on $[-2, 0]$ and $\lvert x \rvert = x$ on $[0, 1]$:
> $$
> \begin{aligned}
> \int_{-2}^{1} (x - 7\lvert x \rvert)\,dx &= \int_{-2}^{0} (x + 7x)\,dx + \int_{0}^{1} (x - 7x)\,dx = \int_{-2}^{0} 8x\,dx + \int_{0}^{1} (-6x)\,dx \\
> &= \left[4x^{2}\right]_{-2}^{0} + \left[-3x^{2}\right]_{0}^{1} = (0 - 16) + (-3 - 0) = -19
> \end{aligned}
> $$
>
> **(b)**
> $$
> \int \frac{x^{3}+3x+2}{\sqrt{x}}\,dx = \int \left(x^{\frac{5}{2}} + 3x^{\frac{1}{2}} + 2x^{-\frac{1}{2}}\right) dx = \frac{2}{7}x^{\frac{7}{2}} + 2x^{\frac{3}{2}} + 4x^{\frac{1}{2}} + C
> $$
>
> **(c)**
> $$
> \begin{aligned}
> \int_{\pi/6}^{\pi/3} \sec x\,(\sec x + \tan x)\,dx &= \int_{\pi/6}^{\pi/3} (\sec^{2} x + \sec x \tan x)\,dx = \Big[\tan x + \sec x\Big]_{\pi/6}^{\pi/3} \\
> &= (\sqrt{3} + 2) - \left(\frac{1}{\sqrt{3}} + \frac{2}{\sqrt{3}}\right) = \sqrt{3} + 2 - \sqrt{3} = 2
> \end{aligned}
> $$
>
> \# (a) Split at $0$, where $\lvert x \rvert$ changes formula. (b) Dividing by $\sqrt{x} = x^{\frac{1}{2}}$ lowers each exponent by $\frac{1}{2}$ and keeps each coefficient; after integrating, differentiate the answer once to check it. (c) $(\tan x)' = \sec^{2} x$ and $(\sec x)' = \sec x \tan x$; $\frac{1}{\sqrt{3}} + \frac{2}{\sqrt{3}} = \frac{3}{\sqrt{3}} = \sqrt{3}$.
