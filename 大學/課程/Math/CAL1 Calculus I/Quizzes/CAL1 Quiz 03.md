---
course: [CAL1]
semester: "115-1"
chapter: ["2.3", "2.4", "2.5"]
tags: [calculus, quiz, derivatives]
source:
  - "CAL1 G-Quiz 3 (2026-10-19, sections 2.3-2.5), graded scan"
  - "[[CAL1 Quiz 03 p1.jpg]]"
  - "[[CAL1 Quiz 03 p2.jpg]]"
created: 2026-12-01
score: "12/12"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
> [!abstract] Result: 12/12
> - Q1 Derivatives by the [[Chain Rule|chain rule]]: 6/6. In the last line of (b), $\sec^{2}(5x)$ is copied as $\sec^{2}(3x)$ (not marked).
> - Q2 A 78th derivative: 2/2. The [[Higher Derivatives|higher derivatives]] of $\cos(3x)$ repeat with period 4.
> - Q3 [[Quotient Rule]] at a point: 2/2. The derivative of $\cos x$ is taken after $x = \frac{\pi}{3}$ is put in (not marked).
> - Q4 A trigonometric limit without L'Hospital's rule: 2/2, by the [[Special Trigonometric Limits|limit]] $\lim_{x \to 0} \frac{\sin x}{x} = 1$.
> - From the homework: Q2 is [[CAL1 HW 2.4 Questions#ST 2.4.61|ST 2.4.61]] with $\cos(3x)$; Q3 is [[CAL1 HW 2.4 Questions#ST 2.4.38|ST 2.4.38]] (b); Q4 is worded like [[CAL1 HW 2.4 Questions#ST 2.4.55|ST 2.4.55]].

## Q1 Chain Rule

> [!question]
> 1. (6 points) Find the derivative of the function. (Don't simplify.)
> - (a) $y = \cos^{5}(\sin(x^{3}))$
> - (b) $y = \cos\left(\sqrt{\sin(\tan 5x) + \sqrt{x}}\right)$
> - (c) $f(t) = \left(\frac{t^{4}-1}{\cos t + \tan t}\right)^{7}$

> [!attempt] My answer: 6/6
> **(a)**
> $$
> \begin{aligned}
> y' &= 5 \cdot [\cos(\sin(x^{3}))]^{4}\,[\cos(\sin(x^{3}))]' \\
> &= 5\,[\cos(\sin(x^{3}))]^{4}\,[-\sin(\sin(x^{3}))] \cdot (\sin(x^{3}))' \\
> &= 5\,[\cos(\sin(x^{3}))]^{4} \cdot [-\sin(\sin(x^{3}))] \cdot \cos(x^{3}) \cdot 3x^{2}
> \end{aligned}
> $$
>
> **(b)**
> $$
> \begin{aligned}
> y' &= -\sin\left(\sqrt{\sin(\tan 5x) + \sqrt{x}}\right) \cdot \left(\sqrt{\sin(\tan 5x) + \sqrt{x}}\right)' \\
> &= -\sin\left(\sqrt{\sin(\tan 5x) + \sqrt{x}}\right) \cdot \frac{1}{2}[\sin(\tan 5x) + \sqrt{x}]^{-\frac{1}{2}} \cdot [\sin(\tan 5x) + \sqrt{x}]' \\
> &= -\sin\left(\sqrt{\sin(\tan 5x) + \sqrt{x}}\right) \cdot \frac{1}{2}[\sin(\tan 5x) + \sqrt{x}]^{-\frac{1}{2}} \cdot \left[\cos(\tan 5x) \cdot (\tan 5x)' + \frac{1}{2}x^{-\frac{1}{2}}\right] \\
> &= -\sin\left(\sqrt{\sin(\tan 5x) + \sqrt{x}}\right) \cdot \frac{1}{2}[\sin(\tan 5x) + \sqrt{x}]^{-\frac{1}{2}}\left[\cos(\tan 5x) \cdot \sec^{2}(3x) \cdot 5 + \frac{1}{2}x^{-\frac{1}{2}}\right]
> \end{aligned}
> $$
>
> **(c)**
> $$
> \begin{aligned}
> f'(t) &= 7 \cdot \left(\frac{t^{4}-1}{\cos t + \tan t}\right)^{6} \cdot \left(\frac{t^{4}-1}{\cos t + \tan t}\right)' \\
> &= 7 \cdot \left(\frac{t^{4}-1}{\cos t + \tan t}\right)^{6} \cdot \left(\frac{(4t^{3})(\cos t + \tan t) - (t^{4}-1)(-\sin t + \sec^{2} t)}{(\cos t + \tan t)^{2}}\right)
> \end{aligned}
> $$
> The grader wrote −0 beside each part and drew a ✓ across its last line.

> [!failure] Mistake: (b) the 5x inside sec² became 3x (not marked)
> In the last line of (b), $(\tan 5x)' = \sec^{2}(5x) \cdot 5$, but $\sec^{2}(3x) \cdot 5$ is written: the argument $5x$ was miscopied as $3x$. The line above still has the right $(\tan 5x)'$. The grader did not mark it, but it changes the function.

> [!solution]- Solution
> **(a)**
> $$
> y' = 5[\cos(\sin(x^{3}))]^{4} \cdot [-\sin(\sin(x^{3}))] \cdot \cos(x^{3}) \cdot 3x^{2}
> $$
>
> **(b)**
> $$
> y' = -\sin\left(\sqrt{\sin(\tan 5x) + \sqrt{x}}\right) \cdot \frac{1}{2}[\sin(\tan 5x) + \sqrt{x}]^{-\frac{1}{2}} \cdot \left[\cos(\tan 5x) \cdot \sec^{2}(5x) \cdot 5 + \frac{1}{2}x^{-\frac{1}{2}}\right]
> $$
>
> **(c)**
> $$
> f'(t) = 7\left(\frac{t^{4}-1}{\cos t + \tan t}\right)^{6} \cdot \frac{4t^{3}(\cos t + \tan t) - (t^{4}-1)(-\sin t + \sec^{2} t)}{(\cos t + \tan t)^{2}}
> $$
>
> \# Chain rule from the outside in: each layer gives one factor, the derivative of the outer function evaluated at the inside, times the derivative of the inside. In (b) the layers are $\cos$, $\sqrt{\ }$, $\sin(\tan 5x) + \sqrt{x}$, then $\tan$ and $5x$; the last factor $5$ is $(5x)'$, and the argument of $\sec^{2}$ stays $5x$. In (c) the inside is a quotient, so its derivative comes from the quotient rule.

## Q2 Higher Derivative

> [!question]
> 2. (2 points) Solve $\frac{d^{78}}{dx^{78}}\cos(3x)$.

> [!attempt] My answer: 2/2
> $$
> \begin{aligned}
> \because\ &\frac{d}{dx}\cos(3x) = -\sin(3x) \cdot 3 \\
> &\frac{d^{2}}{dx^{2}}\cos(3x) = -\cos(3x) \cdot 3^{2} \\
> &\frac{d^{3}}{dx^{3}}\cos(3x) = \sin(3x) \cdot 3^{3} \\
> &\frac{d^{4}}{dx^{4}}\cos(3x) = \cos(3x) \cdot 3^{4} \\
> &\qquad \vdots \\[4pt]
> \therefore\ &\frac{d^{4n}}{dx^{4n}}\cos(3x) = \cos(3x) \cdot 3^{4n},\quad n \in \mathbb{N} \\
> &\frac{d^{4n+2}}{dx^{4n+2}}\cos(3x) = -\cos(3x) \cdot 3^{4n+2},\quad n \in \mathbb{N} \\
> &78 = 4 \cdot 19 + 2 \\
> &\text{Hence } \frac{d^{78}}{dx^{78}}\cos(3x) = -\cos(3x) \cdot 3^{78}
> \end{aligned}
> $$
> The lines from $\therefore$ on are written in a column on the right. The grader wrote −0 in the left margin and drew a ✓ under the last line.

> [!solution]- Solution
> $$
> \begin{aligned}
> &\frac{d}{dx}\cos(3x) = -3\sin(3x), \quad \frac{d^{2}}{dx^{2}}\cos(3x) = -3^{2}\cos(3x), \\
> &\frac{d^{3}}{dx^{3}}\cos(3x) = 3^{3}\sin(3x), \quad \frac{d^{4}}{dx^{4}}\cos(3x) = 3^{4}\cos(3x) \\[4pt]
> &\implies \frac{d^{4n+2}}{dx^{4n+2}}\cos(3x) = -3^{4n+2}\cos(3x) \\
> &78 = 4 \cdot 19 + 2 \implies \frac{d^{78}}{dx^{78}}\cos(3x) = -3^{78}\cos(3x)
> \end{aligned}
> $$
>
> \# Each derivative brings one factor $3$ (chain rule, from $(3x)' = 3$) and moves $\cos \to -\sin \to -\cos \to \sin \to \cos$. The functions repeat every 4 steps, so only the remainder of $78$ divided by $4$ matters: remainder $2$ means the same function as the 2nd derivative, $-\cos(3x)$, with $3^{78}$ in front.

## Q3 Quotient Rule

> [!question]
> 3. (2 points) Suppose $f(\pi/3) = 4$ and $f'(\pi/3) = -2$, and let $h(x) = (\cos x)/f(x)$. Find $h'(\pi/3)$.

> [!attempt] My answer: 2/2
> $$
> \begin{aligned}
> h'\left(\frac{\pi}{3}\right) &= \frac{\left(\cos\left(\frac{\pi}{3}\right)\right)' f\left(\frac{\pi}{3}\right) - \cos\left(\frac{\pi}{3}\right) \cdot f'\left(\frac{\pi}{3}\right)}{\left(f\left(\frac{\pi}{3}\right)\right)^{2}} \\
> &= \frac{\left(-\sin\left(\frac{\pi}{3}\right)\right) \cdot 4 - \frac{1}{2} \cdot (-2)}{4^{2}} \\
> &= \frac{-\frac{\sqrt{3}}{2} \cdot 4 + 1}{16} \\
> &= \frac{1 - 2\sqrt{3}}{16}
> \end{aligned}
> $$
> The grader wrote −0 beside the third line and drew a ✓ at the answer.

> [!failure] Mistake: differentiating after substituting (not marked)
> $\cos\left(\frac{\pi}{3}\right) = \frac{1}{2}$ is a number, so $\left(\cos\left(\frac{\pi}{3}\right)\right)'$ read literally is $0$. What is meant is $(\cos x)' = -\sin x$ at $x = \frac{\pi}{3}$, which is what the next line uses. Write $h'(x)$ with the quotient rule first, then put $x = \frac{\pi}{3}$.

> [!solution]- Solution
> $$
> \begin{aligned}
> h'(x) &= \frac{(-\sin x) f(x) - \cos x \cdot f'(x)}{[f(x)]^{2}} \\
> h'\left(\frac{\pi}{3}\right) &= \frac{-\frac{\sqrt{3}}{2} \cdot 4 - \frac{1}{2} \cdot (-2)}{4^{2}} = \frac{-2\sqrt{3} + 1}{16} = \frac{1 - 2\sqrt{3}}{16}
> \end{aligned}
> $$
>
> \# Only the values of $f$ and $f'$ at $\frac{\pi}{3}$ are given, which is all the quotient rule needs at that point: $\sin\frac{\pi}{3} = \frac{\sqrt{3}}{2}$, $\cos\frac{\pi}{3} = \frac{1}{2}$.

## Q4 Trigonometric Limit

> [!question]
> 4. (2 points) Evaluate the limit. You **<u>can not</u>** use the L'Hospital's rule.
> $$
> \lim_{\theta \to 0} \frac{\sin(4\theta)}{7\theta - \tan\theta}
> $$

> [!attempt] My answer: 2/2
> $$
> \begin{aligned}
> \lim_{\theta \to 0} \frac{\sin(4\theta)}{7\theta - \tan\theta} &= \lim_{\theta \to 0} \frac{\frac{\sin 4\theta}{4\theta}}{\frac{7\theta}{4\theta} - \frac{1}{4\theta} \cdot \frac{\sin\theta}{\cos\theta}} \qquad (\theta \ne 0) \\
> &= \lim_{\theta \to 0} \frac{1}{\frac{7}{4} - \frac{1}{4} \cdot \frac{1}{1}} \\
> &= \lim_{\theta \to 0} \frac{1}{\frac{6}{4}} \\
> &= \frac{2}{3}
> \end{aligned}
> $$
> The grader wrote −0 beside the second line and drew a ✓ at the answer.

> [!solution]- Solution
> $$
> \begin{aligned}
> \lim_{\theta \to 0} \frac{\sin 4\theta}{7\theta - \tan\theta} &= \lim_{\theta \to 0} \frac{\frac{\sin 4\theta}{4\theta}}{\frac{7}{4} - \frac{1}{4} \cdot \frac{\sin\theta}{\theta} \cdot \frac{1}{\cos\theta}} && \text{(divide by } 4\theta,\ \theta \ne 0) \\
> &= \frac{1}{\frac{7}{4} - \frac{1}{4} \cdot 1 \cdot 1} = \frac{1}{\frac{6}{4}} = \frac{2}{3}
> \end{aligned}
> $$
>
> \# Dividing by $4\theta$ makes $\frac{\sin 4\theta}{4\theta}$ appear, and $\lim_{x \to 0} \frac{\sin x}{x} = 1$ with $x = 4\theta$ and with $x = \theta$; $\tan\theta = \frac{\sin\theta}{\cos\theta}$ and $\cos 0 = 1$ do the rest.
