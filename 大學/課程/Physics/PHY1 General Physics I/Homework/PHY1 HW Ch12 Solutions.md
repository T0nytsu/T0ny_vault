---
course: [PHY1]
semester: "115-1"
chapter: ["12.1", "12.2", "12.3", "12.4"]
tags: [physics, homework, solutions, equilibrium]
source:
  - "Own solutions; every number recomputed with Python, symbolic results with sympy"
  - "[[PHY1 Ch12 中文課本]]"
  - "[[PHY1 Ch12 Fig 12.4.png]]"
  - "[[PHY1 Ch12 Fig 12.8.png]]"
  - "[[PHY1 Ch12 Fig 12.11.png]]"
  - "[[PHY1 Ch12 Fig 12.13.png]]"
  - "[[PHY1 Ch12 Fig 12.15.png]]"
  - "[[PHY1 Ch12 Fig 12.17.png]]"
  - "[[PHY1 Ch12 Fig 12.19.png]]"
  - "[[PHY1 Ch12 Fig 12.21.png]]"
  - "[[PHY1 Ch12 Fig 12.22.png]]"
  - "[[PHY1 Ch12 Fig 12.25.png]]"
  - "[[PHY1 Ch12 Fig 12.27.png]]"
  - "[[PHY1 Ch12 Fig 12.28.png]]"
  - "[[PHY1 Ch12 Fig 12.29.png]]"
  - "[[PHY1 Ch12 Fig 12.34.png]]"
  - "[[PHY1 Ch12 Fig 12.35.png]]"
  - "[[PHY1 Ch12 Fig 12.36.png]]"
  - "[[PHY1 Ch12 Problem 12.67 plot.png]]"
created: 2026-12-02
questions: "[[PHY1 HW Ch12 Questions]]"
up: "[[PHY1 Index]]"
format: "physics-notes 1.1"
---
> [!note] 符號與公式
> - 式號照課本：$\sum \vec{F}_{i} = \vec{0}$ (12.1)、$\sum \vec{\tau}_{i} = \sum (\vec{r}_{i} \times \vec{F}_{i}) = \vec{0}$ (12.2)，**靜力平衡**的兩個條件；平面力系給兩個力的分量方程式和一個力矩方程式。**淨力為零時**，力矩可以對任何一點取，支點通常選在未知力的施力點。
> - 在 $x$–$y$ 平面上 $\tau_{z} = xF_{y} - yF_{x}$，逆時針（出紙面）為正；也可以用「力 × 力臂」，力臂是支點到力的作用線的垂直距離。
> - 重心：重力的總力矩等於 $M\vec{g}$ 作用在重心的力矩；**只在重力場均勻時**重心就是質心 $x_{\mathrm{cm}} = \sum m_{i}x_{i}/M = \int x\,dm/M$。
> - 平衡 $dU/dx = 0$ (12.3)；穩定 $d^{2}U/dx^{2} > 0$ (12.4)；不穩定 $d^{2}U/dx^{2} < 0$ (12.5)。重力位能 $U = mgy_{\mathrm{cm}}$。
> - 靜摩擦 $f_{\mathrm{s}} \leq \mu_{\mathrm{s}}n$ (5.2)，剛要滑時取等號；萬有引力 $F = Gm_{1}m_{2}/r^{2}$ (8.1)；翻車條件 $v^{2}/rg = t/2h$（Application，右邊是 SSF）。
> - $g = 9.8\ \mathrm{m/s^2}$。中間值多留一位有效數字。

## 答案總表

