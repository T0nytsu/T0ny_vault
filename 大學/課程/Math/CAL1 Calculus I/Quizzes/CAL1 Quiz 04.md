---
course: [CAL1]
semester: "115-1"
chapter: ["2.6", "2.8", "2.9", "3.7"]
tags: [calculus, quiz, derivatives]
source:
  - "CAL1 G-Quiz 4 (2026-11-09, sections 2.6, 2.8-2.9, 3.7), graded scan"
  - "[[CAL1 Quiz 04 p1.jpg]]"
created: 2026-12-01
score: "11.5/12"
up: "[[CAL1 Index]]"
format: "math-notes 2.3"
---
> [!abstract] Result: 11.5/12
> - Q1 [[Related Rates]]: 5.5/6. The answer, $-3.8$ cm/min, is right; 0.5 was taken because three lines write $\frac{d}{dt}$ without the $b$ it differentiates.
> - Q2 [[Optimization Problems|Optimization]]: 6/6. One endpoint value is written $V(h)$ instead of $V(r)$ (not marked).
> - From the homework: Q1 is [[CAL1 HW 2.8 Questions#ST 2.8.21|ST 2.8.21]] with the two given rates swapped; Q2 is [[CAL1 HW 3.7 Questions#ST 3.7.37|ST 3.7.37]].

## Q1 Related Rates

> [!question]
> 1. (6 points) The altitude of a triangle is increasing at a rate of $2\ \text{cm/min}$ while the area of the triangle is increasing at a rate of $1\ \text{cm}^{2}/\text{min}$. At what rate is the base of the triangle changing when the altitude is $10\ \text{cm}$ and the area is $100\ \text{cm}^{2}$?

> [!attempt] My answer: 5.5/6
> $$
> \begin{aligned}
> &A = b \cdot h \cdot \frac{1}{2} \\
> &\implies \frac{d}{dt}A = \frac{d}{dt}\left(\frac{1}{2}bh\right) \\
> &\implies \frac{d}{dt}A = \frac{1}{2}\left(\frac{d}{dt}b \cdot h + b \cdot \frac{d}{dt}h\right) \\
> &\implies 1 = \frac{1}{2} \cdot \left(\frac{d}{dt}\,10 + 20 \cdot 2\right) \\
> &\implies 2 = 10 \cdot \frac{d}{dt} + 40 \\
> &\implies \frac{d}{dt} = -3.8\ (\text{cm/min}) \quad \text{✗}
> \end{aligned}
> $$
> Hence the base is decreasing with the rate $3.8\ \text{cm/min}$.
>
> Beside the first lines, behind a vertical line:
> $$
> \begin{aligned}
> &100 = 10 \cdot b \cdot \frac{1}{2} \\
> &\implies b = 20
> \end{aligned}
> $$
> The grader underlined $\frac{d}{dt}b$ in the third line with a ✓. In the next three lines, where $\frac{d}{dt}$ stands without $b$, the grader wrote a red $b$ into each, circled two of them, and wrote −0.5 beside the last. A large ✓ runs across the last sentence.

> [!failure] Mistake: d/dt without the function it differentiates
> $\frac{d}{dt}$ is an operation; it needs the quantity it acts on. Written alone, as in "$1 = \frac{1}{2}\left(\frac{d}{dt}\,10 + 20 \cdot 2\right)$", it is not a number, and the line does not say which rate is unknown. Write $\frac{db}{dt}$, as in the third line, which the grader ticked. The computation itself is right.

> [!solution]- Solution
> Let $b$, $h$ (cm) be the base and the altitude and $A$ ($\text{cm}^{2}$) the area at time $t$ (min); $\frac{dh}{dt} = 2$, $\frac{dA}{dt} = 1$.
> $$
> \begin{aligned}
> &A = \frac{1}{2}bh \implies \frac{dA}{dt} = \frac{1}{2}\left(\frac{db}{dt} \cdot h + b \cdot \frac{dh}{dt}\right) \\[4pt]
> &h = 10,\ A = 100:\ 100 = \frac{1}{2} \cdot b \cdot 10 \implies b = 20 \\[4pt]
> &\implies 1 = \frac{1}{2}\left(\frac{db}{dt} \cdot 10 + 20 \cdot 2\right) \implies 2 = 10\frac{db}{dt} + 40 \implies \frac{db}{dt} = -3.8
> \end{aligned}
> $$
> Hence the base is decreasing at $3.8\ \text{cm/min}$.
>
> \# Both $b$ and $h$ change with $t$, so the product rule gives two terms. The base at that moment is not given; it comes from the area, $b = 20$, before anything is substituted. The minus sign means the base shrinks: the area grows more slowly than the altitude alone would make it grow.

## Q2 Optimization

> [!question]
> 2. (6 points) A right circular cylinder is inscribed in a sphere of radius $r$. Find the largest possible volume of such a cylinder.

> [!attempt] My answer: 6/6
> Let the radius of right circular cylinder is $p$.
> Let the half of height of right circular cylinder is $h$.
> $$
> \begin{aligned}
> &h^{2} + p^{2} = r^{2} \\
> &\implies p^{2} = r^{2} - h^{2} \\[6pt]
> &V(h) = p^{2}\pi \cdot 2h \\
> &\qquad = 2\pi h(r^{2} - h^{2}) \\
> &\qquad = 2\pi(r^{2}h - h^{3}),\quad 0 \le h \le r \\[6pt]
> &V'(h) = 2\pi(r^{2} - 3h^{2}) = 0 \\
> &\qquad \implies h = \frac{r}{\sqrt{3}} \\[6pt]
> &\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad \text{(Closed Interval Method)} \\
> &V(0) = V(h) = 0,\quad V\left(\frac{r}{\sqrt{3}}\right) = 2\pi\left(r^{2} \cdot \frac{r}{\sqrt{3}} - \frac{r^{3}}{3\sqrt{3}}\right) = \frac{4\pi}{3\sqrt{3}}r^{3} = \frac{4\sqrt{3}\pi}{9}r^{3}
> \end{aligned}
> $$
> Hence the largest volume of such a cylinder is $\frac{4\sqrt{3}\pi}{9}r^{3}$.
>
> The grader wrote −0 beside the line $= 2\pi(r^{2}h - h^{3})$ and drew a ✓ across the last line.

> [!failure] Mistake: V(h) for the endpoint V(r) (not marked)
> The [[Closed Interval Method]] compares $V$ at the critical number and at the two endpoints of $[0, r]$, so the second value is $V(r) = 2\pi(r^{3} - r^{3}) = 0$. "$V(h)$" is the function itself, not a value at an endpoint.

> [!solution]- Solution
> Let $p$ be the radius and $h$ half the height of the cylinder.
> $$
> \begin{aligned}
> &h^{2} + p^{2} = r^{2} \implies p^{2} = r^{2} - h^{2} \\[4pt]
> &V(h) = \pi p^{2} \cdot 2h = 2\pi(r^{2}h - h^{3}),\quad 0 \le h \le r \\[4pt]
> &V'(h) = 2\pi(r^{2} - 3h^{2}) = 0 \implies h = \frac{r}{\sqrt{3}} \quad (h \ge 0) \\[4pt]
> &V(0) = V(r) = 0,\quad V\left(\frac{r}{\sqrt{3}}\right) = 2\pi\left(\frac{r^{3}}{\sqrt{3}} - \frac{r^{3}}{3\sqrt{3}}\right) = 2\pi \cdot \frac{2r^{3}}{3\sqrt{3}} = \frac{4\sqrt{3}\pi}{9}r^{3}
> \end{aligned}
> $$
> Hence the largest possible volume is $\frac{4\sqrt{3}\pi}{9}r^{3}$ (Closed Interval Method).
>
> \# Cut the sphere through the axis of the cylinder: the center of the sphere, the center of the top face, and a point of the top rim form a right triangle with legs $h$ and $p$ and hypotenuse $r$, so $h^{2} + p^{2} = r^{2}$. Taking $h$ as half the height keeps fractions out. At $h = 0$ and $h = r$ the cylinder is flat or has radius $0$, so the maximum is at the critical number.