| 題目 | 答案 |
| --- | --- |
| [[PHY1 HW Ch12 Questions#EUP 12.10\|EUP 12.10]] | (a) $\sum \vec{F} = \vec{0}$；(b) $\sum \tau_{z} = (9 + 17 - 26)\ \mathrm{N \cdot m} = 0$（證明） |
| [[PHY1 HW Ch12 Questions#EUP 12.15\|EUP 12.15]] | 離綁纜繩那端 $9.0\ \mathrm{m}$（離牆那端 $14\ \mathrm{m}$） |
| [[PHY1 HW Ch12 Questions#EUP 12.19\|EUP 12.19]] | $4.8 \times 10^{2}\ \mathrm{N}$ |
| [[PHY1 HW Ch12 Questions#EUP 12.58\|EUP 12.58]] | $L/6$ |
| [[PHY1 HW Ch12 Questions#EUP 12.32\|EUP 12.32]] | $\mu_{\min} = \sqrt{3}/2 = 0.87$ |
| [[PHY1 HW Ch12 Questions#EUP 12.35\|EUP 12.35]] | 能爬到頂端；比 $79\ \mathrm{kg}$ 重的人會讓梯子滑 |
| [[PHY1 HW Ch12 Questions#EUP 12.64\|EUP 12.64]] | $m(1 - \sin\theta) > M\sin\theta$（證明） |
| [[PHY1 HW Ch12 Questions#EUP 12.20\|EUP 12.20]] | (a) $x = 25\ \mathrm{m}$（$h = 8.1\ \mathrm{m}$）；(b) 不穩定 |
| [[PHY1 HW Ch12 Questions#EUP 12.21\|EUP 12.21]] | $x = 1.46\ \mathrm{m}$ 穩定；$x = -0.797\ \mathrm{m}$ 不穩定 |
| [[PHY1 HW Ch12 Questions#EUP 12.44\|EUP 12.44]] | $\lvert a \rvert > 2\sqrt{3}$；$x = \tfrac{1}{3}x_{0}(-a + \sqrt{a^{2} - 12})$ 穩定，$x = \tfrac{1}{3}x_{0}(-a - \sqrt{a^{2} - 12})$ 不穩定（$U_{0} > 0$） |
| [[PHY1 HW Ch12 Questions#EUP 12.49\|EUP 12.49]] | $\tfrac{1}{2}(\sqrt{3} - 1)mgs = 0.366mgs$ |
| [[PHY1 HW Ch12 Questions#EUP 12.12\|EUP 12.12]] | (a) 能：$-F(\hat{\imath} + \hat{\jmath})$ 施在 $(0, 1\ \mathrm{m})$（或直線 $y = x + 1\ \mathrm{m}$ 上任一點）；(b) 不能（力偶） |
| [[PHY1 HW Ch12 Questions#EUP 12.57\|EUP 12.57]] | $\vec{\tau}_{P} = \vec{\tau}_{O} + \vec{R} \times \vec{F}_{\mathrm{net}} = \vec{0}$（證明） |
| [[PHY1 HW Ch12 Questions#EUP 12.30\|EUP 12.30]] | $1.22 \times 10^{4}\ \mathrm{N}$ |
| [[PHY1 HW Ch12 Questions#EUP 12.36\|EUP 12.36]] | $5.1 \times 10^{4}\ \mathrm{N}$ |
| [[PHY1 HW Ch12 Questions#EUP 12.40\|EUP 12.40]] | $0.95\ \mathrm{m}$ |
| [[PHY1 HW Ch12 Questions#EUP 12.34\|EUP 12.34]] | (a) $1.93\ \mathrm{kN}$；(b) $2.62\ \mathrm{kN}$ |
| [[PHY1 HW Ch12 Questions#EUP 12.39\|EUP 12.39]] | $\tan\varphi = (1 - \mu_{1}\mu_{2})/2\mu_{1}$（證明） |
| [[PHY1 HW Ch12 Questions#EUP 12.51\|EUP 12.51]] | $M_{\max} = \dfrac{m(\mu - \tfrac{1}{2}\tan\theta)}{\tan\theta - \mu}$ |
| [[PHY1 HW Ch12 Questions#EUP 12.52\|EUP 12.52]] | 左端 $23\ \mathrm{N}$，右端 $36\ \mathrm{N}$ |
| [[PHY1 HW Ch12 Questions#EUP 12.65\|EUP 12.65]] | (a) $0.438GM_{\mathrm{E}}m/R_{\mathrm{E}}^{2}$，偏離鉛直 $11.8^{\circ}$；(b) $0.0356GM_{\mathrm{E}}m/R_{\mathrm{E}}$；(c) $0.083R_{\mathrm{E}}$（證明） |
| [[PHY1 HW Ch12 Questions#EUP 12.53\|EUP 12.53]] | $\dfrac{Mg\sin\theta}{1 + \cos\theta} = Mg\tan\dfrac{\theta}{2}$ |
| [[PHY1 HW Ch12 Questions#EUP 12.54 and 12.55\|EUP 12.54 and 12.55]] | 54：先滑動（$24.7^{\circ} < 26.6^{\circ}$）；55：$\mu > 0.5$ |
| [[PHY1 HW Ch12 Questions#EUP 12.66\|EUP 12.66]] | (a) 能（$0.91 < 1.06$）；(b) $24\ \mathrm{m/s}$（$88\ \mathrm{km/h}$） |
| [[PHY1 HW Ch12 Questions#EUP 12.29\|EUP 12.29]] | (a) 證明；(b) $x$ 方向穩定，$y$ 方向不穩定 |
| [[PHY1 HW Ch12 Questions#EUP 12.43 and 12.45\|EUP 12.43 and 12.45]] | $\theta = \tan^{-1}(L/w)$；$U = \tfrac{1}{2}mg(L\sin\theta + w\cos\theta - w)$ |
| [[PHY1 HW Ch12 Questions#EUP 12.68 to 12.71\|EUP 12.68 to 12.71]] | c, a, c, b |
| [[PHY1 HW Ch12 Questions#EUP 12.67\|EUP 12.67]] | $x \approx 6\ \mathrm{nm}$ 穩定、$10.5\ \mathrm{nm}$ 不穩定、$14.5\ \mathrm{nm}$ 穩定 |

## 老師勾選：平衡的條件

### EUP 12.10
題目：[[PHY1 HW Ch12 Questions#EUP 12.10|EUP 12.10]]

> [!solution] 答案
> **(a)** $\sum F_{x} = (2 - 5 + 3)\ \mathrm{N} = 0$，$\sum F_{y} = (3 - 7 + 4)\ \mathrm{N} = 0$，所以 $\sum \vec{F} = \vec{0}$。
>
> **(b)** 力都在 $x$–$y$ 平面上，由 (12.2) 只有 $z$ 分量 $\tau_{z} = xF_{y} - yF_{x}$：
> $$
> \begin{aligned}
> \tau_{1} &= (3\ \mathrm{m})(3\ \mathrm{N}) - (0\ \mathrm{m})(2\ \mathrm{N}) = 9\ \mathrm{N \cdot m}, \\
> \tau_{2} &= (-1\ \mathrm{m})(-7\ \mathrm{N}) - (2\ \mathrm{m})(-5\ \mathrm{N}) = 17\ \mathrm{N \cdot m}, \\
> \tau_{3} &= (-2\ \mathrm{m})(4\ \mathrm{N}) - (6\ \mathrm{m})(3\ \mathrm{N}) = -26\ \mathrm{N \cdot m},
> \end{aligned}
> $$
> $\sum \tau_{z} = (9 + 17 - 26)\ \mathrm{N \cdot m} = 0$。$\blacksquare$

## 老師勾選：重心

### EUP 12.15
題目：[[PHY1 HW Ch12 Questions#EUP 12.15|EUP 12.15]]

![EUP Figure 12.13|420](../Attachments/PHY1%20Ch12%20Fig%2012.13.png)

> [!solution] 答案
> 取綁纜繩那端（圖 12.13 左端）為 $x = 0$，重心在 $x$。原木受纜繩張力 $T = 6.1\ \mathrm{kN}$（$x = 4.0\ \mathrm{m}$）、重量 $W = 8.3\ \mathrm{kN}$（重心）和牆的支撐力（$x = 23\ \mathrm{m}$）。對牆的支撐點由 (12.2)：
> $$
> T(19\ \mathrm{m}) = W(23\ \mathrm{m} - x) \implies x = 23\ \mathrm{m} - \frac{(6.1\ \mathrm{kN})(19\ \mathrm{m})}{8.3\ \mathrm{kN}} = 9.0\ \mathrm{m}.
> $$
> 重心離綁纜繩那端 $9.0\ \mathrm{m}$，離牆那端 $14\ \mathrm{m}$。

> [!warning] 支點選在牆
> 牆的支撐力不知道，選它的施力點當支點就不必求它。

## 老師勾選：力矩平衡

### EUP 12.19
題目：[[PHY1 HW Ch12 Questions#EUP 12.19|EUP 12.19]]

![EUP Figure 12.15|420](../Attachments/PHY1%20Ch12%20Fig%2012.15.png)

> [!solution] 答案
> 支點在木板左端；秤的力 $F = 210\ \mathrm{N}$ 在 $3.0\ \mathrm{m}$ 處，人的重量 $W$ 在 $1.2\ \mathrm{m}$ 處，木板的重量 $mg$ 在中點 $1.5\ \mathrm{m}$ 處。對支點由 (12.2)：
> $$
> F(3.0\ \mathrm{m}) = W(1.2\ \mathrm{m}) + mg(1.5\ \mathrm{m}),
> $$
> $$
> W = \frac{(210\ \mathrm{N})(3.0\ \mathrm{m}) - (33.3\ \mathrm{N})(1.5\ \mathrm{m})}{1.2\ \mathrm{m}} = 4.8 \times 10^{2}\ \mathrm{N}.
> $$

> [!warning] 木板的重量
> 秤也撐著一部分木板，木板的重量 $(3.4\ \mathrm{kg})(9.8\ \mathrm{m/s^2}) = 33.3\ \mathrm{N}$ 不能漏。

### EUP 12.58
題目：[[PHY1 HW Ch12 Questions#EUP 12.58|EUP 12.58]]

![EUP Figure 12.29|320](../Attachments/PHY1%20Ch12%20Fig%2012.29.png)

> [!solution] 答案
> 以最下面那本的右緣為 $x = 0$，向右為正。三本書的中心：最下面 $-\tfrac{1}{2}L$，中間 $\tfrac{1}{4}L - \tfrac{1}{2}L = -\tfrac{1}{4}L$，最上面 $\tfrac{3}{4}L - \tfrac{1}{2}L = \tfrac{1}{4}L$。整疊剛好不掉時，桌面的力集中在桌緣，重心要在桌緣正上方：
> $$
> x_{\mathrm{cm}} = \frac{-\tfrac{1}{2}L - \tfrac{1}{4}L + \tfrac{1}{4}L}{3} = -\frac{L}{6}.
> $$
> 桌緣在最下面那本右緣左邊 $L/6$，所以最下面那本最多突出 $L/6$。

> [!warning] 看整疊的重心
> 每一層都要檢查它上面所有書的重心：上兩本的重心在 $x = 0$（最下面那本的右緣），這就是中間那本突出 $L/4$ 的原因。

## 老師勾選：靠牆與斜面上的平衡

### EUP 12.32
題目：[[PHY1 HW Ch12 Questions#EUP 12.32|EUP 12.32]]

![EUP Figure 12.19|140](../Attachments/PHY1%20Ch12%20Fig%2012.19.png)

> [!solution] 答案
> 球受重力 $mg$（球心）、張力 $T$（沿繩，與鉛直夾 $30^{\circ}$）、牆的正向力 $n$（水平）和靜摩擦力 $f$（鉛直）；$n$、$f$ 作用在接觸點 $P$，和球心同高。張力可以沿作用線移到延長線與水平線的交點 $Q$，$Q$ 在 $P$ 的水平距離 $\tfrac{3}{2}R$ 處。對 $P$ 由 (12.2)（$T$ 的水平分量通過 $P$，沒有力矩）：
> $$
> (T\cos 30^{\circ})\left(\tfrac{3}{2}R\right) = mgR \implies T\cos 30^{\circ} = \tfrac{2}{3}mg.
> $$
> 由 (12.1)：水平 $n = T\sin 30^{\circ} = \tfrac{2}{3}mg\tan 30^{\circ}$；鉛直 $f = mg - T\cos 30^{\circ} = \tfrac{1}{3}mg$（向上）。由 (5.2)，$f \leq \mu n$：
> $$
> \mu \geq \frac{f}{n} = \frac{\tfrac{1}{3}mg}{\tfrac{2}{3}mg\tan 30^{\circ}} = \frac{1}{2\tan 30^{\circ}} = \frac{\sqrt{3}}{2} = 0.87.
> $$

> [!warning] 繩子不通過球心
> 如果繩子的延長線通過球心，摩擦力為零；這題偏了 $\tfrac{1}{2}R$，才需要摩擦力。

### EUP 12.35
題目：[[PHY1 HW Ch12 Questions#EUP 12.35|EUP 12.35]]

> [!solution] 答案
> 梯長 $L$，與牆夾 $\theta = 15^{\circ}$，梯子 $m = 5.0\ \mathrm{kg}$，人 $M = 65\ \mathrm{kg}$ 在頂端。地面給 $n_{1}$ 和摩擦力 $f$，牆只給 $n_{2}$。由 (12.1)：$n_{1} = (m + M)g$，$f = n_{2}$。對梯子底端由 (12.2)：
> $$
> n_{2}L\cos\theta = mg\frac{L}{2}\sin\theta + MgL\sin\theta \implies f = \left(\tfrac{1}{2}m + M\right)g\tan\theta.
> $$
> 人在頂端時，和 (5.2) 的最大值比較：
> $$
> \begin{aligned}
> f &= (67.5\ \mathrm{kg})(9.8\ \mathrm{m/s^2})\tan 15^{\circ} = 177.2\ \mathrm{N}, \\
> \mu n_{1} &= (0.26)(70\ \mathrm{kg})(9.8\ \mathrm{m/s^2}) = 178.4\ \mathrm{N}.
> \end{aligned}
> $$
> $f < \mu n_{1}$，**能爬到頂端**。梯子剛要滑時 $\left(\tfrac{1}{2}m + M\right)\tan\theta = \mu(m + M)$：
> $$
> M = \frac{m\left(\mu - \tfrac{1}{2}\tan\theta\right)}{\tan\theta - \mu} = \frac{(5.0\ \mathrm{kg})(0.26 - 0.13397)}{0.26795 - 0.26} = 79\ \mathrm{kg},
> $$
> 比 $79\ \mathrm{kg}$ 重的人爬到頂端時梯子會滑。

> [!warning] 差一點點
> $\tan 15^{\circ} = 0.268$ 只比 $\mu = 0.26$ 大一點，所以越重的人越容易滑，答案對數據也很敏感（一般條件見 [[#EUP 12.51|EUP 12.51]]）。

### EUP 12.64
題目：[[PHY1 HW Ch12 Questions#EUP 12.64|EUP 12.64]]

![EUP Figure 12.34|300](../Attachments/PHY1%20Ch12%20Fig%2012.34.png)

> [!solution] 答案
> 斜面向右下降。對輪子與斜面的接觸點 $P$ 取力矩，摩擦力和正向力都作用在 $P$，沒有力矩。輪心在 $P$ 的垂直於斜面方向上 $R$ 處，水平方向在 $P$ 下坡側 $R\sin\theta$。$m$ 和輪心同高、在上坡側 $R$ 處，這是它對 $P$ 力臂最大的位置，在 $P$ 上坡側 $R - R\sin\theta$。輪子要能不滾，$m$ 的最大力矩要大於 $M$ 的力矩：
> $$
> mgR(1 - \sin\theta) > MgR\sin\theta \implies m > \frac{M\sin\theta}{1 - \sin\theta}. \qquad \blacksquare
> $$

> [!warning] 對接觸點取力矩
> 摩擦力的大小不知道，選 $P$ 當支點就不必求它。

## 老師勾選：位能與穩定性

### EUP 12.20
題目：[[PHY1 HW Ch12 Questions#EUP 12.20|EUP 12.20]]

> [!solution] 答案
> 車的位能 $U = mgh(x)$，$h = 0.65x - (1.3 \times 10^{-2}\ \mathrm{m^{-1}})x^{2}$。
>
> **(a)** 由 (12.3)：
> $$
> \begin{aligned}
> \frac{dU}{dx} &= mg\left[0.65 - (2.6 \times 10^{-2}\ \mathrm{m^{-1}})x\right] = 0 \\
> \implies x &= \frac{0.65}{2.6 \times 10^{-2}\ \mathrm{m^{-1}}} = 25\ \mathrm{m},
> \end{aligned}
> $$
> 高度 $h = 0.65(25\ \mathrm{m}) - (1.3 \times 10^{-2}\ \mathrm{m^{-1}})(25\ \mathrm{m})^{2} = 8.1\ \mathrm{m}$。
>
> **(b)** $\dfrac{d^{2}U}{dx^{2}} = -(2.6 \times 10^{-2}\ \mathrm{m^{-1}})mg < 0$，由 (12.5) 是**不穩定**平衡（軌道的最高點）。

### EUP 12.21
題目：[[PHY1 HW Ch12 Questions#EUP 12.21|EUP 12.21]]

> [!solution] 答案
> $x$ 以 $\mathrm{m}$、$U$ 以 $\mathrm{J}$ 計。由 (12.3)：
> $$
> \frac{dU}{dx} = 6x^{2} - 4x - 7 = 0 \implies x = \frac{4 \pm \sqrt{16 + 168}}{12} = \frac{2 \pm \sqrt{46}}{6},
> $$
> 即 $x = 1.46\ \mathrm{m}$ 或 $x = -0.797\ \mathrm{m}$。$\dfrac{d^{2}U}{dx^{2}} = 12x - 4$：
> - $x = 1.46\ \mathrm{m}$：$12(1.46) - 4 = 13.6 > 0$，由 (12.4) **穩定**。
> - $x = -0.797\ \mathrm{m}$：$12(-0.797) - 4 = -13.6 < 0$，由 (12.5) **不穩定**。

### EUP 12.44
題目：[[PHY1 HW Ch12 Questions#EUP 12.44|EUP 12.44]]

> [!solution] 答案
> 令 $u = x/x_{0}$，設 $U_{0} > 0$、$x_{0} > 0$。由 (12.3)：
> $$
> \frac{dU}{dx} = \frac{U_{0}}{x_{0}}\left(3u^{2} + 2au + 4\right) = 0 \implies u = \frac{-a \pm \sqrt{a^{2} - 12}}{3}.
> $$
> 兩個相異實根要 $a^{2} > 12$，即 $\lvert a \rvert > 2\sqrt{3} = 3.46$。（$\lvert a \rvert = 2\sqrt{3}$ 時只有一個平衡點，是反曲點。）
>
> 穩定性：$\dfrac{d^{2}U}{dx^{2}} = \dfrac{U_{0}}{x_{0}^{2}}(6u + 2a)$，代入兩根得 $6u + 2a = \pm 2\sqrt{a^{2} - 12}$：
> - $x = \tfrac{1}{3}x_{0}\left(-a + \sqrt{a^{2} - 12}\right)$：$d^{2}U/dx^{2} > 0$，局部極小，**穩定**（$x \to -\infty$ 時 $U \to -\infty$，嚴格說是亞穩定）。
> - $x = \tfrac{1}{3}x_{0}\left(-a - \sqrt{a^{2} - 12}\right)$：$d^{2}U/dx^{2} < 0$，局部極大，**不穩定**。

> [!warning] 題目沒給 $U_{0}$ 的正負
> $U_{0} < 0$ 時兩個平衡的穩定性對調。

## 老師勾選：翻到不穩定平衡的能量

### EUP 12.49
題目：[[PHY1 HW Ch12 Questions#EUP 12.49|EUP 12.49]]

> [!solution] 答案
> 一面著地時重心高 $\tfrac{1}{2}s$。以一個頂點著地的不穩定平衡，重心在那個頂點正上方，高度是體對角線的一半 $\tfrac{\sqrt{3}}{2}s$。所需的能量是重力位能的增加：
> $$
> \Delta U = mg\left(\frac{\sqrt{3}}{2}s - \frac{1}{2}s\right) = \frac{\sqrt{3} - 1}{2}mgs = 0.366mgs.
> $$

> [!warning] 頂點不是邊
> 以一條邊著地時重心只高 $\tfrac{\sqrt{2}}{2}s$（面對角線的一半）。

## 加選：平衡的條件

### EUP 12.12
題目：[[PHY1 HW Ch12 Questions#EUP 12.12|EUP 12.12]]

![EUP Figure 12.11|420](../Attachments/PHY1%20Ch12%20Fig%2012.11.png)

> [!solution] 答案
> 由 (12.1)，第三個力只能是 $\vec{F}_{3} = -(\vec{F}_{1} + \vec{F}_{2})$；再用 (12.2) 決定施力點 $(x, y)$。
>
> **(a)** $\vec{F}_{1} = F\hat{\jmath}$ 在 $(0, 2\ \mathrm{m})$，$\vec{F}_{2} = F\hat{\imath}$ 在 $(0, 1\ \mathrm{m})$，所以 $\vec{F}_{3} = -F(\hat{\imath} + \hat{\jmath})$，大小 $\sqrt{2}F$，指向左下 $45^{\circ}$。對原點 $\tau_{1} = 0$、$\tau_{2} = -(1\ \mathrm{m})F$，所以
> $$
> \tau_{3} = xF_{3y} - yF_{3x} = F(y - x) = (1\ \mathrm{m})F \implies y = x + 1\ \mathrm{m}.
> $$
> 能：施力點在直線 $y = x + 1\ \mathrm{m}$ 上，例如 $(0, 1\ \mathrm{m})$，也就是 $\vec{F}_{1}$、$\vec{F}_{2}$ 作用線的交點。
>
> **(b)** $\vec{F}_{1} = -F\hat{\imath}$、$\vec{F}_{2} = F\hat{\imath}$ 的和已經是零，所以 $\vec{F}_{3} = \vec{0}$；但兩力對原點的淨力矩是 $(2\ \mathrm{m})F - (1\ \mathrm{m})F = (1\ \mathrm{m})F \neq 0$（力偶），零向量的力抵銷不了。不能。

> [!warning] 三力共點
> 不平行的三個力要平衡，三條作用線必須交於一點。

### EUP 12.57
題目：[[PHY1 HW Ch12 Questions#EUP 12.57|EUP 12.57]]

![EUP Figure 12.28|280](../Attachments/PHY1%20Ch12%20Fig%2012.28.png)

> [!solution] 答案
> 代入 $\vec{r}_{Pi} = \vec{r}_{Oi} + \vec{R}$，用外積對加法的分配律；$\vec{R}$ 對每個 $i$ 都一樣，可以提到和號外：
> $$
> \vec{\tau}_{P} = \sum (\vec{r}_{Oi} + \vec{R}) \times \vec{F}_{i} = \sum \vec{r}_{Oi} \times \vec{F}_{i} + \vec{R} \times \sum \vec{F}_{i} = \vec{\tau}_{O} + \vec{R} \times \vec{F}_{\mathrm{net}}.
> $$
> $\vec{\tau}_{O} = \vec{0}$、$\vec{F}_{\mathrm{net}} = \vec{0}$，所以 $\vec{\tau}_{P} = \vec{0}$。$\blacksquare$

> [!warning] 淨力不為零時不成立
> 這時 $\vec{\tau}_{P} = \vec{\tau}_{O} + \vec{R} \times \vec{F}_{\mathrm{net}}$ 取決於點，所以 Application 的翻車分析要對重心取力矩。

## 加選：結構的力矩平衡

### EUP 12.30
題目：[[PHY1 HW Ch12 Questions#EUP 12.30|EUP 12.30]]

![EUP Figure 12.17|280](../Attachments/PHY1%20Ch12%20Fig%2012.17.png)

> [!solution] 答案
> 號誌燈和橫臂使結構想繞右邊螺栓往右翻，左邊螺栓向下拉住底座（張力 $T$），地面的力集中在右邊螺栓處。以右邊螺栓為支點（在中線右邊 $0.380\ \mathrm{m}$）；豎桿 $m_{\mathrm{p}} = 321\ \mathrm{kg}$ 在支點左邊 $0.380\ \mathrm{m}$，橫臂 $m_{\mathrm{a}} = 175\ \mathrm{kg}$ 在右邊 $3.22\ \mathrm{m}$，號誌燈 $m_{\mathrm{s}} = 64.7\ \mathrm{kg}$ 在右邊 $7.84\ \mathrm{m}$。由 (12.2)：
> $$
> \begin{aligned}
> T &= \frac{m_{\mathrm{a}}g(3.22\ \mathrm{m}) + m_{\mathrm{s}}g(7.84\ \mathrm{m}) - m_{\mathrm{p}}g(0.380\ \mathrm{m})}{0.760\ \mathrm{m}} \\
> &= \frac{5522\ \mathrm{N \cdot m} + 4971\ \mathrm{N \cdot m} - 1195\ \mathrm{N \cdot m}}{0.760\ \mathrm{m}} = 1.22 \times 10^{4}\ \mathrm{N}.
> \end{aligned}
> $$

> [!warning] 力臂從支點量
> 圖上的 $3.60\ \mathrm{m}$、$8.22\ \mathrm{m}$ 是從豎桿中線量的，對右邊螺栓要各減 $0.380\ \mathrm{m}$。

### EUP 12.36
題目：[[PHY1 HW Ch12 Questions#EUP 12.36|EUP 12.36]]

![EUP Figure 12.22|340](../Attachments/PHY1%20Ch12%20Fig%2012.22.png)

> [!solution] 答案
> 對 $P$ 取力矩，$P$ 的力不出現。吊臂長 $L$、與水平夾 $50^{\circ}$：水平纜繩接在中點，力臂是中點的高度 $\tfrac{1}{2}L\sin 50^{\circ}$；吊臂重量在中點，力臂 $\tfrac{1}{2}L\cos 50^{\circ}$；吊掛的質量在末端，力臂 $L\cos 50^{\circ}$。由 (12.2)：
> $$
> T\frac{L}{2}\sin 50^{\circ} = m_{\mathrm{b}}g\frac{L}{2}\cos 50^{\circ} + mgL\cos 50^{\circ} \implies T = \frac{(m_{\mathrm{b}} + 2m)g}{\tan 50^{\circ}},
> $$
> $$
> T = \frac{[1750\ \mathrm{kg} + 2(2200\ \mathrm{kg})](9.8\ \mathrm{m/s^2})}{\tan 50^{\circ}} = 5.1 \times 10^{4}\ \mathrm{N}.
> $$

> [!warning] 多餘的數據
> 每個力臂都和 $L$ 成正比，$18\ \mathrm{m}$ 消掉了，用不到。

### EUP 12.40
題目：[[PHY1 HW Ch12 Questions#EUP 12.40|EUP 12.40]]

![EUP Figure 12.25|240](../Attachments/PHY1%20Ch12%20Fig%2012.25.png)

> [!solution] 答案
> 桿長 $L = 2.3\ \mathrm{m}$，纜繩與桿夾 $\alpha$，$\tan\alpha = h/L$。招牌的重量當作作用在桿的中點。對樞軸由 (12.2)：
> $$
> TL\sin\alpha = (m_{\mathrm{b}} + m_{\mathrm{s}})g\frac{L}{2} \implies \sin\alpha = \frac{(m_{\mathrm{b}} + m_{\mathrm{s}})g}{2T}.
> $$
> $h$ 越小，$\alpha$ 越小、$T$ 越大；$h$ 最小時 $T = 755\ \mathrm{N}$：
> $$
> \sin\alpha = \frac{(8.0\ \mathrm{kg} + 51\ \mathrm{kg})(9.8\ \mathrm{m/s^2})}{2(755\ \mathrm{N})} = 0.383, \qquad \alpha = 22.5^{\circ},
> $$
> $h = L\tan\alpha = (2.3\ \mathrm{m})\tan 22.5^{\circ} = 0.95\ \mathrm{m}$。

> [!warning] 招牌的重心
> 題目沒說招牌掛在哪裡；圖中兩條鏈子對稱掛在桿的中段，所以當作作用在桿的中點。

## 加選：人體

### EUP 12.34
題目：[[PHY1 HW Ch12 Questions#EUP 12.34|EUP 12.34]]

![EUP Figure 12.21|360](../Attachments/PHY1%20Ch12%20Fig%2012.21.png)

> [!solution] 答案
> 取踝關節（$\vec{F}_{\mathrm{c}}$ 的施力點）為支點。圖只給水平距離，把 $\vec{T}$ 和 $\vec{F}_{\mathrm{c}}$ 的施力點當作同高，$\vec{T}$ 的水平分量就沒有力矩。
>
> **(a)** 由 (12.2)：
> $$
> \begin{aligned}
> (T\cos 25^{\circ})(5.25\ \mathrm{cm}) &= n(12.5\ \mathrm{cm}) \\
> \implies T &= \frac{(735\ \mathrm{N})(12.5\ \mathrm{cm})}{(5.25\ \mathrm{cm})\cos 25^{\circ}} = 1.93 \times 10^{3}\ \mathrm{N}.
> \end{aligned}
> $$
>
> **(b)** 由 (12.1)，$\vec{F}_{\mathrm{c}} = -(\vec{T} + \vec{n})$：水平分量 $T\sin 25^{\circ} = 816\ \mathrm{N}$（向左），鉛直分量 $T\cos 25^{\circ} + n = 2485\ \mathrm{N}$（向下），
> $$
> F_{\mathrm{c}} = \sqrt{(816\ \mathrm{N})^{2} + (2485\ \mathrm{N})^{2}} = 2.62 \times 10^{3}\ \mathrm{N}.
> $$

## 加選：梯子

### EUP 12.39
題目：[[PHY1 HW Ch12 Questions#EUP 12.39|EUP 12.39]]

![EUP Figure 12.4|400](../Attachments/PHY1%20Ch12%20Fig%2012.4.png)

> [!solution] 答案
> 如 Example 12.2，$\varphi$ 是梯子與地面的夾角。地面給 $n_{1}$ 和摩擦力 $\mu_{1}n_{1}$（指向牆），牆給 $n_{2}$ 和摩擦力 $\mu_{2}n_{2}$（向上）。由 (12.1)：
> $$
> \mu_{1}n_{1} = n_{2}, \qquad n_{1} + \mu_{2}n_{2} = mg \implies n_{2} = \frac{\mu_{1}mg}{1 + \mu_{1}\mu_{2}}.
> $$
> 對梯子底端由 (12.2)；牆的兩個力作用在頂端，頂端高 $L\sin\varphi$、水平距離 $L\cos\varphi$：
> $$
> n_{2}L\sin\varphi + \mu_{2}n_{2}L\cos\varphi = mg\frac{L}{2}\cos\varphi \implies n_{2}(\tan\varphi + \mu_{2}) = \tfrac{1}{2}mg.
> $$
> 代入 $n_{2}$：
> $$
> \tan\varphi + \mu_{2} = \frac{1 + \mu_{1}\mu_{2}}{2\mu_{1}} \implies \tan\varphi = \frac{1 - \mu_{1}\mu_{2}}{2\mu_{1}}. \qquad \blacksquare
> $$
> $\mu_{2} = 0$ 時回到 Example 12.2 的 $\tan\varphi = 1/2\mu$。

### EUP 12.51
題目：[[PHY1 HW Ch12 Questions#EUP 12.51|EUP 12.51]]

> [!solution] 答案
> 梯長 $L$，人 $M$ 在頂端。同 [[#EUP 12.35|EUP 12.35]]，由 (12.1) 與對底端的 (12.2)：
> $$
> n_{1} = (m + M)g, \qquad f = n_{2} = \left(\tfrac{1}{2}m + M\right)g\tan\theta.
> $$
> 不滑要 $f \leq \mu n_{1}$，整理成
> $$
> M(\tan\theta - \mu) \leq m\left(\mu - \tfrac{1}{2}\tan\theta\right).
> $$
> $\tfrac{1}{2}\tan\theta \leq \mu < \tan\theta$ 時
> $$
> M_{\max} = \frac{m\left(\mu - \tfrac{1}{2}\tan\theta\right)}{\tan\theta - \mu}.
> $$
> - $\mu \geq \tan\theta$：左邊 $\leq 0$，右邊 $> 0$，對任何 $M$ 都成立，**任何人**都能爬到頂端。
> - $\mu < \tfrac{1}{2}\tan\theta$：右邊 $< 0$，左邊 $> 0$，沒有 $M$ 成立，**沒有人**能（連空梯子都會滑）。$\blacksquare$

## 加選：重心

### EUP 12.52
題目：[[PHY1 HW Ch12 Questions#EUP 12.52|EUP 12.52]]

> [!solution] 答案
> 桿長 $L = 2.0\ \mathrm{m}$，$dm = \lambda\,dx$。質量與質心：
> $$
> \begin{aligned}
> M &= \int_{0}^{L}(a + bx)\,dx = aL + \tfrac{1}{2}bL^{2} = 2.0\ \mathrm{kg} + 4.0\ \mathrm{kg} = 6.0\ \mathrm{kg}, \\
> x_{\mathrm{cm}} &= \frac{1}{M}\int_{0}^{L}x(a + bx)\,dx = \frac{\tfrac{1}{2}aL^{2} + \tfrac{1}{3}bL^{3}}{M} \\
> &= \frac{2.0\ \mathrm{kg \cdot m} + 5.33\ \mathrm{kg \cdot m}}{6.0\ \mathrm{kg}} = 1.22\ \mathrm{m}.
> \end{aligned}
> $$
> 對左端由 (12.2)，$F_{\mathrm{R}}L = Mgx_{\mathrm{cm}}$；由 (12.1)，$F_{\mathrm{L}} = Mg - F_{\mathrm{R}}$：
> $$
> F_{\mathrm{R}} = \frac{(58.8\ \mathrm{N})(1.222\ \mathrm{m})}{2.0\ \mathrm{m}} = 36\ \mathrm{N}, \qquad F_{\mathrm{L}} = 58.8\ \mathrm{N} - 35.9\ \mathrm{N} = 23\ \mathrm{N}.
> $$

### EUP 12.65
題目：[[PHY1 HW Ch12 Questions#EUP 12.65|EUP 12.65]]

![EUP Figure 12.35|200](../Attachments/PHY1%20Ch12%20Fig%2012.35.png)

> [!solution] 答案
> 地心為原點、$y$ 向上；艙 1 在 $(0, 2R_{\mathrm{E}})$，艙 2 在 $(R_{\mathrm{E}}, 2R_{\mathrm{E}})$，離地心 $\sqrt{5}R_{\mathrm{E}}$。令 $F_{0} = GM_{\mathrm{E}}m/R_{\mathrm{E}}^{2}$。由 (8.1)，兩力都指向地心：
> $$
> \vec{F}_{1} = -\frac{F_{0}}{4}\hat{\jmath}, \qquad \vec{F}_{2} = \frac{F_{0}}{5}\cdot\frac{-\hat{\imath} - 2\hat{\jmath}}{\sqrt{5}} = F_{0}(-0.0894\hat{\imath} - 0.1789\hat{\jmath}).
> $$
> **(a)** $\vec{F}_{\mathrm{net}} = F_{0}(-0.0894\hat{\imath} - 0.4289\hat{\jmath})$，大小 $0.438F_{0} = 0.438GM_{\mathrm{E}}m/R_{\mathrm{E}}^{2}$，指向下方、往艙 1 那側偏離鉛直 $\tan^{-1}(0.0894/0.4289) = 11.8^{\circ}$。
>
> **(b)** 質心在兩艙中點，艙 1 在左邊 $\tfrac{1}{2}R_{\mathrm{E}}$、艙 2 在右邊 $\tfrac{1}{2}R_{\mathrm{E}}$（和質心同高）。由 $\tau_{z} = xF_{y} - yF_{x}$：
> $$
> \begin{aligned}
> \tau &= \left(-\tfrac{1}{2}R_{\mathrm{E}}\right)\left(-0.25F_{0}\right) + \left(\tfrac{1}{2}R_{\mathrm{E}}\right)\left(-0.1789F_{0}\right) \\
> &= 0.0356F_{0}R_{\mathrm{E}} = 0.0356\frac{GM_{\mathrm{E}}m}{R_{\mathrm{E}}},
> \end{aligned}
> $$
> 出紙面（圖中逆時針：艙 1 往下、艙 2 往上轉）。
>
> **(c)** 重心是 $\vec{F}_{\mathrm{net}}$ 看起來作用的點。設它在軸上、質心右方 $d$ 處，它對質心的力矩 $dF_{\mathrm{net},y}$ 要等於 (b)：
> $$
> d = \frac{0.0356F_{0}R_{\mathrm{E}}}{-0.4289F_{0}} = -0.083R_{\mathrm{E}},
> $$
> 重心在質心往艙 1 那側 $0.083R_{\mathrm{E}}$ 處。$\blacksquare$

> [!warning] 重心不是質心
> 重力場不均勻（離地越近越強），重心偏向受力較大的艙 1。

## 加選：斜面上的輪子與木塊

### EUP 12.53
題目：[[PHY1 HW Ch12 Questions#EUP 12.53|EUP 12.53]]

> [!solution] 答案
> 斜面向右下降，輪子半徑 $R$，水平力 $F$ 指向上坡。對接觸點 $P$ 取力矩，摩擦力和正向力沒有力矩。輪心在 $P$ 下坡側、水平距離 $R\sin\theta$，這是重力的力臂；最高點在 $P$ 上方 $R\cos\theta + R$，這是 $F$ 的力臂。由 (12.2)：
> $$
> FR(1 + \cos\theta) = MgR\sin\theta \implies F = \frac{Mg\sin\theta}{1 + \cos\theta} = Mg\tan\frac{\theta}{2}.
> $$

> [!warning] 最高點不是接觸點的對面
> 最高點離 $P$ 的高度是 $R(1 + \cos\theta)$，不是 $2R\cos\theta$。

### EUP 12.54 and 12.55
題目：[[PHY1 HW Ch12 Questions#EUP 12.54 and 12.55|EUP 12.54 and 12.55]]

![EUP Figure 12.27|300](../Attachments/PHY1%20Ch12%20Fig%2012.27.png)

> [!solution] 答案
> 木塊寬 $w$、高 $h = 2w$。
> - 翻倒：重力的作用線越過下坡那條底邊時開始翻。重心在底面中心上方 $\tfrac{1}{2}h$，所以 $\tan\theta = \dfrac{w/2}{h/2} = \dfrac{w}{h} = 0.5$，$\theta = 26.6^{\circ}$。
> - 滑動：由 (5.2)，$mg\sin\theta = \mu mg\cos\theta$，$\tan\theta = \mu = 0.46$，$\theta = 24.7^{\circ}$。
>
> **54.** $24.7^{\circ} < 26.6^{\circ}$，木塊先**滑動**。
>
> **55.** 翻倒的角度要比滑動的小：$\tan^{-1}(w/h) < \tan^{-1}\mu$，即 $\mu > w/h = 0.5$。

## 加選：翻車條件

### EUP 12.66
題目：[[PHY1 HW Ch12 Questions#EUP 12.66|EUP 12.66]]

> [!solution] 答案
> 由翻車條件，$v^{2}/rg$ 不能超過 $\mathrm{SSF} = t/2h$。
>
> **(a)** $v = 90\ \mathrm{km/h} = 25\ \mathrm{m/s}$：
> $$
> \frac{v^{2}}{rg} = \frac{(25\ \mathrm{m/s})^{2}}{(70\ \mathrm{m})(9.8\ \mathrm{m/s^2})} = 0.91 < 1.06,
> $$
> 能安全通過。
>
> **(b)** 原本的重心高度 $h_{0} = \dfrac{t}{2\,\mathrm{SSF}} = \dfrac{1.63\ \mathrm{m}}{2(1.06)} = 0.769\ \mathrm{m}$。加上貨物後由質心的定義：
> $$
> \begin{aligned}
> h &= \frac{(2100\ \mathrm{kg})(0.769\ \mathrm{m}) + (300\ \mathrm{kg})(2.1\ \mathrm{m})}{2400\ \mathrm{kg}} = 0.935\ \mathrm{m}, \\
> \mathrm{SSF} &= \frac{1.63\ \mathrm{m}}{2(0.935\ \mathrm{m})} = 0.871,
> \end{aligned}
> $$
> $$
> v_{\max} = \sqrt{\mathrm{SSF} \cdot rg} = \sqrt{(0.871)(70\ \mathrm{m})(9.8\ \mathrm{m/s^2})} = 24\ \mathrm{m/s} = 88\ \mathrm{km/h}.
> $$

> [!warning] 輪距不變，重心變高
> 車頂的貨物抬高重心，SSF 從 $1.06$ 降到 $0.87$，速限下的 $0.91$ 已經超過。

## 加選：位能與穩定性

### EUP 12.29
題目：[[PHY1 HW Ch12 Questions#EUP 12.29|EUP 12.29]]

> [!solution] 答案
> 二維時每個方向的力都要為零：$F_{x} = -\partial U/\partial x$、$F_{y} = -\partial U/\partial y$。
>
> **(a)** $\dfrac{\partial U}{\partial x} = 2ax$、$\dfrac{\partial U}{\partial y} = -2ay$，在 $(0, 0)$ 都為零，所以是平衡點。
>
> **(b)** 沿 $x$（$y = 0$）：$U = ax^{2}$，$\dfrac{d^{2}U}{dx^{2}} = 2a > 0$，由 (12.4) **穩定**。沿 $y$（$x = 0$）：$U = -ay^{2}$，$\dfrac{d^{2}U}{dy^{2}} = -2a < 0$，由 (12.5) **不穩定**。位能曲面是馬鞍形，像圖 12.10 的山口。

### EUP 12.43 and 12.45
題目：[[PHY1 HW Ch12 Questions#EUP 12.43 and 12.45|EUP 12.43 and 12.45]]

![EUP Figure 12.8|420](../Attachments/PHY1%20Ch12%20Fig%2012.8.png)

> [!solution] 答案
> 長方體繞著地那端的短邊（轉軸）轉，長邊與水平夾 $\theta$。平放時重心在轉軸的水平距離 $\tfrac{1}{2}L$、高 $\tfrac{1}{2}w$ 處。
>
> **43.** 不穩定平衡時重心在轉軸正上方，轉軸到重心的連線鉛直。這條連線和長邊夾 $\tan^{-1}(w/L)$，所以 $\theta + \tan^{-1}(w/L) = 90^{\circ}$：
> $$
> \theta = \tan^{-1}\frac{L}{w}.
> $$
>
> **45.** (a) 重心高度 $y = \tfrac{1}{2}L\sin\theta + \tfrac{1}{2}w\cos\theta$，平放時 $\tfrac{1}{2}w$：
> $$
> U(\theta) = \tfrac{1}{2}mg(L\sin\theta + w\cos\theta - w), \qquad 0 \leq \theta \leq 90^{\circ}.
> $$
> (b) 由 (12.3)，$\dfrac{dU}{d\theta} = \tfrac{1}{2}mg(L\cos\theta - w\sin\theta) = 0 \implies \tan\theta = \dfrac{L}{w}$，和 43 一致。
>
> (c) $\dfrac{d^{2}U}{d\theta^{2}} = -\tfrac{1}{2}mg(L\sin\theta + w\cos\theta) < 0$（$0 \leq \theta \leq 90^{\circ}$ 時括號為正），由 (12.5) 是不穩定平衡。

## 加選：吊臂與滑輪

### EUP 12.68 to 12.71
題目：[[PHY1 HW Ch12 Questions#EUP 12.68 to 12.71|EUP 12.68 to 12.71]]

![EUP Figure 12.36|320](../Attachments/PHY1%20Ch12%20Fig%2012.36.png)

> [!solution] 答案
> 吊臂繞支點 $O$ 轉，長 $L$、與水平夾 $\beta$；吊臂繩從柱上的滑輪 $P$（在 $O$ 上方 $H$）拉住末端 $B$。$O$ 到繩的垂直距離是 $\dfrac{HL\cos\beta}{\overline{PB}}$（三角形 $OPB$ 面積的兩倍除以 $\overline{PB}$），重量的力矩和 $L\cos\beta$ 成正比，所以 $T \propto \overline{PB}$，其中 $\overline{PB}^{2} = L^{2} + H^{2} - 2HL\sin\beta$。
> - **68.** c. 水平的繩子對末端仍有力矩（末端在支點上方），撐得住；鉛直方向的力由支點提供。
> - **69.** a. 吊臂越低 $\overline{PB}$ 越長，在水平到鉛直之間，水平時最大。
> - **70.** c. 等速垂降時取樣繩的張力等於取樣裝置的重量，吊臂角度也不變，所以吊臂繩的張力不變。
> - **71.** b. 等速收繩，$\overline{PB}$ 等速變短；微分 $\overline{PB}^{2}$ 得 $\dfrac{d\beta}{dt} = \dfrac{\overline{PB}}{HL\cos\beta}\left(-\dfrac{d\overline{PB}}{dt}\right)$，吊臂抬高時 $\cos\beta$ 趨近零，角度增加得越來越快。

> [!warning] 71 和幾何有關
> $\overline{PB}/\cos\beta$ 在吊臂接近水平時可能先略減；照圖 12.36 的比例（$L$ 約 $3H$），吊臂在圖中的角度以上就是越抬越快。

## 加選：數據題

### EUP 12.67
題目：[[PHY1 HW Ch12 Questions#EUP 12.67|EUP 12.67]]

> [!solution] 答案
> 作 $U$–$x$ 圖，平衡在曲線的極小（穩定，(12.4)）和極大（不穩定，(12.5)）：
> - $x \approx 6\ \mathrm{nm}$（$U \approx 0.3\ \mathrm{aJ}$）：局部極小，**穩定**（$14.5\ \mathrm{nm}$ 處更低，嚴格說是亞穩定）。
> - $x \approx 10.5\ \mathrm{nm}$（$U \approx 3.3\ \mathrm{aJ}$）：局部極大，**不穩定**。
> - $x \approx 14.5\ \mathrm{nm}$（$U \approx -0.9\ \mathrm{aJ}$）：局部極小，**穩定**。
>
> 圖中的曲線是通過數據點的平滑曲線，只是輔助；數據點間隔大，位置只能估到約 $0.5\ \mathrm{nm}$。
>
> ![EUP 12.67 plot|480](../Attachments/PHY1%20Ch12%20Problem%2012.67%20plot.png)
