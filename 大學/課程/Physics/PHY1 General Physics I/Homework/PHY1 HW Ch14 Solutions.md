---
course: [PHY1]
semester: "115-1"
chapter: ["14.1", "14.2", "14.3", "14.4", "14.5", "14.6", "14.7", "14.8", "14.9"]
tags: [physics, homework, solutions, waves]
source:
  - "Own solutions; every number recomputed with Python, symbolic results with sympy"
  - "[[PHY1 Ch14 中文課本]]"
  - "[[PHY1 Ch14 Fig 14.36.png]]"
  - "[[PHY1 Ch14 Fig 14.37.png]]"
  - "[[PHY1 Ch14 Fig 14.38.png]]"
  - "[[PHY1 Ch14 Problem 14.82 fit.png]]"
created: 2026-12-20
questions: "[[PHY1 HW Ch14 Questions]]"
up: "[[PHY1 Index]]"
format: "physics-notes 1.1"
---
> [!note] 符號與公式
> - 式號照課本：$v = \lambda/T = \lambda f$ (14.1)；$k = 2\pi/\lambda$ (14.2)、$\omega = 2\pi/T$；$y = A\cos(kx \pm \omega t)$ (14.3)，**$-$ 號往 $+x$、$+$ 號往 $-x$**；$v = \omega/k$ (14.4)；波動方程式 $\partial^{2}y/\partial x^{2} = (1/v^{2})\,\partial^{2}y/\partial t^{2}$ (14.5)。
> - 弦上的波速 $v = \sqrt{F/\mu}$ (14.6)，**只限小擾動**；平均功率 $\bar{P} = \tfrac{1}{2}\mu\omega^{2}A^{2}v$ (14.7)，**簡諧波**。
> - 強度 $I = P/A$，球面波 $I = P/4\pi r^{2}$ (14.8)，**點波源、向各方向均勻、沒有吸收**；氣體中的聲速 $v = \sqrt{\gamma p/\rho}$ (14.9)，雙原子 $\gamma = 7/5$、單原子 $\gamma = 5/3$；$\beta = 10\log(I/I_{0})$ (14.10)，$I_{0} = 10^{-12}\ \mathrm{W/m^2}$。
> - 拍頻是兩頻率之差 $\lvert f_{1} - f_{2} \rvert$；兩個同相點波源的節線在路徑差 $\tfrac{1}{2}\lambda$、$\tfrac{3}{2}\lambda$……處（14.6 節）。
> - 駐波：兩端固定的弦或兩端開口的管 $L = m\lambda/2$ (14.13)，$f_{m} = mf_{1}$；一端固定一端自由的弦或一端封閉的管，$L$ 是 $\lambda/4$ 的**奇數**倍，$f_{n} = nf_{1}$，$n = 1, 3, 5, \ldots$。
> - 都卜勒：移動波源 $\lambda' = \lambda(1 \mp u/v)$ (14.14)、$f' = f/(1 \pm u/v)$ (14.15)，**接近取 $-$**；移動觀察者 $f' = f(1 \pm u/v)$ (14.16)，**接近取 $+$**；$u$、$v$ 都**相對於介質**。用在電磁波**只限 $u \ll c$**。反射時頻移兩次，$u \ll v$ 時 $\Delta f \approx 2fu/v$。
> - 震波 $\sin\theta = v/u$，**只在 $u > v$**，$u/v$ 是馬赫數。
> - 題目沒給聲速時取 $343\ \mathrm{m/s}$；$c = 3.00 \times 10^{8}\ \mathrm{m/s}$；$g = 9.8\ \mathrm{m/s^2}$。中間值多留一位有效數字。

## 答案總表

| 題目 | 答案 |
| --- | --- |
| [[PHY1 HW Ch14 Questions#EUP 14.12\|EUP 14.12]] | (a) $0.20\ \mathrm{s}$；(b) $6.9\ \mathrm{cm}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.14\|EUP 14.14]] | $1.53\ \mathrm{km}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.17\|EUP 14.17]] | (a) $1.6\ \mathrm{cm}$；(b) $9.4\ \mathrm{cm}$；(c) $0.21\ \mathrm{s}$；(d) $45\ \mathrm{cm/s}$；(e) $-x$ 方向 |
| [[PHY1 HW Ch14 Questions#EUP 14.20\|EUP 14.20]] | $v = \sqrt{gh}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.21\|EUP 14.21]] | $2.5 \times 10^{2}\ \mathrm{m/s}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.23\|EUP 14.23]] | $20\ \mathrm{m/s}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.25\|EUP 14.25]] | $12\ \mathrm{W}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.27\|EUP 14.27]] | $343\ \mathrm{m/s}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.29\|EUP 14.29]] | $269\ \mathrm{m/s}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.32\|EUP 14.32]] | 每 $12\ \mathrm{s}$ 一次 |
| [[PHY1 HW Ch14 Questions#EUP 14.55\|EUP 14.55]] | $y = 2A\cos(\varphi/2)\cos(kx - \omega t + \varphi/2)$，振幅 $2A\lvert \cos(\varphi/2) \rvert$ |
| [[PHY1 HW Ch14 Questions#EUP 14.35\|EUP 14.35]] | (a) $320\ \mathrm{Hz}$；(b) $80\ \mathrm{Hz}$；(c) $240\ \mathrm{Hz}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.68\|EUP 14.68]] | $2.21\ \mathrm{g}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.39\|EUP 14.39]] | $94\ \mathrm{Hz}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.41\|EUP 14.41]] | 以 $2.4 \times 10^{7}\ \mathrm{m/s}$（約 $0.079c$）遠離地球 |
| [[PHY1 HW Ch14 Questions#EUP 14.75\|EUP 14.75]] | (a) 南半天球；(b) 約 $3000\ \mathrm{km}$，夾角約 $46^{\circ}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.19\|EUP 14.19]] | $y = 1.5\cos(0.785x - 0.604t)$（$\mathrm{cm}$、$\mathrm{s}$） |
| [[PHY1 HW Ch14 Questions#EUP 14.50 and 14.62\|EUP 14.50 and 14.62]] | 50：$v = \sqrt{yg}$；62：$t = 2\sqrt{L/g}$（證明） |
| [[PHY1 HW Ch14 Questions#EUP 14.58\|EUP 14.58]] | (a) $27\ \mathrm{cm}$；(b) $2.5 \times 10^{2}\ \mathrm{N/m}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.56\|EUP 14.56]] | (a) $1.75\ \mathrm{cm}$；(b) $29.8\ \mathrm{cm}$；(c) $13.5\ \mathrm{ms}$；(d) $22.1\ \mathrm{m/s}$；(e) $49.4\ \mathrm{W}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.60\|EUP 14.60]] | $86\ \mathrm{m}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.65 and 14.66\|EUP 14.65 and 14.66]] | 65：$10\log 2 = 3.01\ \mathrm{dB}$；66：(a) 變 $\tfrac{1}{4}$；(b) 減少 $6.0\ \mathrm{dB}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.67\|EUP 14.67]] | $6.3\ \mathrm{m}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.30\|EUP 14.30]] | $\gamma = 1.41$，雙原子 |
| [[PHY1 HW Ch14 Questions#EUP 14.81\|EUP 14.81]] | $256\ \mathrm{Hz}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.36\|EUP 14.36]] | $166\ \mathrm{Hz}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.70\|EUP 14.70]] | (a) $3.9\ \mathrm{m}$；(b) $7.8\ \mathrm{m}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.74\|EUP 14.74]] | (a) $69\ \mathrm{Hz}$；(b) $621\ \mathrm{m/s}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.76\|EUP 14.76]] | $1.5\ \mathrm{cm/s}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.77\|EUP 14.77]] | $120\ \mathrm{km/h}$，雷達沒錯，判超速 |
| [[PHY1 HW Ch14 Questions#EUP 14.63\|EUP 14.63]] | $211\ \mathrm{m/s}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.73\|EUP 14.73]] | $9.5\ \mathrm{km}$ |
| [[PHY1 HW Ch14 Questions#EUP 14.83 to 14.86\|EUP 14.83 to 14.86]] | b, a, b, d |
| [[PHY1 HW Ch14 Questions#EUP 14.82\|EUP 14.82]] | $I$ 對 $1/r^{2}$ 作圖；$P = 1.5 \times 10^{3}\ \mathrm{W}$ |

## 老師勾選：波長、週期與頻率

### EUP 14.12
題目：[[PHY1 HW Ch14 Questions#EUP 14.12|EUP 14.12]]

> [!solution] 答案
> $v = 35\ \mathrm{cm/s}$、$f = 5.1\ \mathrm{Hz}$。
> - (a) $T = \dfrac{1}{f} = \dfrac{1}{5.1\ \mathrm{Hz}} = 0.20\ \mathrm{s}$。
> - (b) 由 (14.1)，$\lambda = \dfrac{v}{f} = \dfrac{35\ \mathrm{cm/s}}{5.1\ \mathrm{Hz}} = 6.9\ \mathrm{cm}$。

### EUP 14.14
題目：[[PHY1 HW Ch14 Questions#EUP 14.14|EUP 14.14]]

> [!solution] 答案
> 地震波 $t = 4.64\ \mathrm{min} = 278.4\ \mathrm{s}$ 走了 $d = 1350\ \mathrm{km}$，波速 $v = d/t$；地震儀隨波振盪的頻率就是波的頻率。由 (14.1)，
> $$
> \lambda = \frac{v}{f} = \frac{d}{tf} = \frac{1350 \times 10^{3}\ \mathrm{m}}{(278.4\ \mathrm{s})(3.17\ \mathrm{Hz})} = 1.53 \times 10^{3}\ \mathrm{m} = 1.53\ \mathrm{km}.
> $$

## 老師勾選：波的數學描述

### EUP 14.17
題目：[[PHY1 HW Ch14 Questions#EUP 14.17|EUP 14.17]]

> [!solution] 答案
> 和 (14.3) $y = A\cos(kx \pm \omega t)$ 比較：$A = 1.6\ \mathrm{cm}$、$k = 0.67\ \mathrm{cm^{-1}}$、$\omega = 30\ \mathrm{s^{-1}}$。
> - (a) $A = 1.6\ \mathrm{cm}$。
> - (b) 由 (14.2)，$\lambda = \dfrac{2\pi}{k} = \dfrac{2\pi}{0.67\ \mathrm{cm^{-1}}} = 9.4\ \mathrm{cm}$。
> - (c) $T = \dfrac{2\pi}{\omega} = \dfrac{2\pi}{30\ \mathrm{s^{-1}}} = 0.21\ \mathrm{s}$。
> - (d) 由 (14.4)，$v = \dfrac{\omega}{k} = \dfrac{30\ \mathrm{s^{-1}}}{0.67\ \mathrm{cm^{-1}}} = 45\ \mathrm{cm/s}$。
> - (e) 相位是 $kx + \omega t$（$+$ 號），波往 $-x$ 方向傳播。

> [!warning] $+$ 號往 $-x$
> 相位固定的點滿足 $x = -(\omega/k)t + C$（$C$ 是常數），隨時間往 $-x$ 移。

### EUP 14.20
題目：[[PHY1 HW Ch14 Questions#EUP 14.20|EUP 14.20]]

> [!solution] 答案
> 和 (14.5) $\dfrac{\partial^{2}y}{\partial x^{2}} = \dfrac{1}{v^{2}}\dfrac{\partial^{2}y}{\partial t^{2}}$ 比較，$v^{2} = gh$：
> $$
> v = \sqrt{gh}.
> $$

## 老師勾選：弦上的波速

### EUP 14.21
題目：[[PHY1 HW Ch14 Questions#EUP 14.21|EUP 14.21]]

> [!solution] 答案
> 由 (14.6)，
> $$
> v = \sqrt{\frac{F}{\mu}} = \sqrt{\frac{250 \times 10^{6}\ \mathrm{N}}{4100\ \mathrm{kg/m}}} = 247\ \mathrm{m/s} \approx 2.5 \times 10^{2}\ \mathrm{m/s}.
> $$

### EUP 14.23
題目：[[PHY1 HW Ch14 Questions#EUP 14.23|EUP 14.23]]

> [!solution] 答案
> 同一條弦，$\mu$ 不變，由 (14.6) $v \propto \sqrt{F}$：
> $$
> v_{2} = v_{1}\sqrt{\frac{F_{2}}{F_{1}}} = (11\ \mathrm{m/s})\sqrt{\frac{50\ \mathrm{N}}{15\ \mathrm{N}}} = 20\ \mathrm{m/s}.
> $$

## 老師勾選：波的功率

### EUP 14.25
題目：[[PHY1 HW Ch14 Questions#EUP 14.25|EUP 14.25]]

> [!solution] 答案
> $\mu = 0.280\ \mathrm{kg/m}$、$F = 550\ \mathrm{N}$、$A = 0.060\ \mathrm{m}$。由 (14.6)，$v = \sqrt{F/\mu} = \sqrt{(550\ \mathrm{N})/(0.280\ \mathrm{kg/m})} = 44.3\ \mathrm{m/s}$；$\omega = 2\pi f = 2\pi(3.7\ \mathrm{Hz}) = 23.2\ \mathrm{s^{-1}}$。由 (14.7)，
> $$
> \begin{aligned}
> \bar{P} &= \tfrac{1}{2}\mu\omega^{2}A^{2}v \\
> &= \tfrac{1}{2}(0.280\ \mathrm{kg/m})(23.2\ \mathrm{s^{-1}})^{2}(0.060\ \mathrm{m})^{2}(44.3\ \mathrm{m/s}) = 12\ \mathrm{W}.
> \end{aligned}
> $$

> [!warning] $v$ 是波速
> (14.7) 的 $v$ 是波速 $\sqrt{F/\mu}$，不是弦上一點的速率 $\omega A$。

## 老師勾選：聲速

### EUP 14.27
題目：[[PHY1 HW Ch14 Questions#EUP 14.27|EUP 14.27]]

> [!solution] 答案
> 空氣是雙原子氣體，$\gamma = 7/5$。由 (14.9)，
> $$
> v = \sqrt{\frac{\gamma p}{\rho}} = \sqrt{\frac{1.4(101 \times 10^{3}\ \mathrm{N/m^2})}{1.20\ \mathrm{kg/m^3}}} = 343\ \mathrm{m/s}.
> $$

### EUP 14.29
題目：[[PHY1 HW Ch14 Questions#EUP 14.29|EUP 14.29]]

> [!solution] 答案
> 由 (14.9)，
> $$
> v = \sqrt{\frac{\gamma p}{\rho}} = \sqrt{\frac{1.31(1.95 \times 10^{4}\ \mathrm{N/m^2})}{0.352\ \mathrm{kg/m^3}}} = 269\ \mathrm{m/s}.
> $$

## 老師勾選：波的疊加與拍

### EUP 14.32
題目：[[PHY1 HW Ch14 Questions#EUP 14.32|EUP 14.32]]

> [!solution] 答案
> 取引擎聲的頻率等於螺旋槳的轉速。兩個頻率稍有不同的聲波疊加產生拍，振幅起伏的頻率是兩頻率之差（14.6 節）：
> $$
> f_{\mathrm{beat}} = f_{2} - f_{1} = \left(980\ \frac{\mathrm{rev}}{\mathrm{min}} - 975\ \frac{\mathrm{rev}}{\mathrm{min}}\right)\left(\frac{1\ \mathrm{min}}{60\ \mathrm{s}}\right) = 0.0833\ \mathrm{Hz}.
> $$
> 峰值的間隔 $T_{\mathrm{beat}} = 1/f_{\mathrm{beat}} = 12\ \mathrm{s}$。

> [!warning] 拍頻是差，不是差的一半
> 包絡 $\cos[\tfrac{1}{2}(\omega_{1} - \omega_{2})t]$ 每一週有兩個振幅峰，所以拍頻是 $f_{2} - f_{1}$，不是 $\tfrac{1}{2}(f_{2} - f_{1})$。

### EUP 14.55
題目：[[PHY1 HW Ch14 Questions#EUP 14.55|EUP 14.55]]

> [!solution] 答案
> 令 $\alpha = kx - \omega t$，用 $\cos a + \cos b = 2\cos\tfrac{1}{2}(a - b)\cos\tfrac{1}{2}(a + b)$（14.6 節）與 $\cos(-x) = \cos x$：
> $$
> y_{1} + y_{2} = A[\cos\alpha + \cos(\alpha + \varphi)] = 2A\cos\left(\frac{\varphi}{2}\right)\cos\left(kx - \omega t + \frac{\varphi}{2}\right).
> $$
> 這是 (14.3) 的形式（$k$、$\omega$ 不變，相位多 $\varphi/2$），所以疊加是簡諧波，振幅
> $$
> A' = 2A\left\lvert \cos\frac{\varphi}{2} \right\rvert.
> $$
> $\varphi = 0$ 時 $A' = 2A$（建設性干涉），$\varphi = \pi$ 時 $A' = 0$（破壞性干涉）。$\blacksquare$

## 老師勾選：駐波

### EUP 14.35
題目：[[PHY1 HW Ch14 Questions#EUP 14.35|EUP 14.35]]

> [!solution] 答案
> 兩端固定：由 (14.13) $\lambda = 2L/m$，$f_{m} = mv/2L = mf_{1}$，$f_{1} = v/2L = 160\ \mathrm{Hz}$。一端固定一端自由：$L$ 是 $\lambda/4$ 的奇數倍，$f_{n} = nv/4L$，$n = 1, 3, 5, \ldots$；同一條弦、同樣張力，$v$ 和 $L$ 不變。
> - (a) $f_{2} = 2f_{1} = 320\ \mathrm{Hz}$。
> - (b) $f = \dfrac{v}{4L} = \tfrac{1}{2}f_{1} = 80\ \mathrm{Hz}$。
> - (c) 下一個是 $n = 3$：$3(80\ \mathrm{Hz}) = 240\ \mathrm{Hz}$。

> [!warning] 一端自由只有奇數倍
> (c) 不是 $2 \times 80\ \mathrm{Hz} = 160\ \mathrm{Hz}$：自由端必須是波腹，偶數模態不存在。

### EUP 14.68
題目：[[PHY1 HW Ch14 Questions#EUP 14.68|EUP 14.68]]

> [!solution] 答案
> $440\ \mathrm{Hz}$ 是基頻：兩端固定，由 (14.13) $m = 1$，$\lambda = 2L = 0.778\ \mathrm{m}$；由 (14.1)，弦上的波速 $v = f\lambda = (440\ \mathrm{Hz})(0.778\ \mathrm{m}) = 342.3\ \mathrm{m/s}$。由 (14.6) $\mu = F/v^{2}$，弦的質量
> $$
> m = \mu L = \frac{FL}{v^{2}} = \frac{(667\ \mathrm{N})(0.389\ \mathrm{m})}{(342.3\ \mathrm{m/s})^{2}} = 2.21 \times 10^{-3}\ \mathrm{kg} = 2.21\ \mathrm{g}.
> $$

> [!warning] 弦上的波速不是聲速
> $342\ \mathrm{m/s}$ 只是剛好接近空氣中的聲速；要用弦上駐波的 $\lambda = 2L$ 求，不能直接拿 $343\ \mathrm{m/s}$。

## 老師勾選：都卜勒效應

### EUP 14.39
題目：[[PHY1 HW Ch14 Questions#EUP 14.39|EUP 14.39]]

> [!solution] 答案
> 警笛（波源）靜止，消防員是朝波源移動的觀察者，(14.16) 取 $+$ 號。$u = 100\ \mathrm{km/h} = 27.8\ \mathrm{m/s}$，$v = 343\ \mathrm{m/s}$：
> $$
> f' = f\left(1 + \frac{u}{v}\right) = (87\ \mathrm{Hz})\left(1 + \frac{27.8\ \mathrm{m/s}}{343\ \mathrm{m/s}}\right) = 94\ \mathrm{Hz}.
> $$

> [!warning] 移動的是觀察者
> 用移動波源的 (14.15) 會得到 $95\ \mathrm{Hz}$；$u \ll v$ 時兩式只差一點，但式子要選對。

### EUP 14.41
題目：[[PHY1 HW Ch14 Questions#EUP 14.41|EUP 14.41]]

> [!solution] 答案
> 收到的波長比靜止時長，所以星系**遠離**地球。由 (14.14b) $\lambda' = \lambda(1 + u/c)$，
> $$
> u = c\left(\frac{\lambda'}{\lambda} - 1\right) = (3.00 \times 10^{8}\ \mathrm{m/s})\left(\frac{708\ \mathrm{nm}}{656\ \mathrm{nm}} - 1\right) = 2.4 \times 10^{7}\ \mathrm{m/s},
> $$
> 約光速的 $7.9\%$。星系以約 $2.4 \times 10^{7}\ \mathrm{m/s}$ 遠離地球。

> [!warning] 只是近似
> 電磁波用 (14.14) 只限 $u \ll c$；這裡 $u/c = 0.079$，近似還可以用。

## 老師勾選：平面波的到達時間差

### EUP 14.75
題目：[[PHY1 HW Ch14 Questions#EUP 14.75|EUP 14.75]]

> [!solution] 答案
> **(a)** Livingston（路易斯安那州，約北緯 $31^{\circ}$）在 Hanford（華盛頓州，約北緯 $46^{\circ}$）的南方（偏東）。平面波先到 Livingston，表示傳播方向有從 Livingston 指向 Hanford 的分量，波由南往北走：來自**南半天球**。
>
> **(b)** 兩地直線距離約 $D \approx 3.0 \times 10^{3}\ \mathrm{km}$。波前垂直於傳播方向；兩地的到達時間差 $\Delta t$ 內波前前進 $c\,\Delta t$，它是 $D$ 在傳播方向上的投影：
> $$
> \cos\theta = \frac{c\,\Delta t}{D} = \frac{(3.00 \times 10^{8}\ \mathrm{m/s})(7.0 \times 10^{-3}\ \mathrm{s})}{3.0 \times 10^{6}\ \mathrm{m}} = 0.70 \implies \theta \approx 46^{\circ}.
> $$

> [!warning] $c\,\Delta t$ 不是兩地距離
> $c\,\Delta t = 2100\ \mathrm{km}$ 比 $D$ 短，因為波不是沿兩地連線傳播；沿連線傳播時時間差最大，約 $10\ \mathrm{ms}$。

## 加選：由波形圖寫出波

### EUP 14.19
題目：[[PHY1 HW Ch14 Questions#EUP 14.19|EUP 14.19]]

![EUP Figure 14.36|480](../Attachments/PHY1%20Ch14%20Fig%2014.36.png)

> [!solution] 答案
> 由圖：$A = 1.5\ \mathrm{cm}$、$\lambda = 8.0\ \mathrm{cm}$；$t = 0$ 時 $x = 0$ 是波峰，所以用 cosine。$2.6\ \mathrm{s}$ 內波峰從 $x = 0$ 移到 $x = 2.0\ \mathrm{cm}$，波往 $+x$ 方向，$v = (2.0\ \mathrm{cm})/(2.6\ \mathrm{s}) = 0.769\ \mathrm{cm/s}$。由 (14.2)、(14.4)，
> $$
> \begin{aligned}
> k &= \frac{2\pi}{\lambda} = \frac{2\pi}{8.0\ \mathrm{cm}} = 0.785\ \mathrm{cm^{-1}}, \\
> \omega &= kv = (0.785\ \mathrm{cm^{-1}})(0.769\ \mathrm{cm/s}) = 0.604\ \mathrm{s^{-1}}.
> \end{aligned}
> $$
> 由 (14.3) 取 $-$ 號：
> $$
> y(x, t) = 1.5\cos(0.785x - 0.604t),
> $$
> $x$、$y$ 以公分、$t$ 以秒計。

> [!warning] 圖只給到差一個波長
> 波峰也可能往右移了 $2\ \mathrm{cm}$ 加整數個波長，或往左移 $6\ \mathrm{cm}$；這裡取最小的位移、往右。

## 加選：張力會變的弦

### EUP 14.50 and 14.62
題目：[[PHY1 HW Ch14 Questions#EUP 14.50 and 14.62|EUP 14.50 and 14.62]]

> [!solution] 答案
> **50.** $y$ 從底端往上量，纜繩單位長度質量 $\mu$。高度 $y$ 處的張力撐住下方那段纜繩的重量：$F = \mu yg$。由 (14.6)，
> $$
> v = \sqrt{\frac{F}{\mu}} = \sqrt{\frac{\mu yg}{\mu}} = \sqrt{yg}. \quad \blacksquare
> $$
> **62.** 波走過 $dy$ 要 $dt = dy/v = dy/\sqrt{gy}$，從底端到頂端積分：
> $$
> t = \int_{0}^{L}\frac{dy}{\sqrt{gy}} = \frac{1}{\sqrt{g}}\Big[2\sqrt{y}\Big]_{0}^{L} = 2\sqrt{\frac{L}{g}}. \quad \blacksquare
> $$

> [!warning] 波速不是定值
> 張力隨高度變，$v$ 也跟著變，不能用 $t = L/v$。

### EUP 14.58
題目：[[PHY1 HW Ch14 Questions#EUP 14.58|EUP 14.58]]

> [!solution] 答案
> 彈簧質量 $m = 0.400\ \mathrm{kg}$，拉到長度 $L$ 時 $\mu = m/L$、張力 $F = k(L - L_{0})$。由 (14.6)，
> $$
> v^{2} = \frac{F}{\mu} = \frac{k(L - L_{0})L}{m}.
> $$
> 兩組數據相除，$k$ 和 $m$ 消掉：
> $$
> \frac{v_{2}^{2}}{v_{1}^{2}} = \frac{(L_{2} - L_{0})L_{2}}{(L_{1} - L_{0})L_{1}} \implies \frac{(12\ \mathrm{m/s})^{2}}{(4.2\ \mathrm{m/s})^{2}} = \frac{(0.63\ \mathrm{m} - L_{0})(0.63\ \mathrm{m})}{(0.35\ \mathrm{m} - L_{0})(0.35\ \mathrm{m})}.
> $$
> - (a) 這是 $L_{0}$ 的一次方程式，解得 $L_{0} = 0.271\ \mathrm{m} \approx 27\ \mathrm{cm}$。
> - (b) $k = \dfrac{mv_{1}^{2}}{(L_{1} - L_{0})L_{1}} = \dfrac{(0.400\ \mathrm{kg})(4.2\ \mathrm{m/s})^{2}}{(0.35\ \mathrm{m} - 0.271\ \mathrm{m})(0.35\ \mathrm{m})} = 2.5 \times 10^{2}\ \mathrm{N/m}$。

> [!warning] $\mu$ 跟著長度變
> 拉長時質量不變、長度變，$\mu = m/L$ 也變；張力用伸長量 $L - L_{0}$，不是 $L$。

## 加選：波的功率

### EUP 14.56
題目：[[PHY1 HW Ch14 Questions#EUP 14.56|EUP 14.56]]

> [!solution] 答案
> 和 (14.3) 比較（sine 也一樣）：$A = 1.75\ \mathrm{cm}$、$k = 0.211\ \mathrm{cm^{-1}} = 21.1\ \mathrm{m^{-1}}$、$\omega = 466\ \mathrm{s^{-1}}$。
> - (a) $A = 1.75\ \mathrm{cm}$。
> - (b) 由 (14.2)，$\lambda = 2\pi/k = 2\pi/(0.211\ \mathrm{cm^{-1}}) = 29.8\ \mathrm{cm}$。
> - (c) $T = 2\pi/\omega = 2\pi/(466\ \mathrm{s^{-1}}) = 13.5\ \mathrm{ms}$。
> - (d) 由 (14.4)，$v = \omega/k = (466\ \mathrm{s^{-1}})/(21.1\ \mathrm{m^{-1}}) = 22.1\ \mathrm{m/s}$。
>
> (e) 由 (14.6) $\mu = F/v^{2}$，代入 (14.7)：
> $$
> \bar{P} = \tfrac{1}{2}\frac{F}{v^{2}}\omega^{2}A^{2}v = \frac{F\omega^{2}A^{2}}{2v} = \frac{(32.8\ \mathrm{N})(466\ \mathrm{s^{-1}})^{2}(0.0175\ \mathrm{m})^{2}}{2(22.1\ \mathrm{m/s})} = 49.4\ \mathrm{W}.
> $$

> [!warning] 先換成公尺
> $k$ 和 $A$ 是以公分給的；算功率前換成 $\mathrm{m^{-1}}$ 和 $\mathrm{m}$，結果才是瓦特。

## 加選：強度與距離

### EUP 14.60
題目：[[PHY1 HW Ch14 Questions#EUP 14.60|EUP 14.60]]

![EUP Figure 14.37|420](../Attachments/PHY1%20Ch14%20Fig%2014.37.png)

> [!solution] 答案
> 較近的觀察者離光源 $x$，較遠的離 $x + 20\ \mathrm{m}$。由 (14.8)，$I \propto 1/r^{2}$：
> $$
> \frac{I_{\mathrm{near}}}{I_{\mathrm{far}}} = \frac{(x + 20\ \mathrm{m})^{2}}{x^{2}} = 1.52 \implies x = \frac{20\ \mathrm{m}}{\sqrt{1.52} - 1} = 86\ \mathrm{m}.
> $$

> [!warning] 大 52% 是 1.52 倍
> 比值是 $1.52$，不是 $0.52$。

## 加選：分貝

### EUP 14.65 and 14.66
題目：[[PHY1 HW Ch14 Questions#EUP 14.65 and 14.66|EUP 14.65 and 14.66]]

> [!solution] 答案
> **65.** 由 (14.10)，強度從 $I$ 變成 $2I$：
> $$
> \Delta\beta = 10\log\left(\frac{2I}{I_{0}}\right) - 10\log\left(\frac{I}{I_{0}}\right) = 10\log 2 = 3.01\ \mathrm{dB} \approx 3\ \mathrm{dB}. \quad \blacksquare
> $$
> **66.**
> - (a) 由 (14.8)，$I \propto 1/r^{2}$，距離加倍，強度變成原來的 $\tfrac{1}{4}$。
> - (b) $\Delta\beta = 10\log\tfrac{1}{4} = -6.0\ \mathrm{dB}$，減少約 $6\ \mathrm{dB}$。

### EUP 14.67
題目：[[PHY1 HW Ch14 Questions#EUP 14.67|EUP 14.67]]

> [!solution] 答案
> 減少 $10\ \mathrm{dB}$，由 (14.10) 強度變成 $\tfrac{1}{10}$；由 (14.8) $I \propto 1/r^{2}$：
> $$
> r_{2} = r_{1}\sqrt{\frac{I_{1}}{I_{2}}} = (2.0\ \mathrm{m})\sqrt{10} = 6.3\ \mathrm{m}.
> $$

> [!warning] 響度減半不是強度減半
> 響度減半是 $-10\ \mathrm{dB}$（強度 $\tfrac{1}{10}$）；強度減半只是 $-3\ \mathrm{dB}$。

## 加選：聲速

### EUP 14.30
題目：[[PHY1 HW Ch14 Questions#EUP 14.30|EUP 14.30]]

> [!solution] 答案
> 由 (14.9) 解出 $\gamma$：
> $$
> \gamma = \frac{\rho v^{2}}{p} = \frac{(1.0\ \mathrm{kg/m^3})(327\ \mathrm{m/s})^{2}}{76 \times 10^{3}\ \mathrm{N/m^2}} = 1.41 \approx \frac{7}{5}.
> $$
> 雙原子分子（單原子是 $5/3 = 1.67$）。

## 加選：二維的干涉

### EUP 14.81
題目：[[PHY1 HW Ch14 Questions#EUP 14.81|EUP 14.81]]

> [!solution] 答案
> 兩喇叭同相發聲，中垂線上建設性干涉；第一個極小在路徑差 $\lambda/2$ 的節線上（14.6 節）。喇叭在中垂線兩側各 $1.425\ \mathrm{m}$，你離喇叭連線 $10.0\ \mathrm{m}$、離中垂線 $2.44\ \mathrm{m}$：
> $$
> \begin{aligned}
> r_{1} &= \sqrt{(10.0\ \mathrm{m})^{2} + (2.44\ \mathrm{m} + 1.425\ \mathrm{m})^{2}} = 10.721\ \mathrm{m}, \\
> r_{2} &= \sqrt{(10.0\ \mathrm{m})^{2} + (2.44\ \mathrm{m} - 1.425\ \mathrm{m})^{2}} = 10.051\ \mathrm{m}.
> \end{aligned}
> $$
> $\lambda = 2(r_{1} - r_{2}) = 1.339\ \mathrm{m}$，由 (14.1)，
> $$
> f = \frac{v}{\lambda} = \frac{343\ \mathrm{m/s}}{1.339\ \mathrm{m}} = 256\ \mathrm{Hz}.
> $$

> [!warning] 路徑差要算到小數點後三位
> $r_{1} - r_{2}$ 是兩個相近數字之差，中間值四捨五入太早會讓 $\lambda$ 差很多。

## 加選：駐波

### EUP 14.36
題目：[[PHY1 HW Ch14 Questions#EUP 14.36|EUP 14.36]]

> [!solution] 答案
> 按住中點，中點變成波節。兩端和中點都是波節的最長波長是 $\lambda = L$，即原來那條弦的 $m = 2$ 模態；張力和 $\mu$ 不變，$v$ 不變，由 (14.13) $f_{m} = mf_{1}$：
> $$
> f = 2f_{1} = 2(83\ \mathrm{Hz}) = 166\ \mathrm{Hz}.
> $$

### EUP 14.70
題目：[[PHY1 HW Ch14 Questions#EUP 14.70|EUP 14.70]]

> [!solution] 答案
> 聲速取 $343\ \mathrm{m/s}$；最低音由最長的管子的基頻發出，由 (14.1) $\lambda = v/f$。
> - (a) 一端封閉：$L = \dfrac{\lambda}{4} = \dfrac{v}{4f} = \dfrac{343\ \mathrm{m/s}}{4(22\ \mathrm{Hz})} = 3.9\ \mathrm{m}$。
> - (b) 兩端開口：$L = \dfrac{\lambda}{2} = \dfrac{v}{2f} = \dfrac{343\ \mathrm{m/s}}{2(22\ \mathrm{Hz})} = 7.8\ \mathrm{m}$。

### EUP 14.74
題目：[[PHY1 HW Ch14 Questions#EUP 14.74|EUP 14.74]]

> [!solution] 答案
> 一端開口（另一端封閉）的管：$L$ 是 $\lambda/4$ 的奇數倍，$f_{n} = nf_{1}$，$n = 1, 3, 5, \ldots$，相鄰兩個模態差 $2f_{1}$。
> - (a) $2f_{1} = 483\ \mathrm{Hz} - 345\ \mathrm{Hz} = 138\ \mathrm{Hz}$，$f_{1} = 69\ \mathrm{Hz}$（檢查：$345 = 5 \times 69$、$483 = 7 \times 69$，都是奇數倍）。
> - (b) 基頻 $\lambda_{1} = 4L$，由 (14.1)，$v = 4Lf_{1} = 4(2.25\ \mathrm{m})(69\ \mathrm{Hz}) = 621\ \mathrm{m/s}$。

> [!warning] 相鄰模態差 $2f_{1}$
> 只有奇數模態；把差 $138\ \mathrm{Hz}$ 當成 $f_{1}$，會得到 $345/138 = 2.5$，不是整數。

## 加選：反射的都卜勒頻移

### EUP 14.76
題目：[[PHY1 HW Ch14 Questions#EUP 14.76|EUP 14.76]]

> [!solution] 答案
> 軟組織中的聲速取 $v = 1500\ \mathrm{m/s}$（Exercise 15），心臟壁以 $u$ 朝探頭移動。第一次，心臟壁是移動的觀察者，由 (14.16) 收到 $f(1 + u/v)$；第二次，它是移動的波源，由 (14.15)，探頭收到
> $$
> f'' = f\,\frac{1 + u/v}{1 - u/v} \approx f\left(1 + \frac{2u}{v}\right) \quad (u \ll v).
> $$
> 頻移 $\Delta f = 2fu/v$：
> $$
> u = \frac{v\,\Delta f}{2f} = \frac{(1500\ \mathrm{m/s})(100\ \mathrm{Hz})}{2(5.0 \times 10^{6}\ \mathrm{Hz})} = 1.5 \times 10^{-2}\ \mathrm{m/s} = 1.5\ \mathrm{cm/s}.
> $$

> [!warning] 兩次頻移
> 只算一次會得到 $3.0\ \mathrm{cm/s}$，大了一倍。

### EUP 14.77
題目：[[PHY1 HW Ch14 Questions#EUP 14.77|EUP 14.77]]

> [!solution] 答案
> 雷達波從車子反射，和 Problem 76 一樣頻移兩次（電磁波，$u \ll c$）：$\Delta f = 2fu/c$，
> $$
> u = \frac{c\,\Delta f}{2f} = \frac{(3.00 \times 10^{8}\ \mathrm{m/s})(15.6 \times 10^{3}\ \mathrm{Hz})}{2(70 \times 10^{9}\ \mathrm{Hz})} = 33.4\ \mathrm{m/s} = 120\ \mathrm{km/h}.
> $$
> 你的 $240\ \mathrm{km/h}$ 只算了一次頻移，漏了因子 2。雷達沒問題，法官應判你超速。

## 加選：聲音的延遲與震波

### EUP 14.63
題目：[[PHY1 HW Ch14 Questions#EUP 14.63|EUP 14.63]]

> [!solution] 答案
> 現在聽到的聲音，是飛機在 $P$ 點（沿航線往回、與鉛直夾 $\theta = 38^{\circ}$）時發出的。聲音從 $P$ 走到你的時間 $t$ 內，飛機從 $P$ 飛到你正上方；高度 $h$：
> $$
> vt = \frac{h}{\cos\theta}, \qquad ut = h\tan\theta \implies u = v\sin\theta = (343\ \mathrm{m/s})\sin 38^{\circ} = 211\ \mathrm{m/s}.
> $$

> [!warning] 不是震波
> $u < v$，所以是 $u = v\sin\theta$，不是馬赫角的 $\sin\theta = v/u$；高度 $5.4\ \mathrm{km}$ 用不到。

### EUP 14.73
題目：[[PHY1 HW Ch14 Questions#EUP 14.73|EUP 14.73]]

> [!solution] 答案
> 馬赫數 $u/v = 2.0$，由震波的式子 $\sin\theta = v/u = 0.50$，$\theta = 30^{\circ}$。圓錐面從飛機往後下方延伸、和航線夾 $\theta$。飛機飛過你正上方後 $t$，圓錐面掃到你，此時飛機在你前方 $ut$ 處，$\tan\theta = h/(ut)$：
> $$
> h = ut\tan\theta = 2.0(343\ \mathrm{m/s})(24\ \mathrm{s})\tan 30^{\circ} = 9.5 \times 10^{3}\ \mathrm{m} = 9.5\ \mathrm{km}.
> $$

> [!warning] 音爆是圓錐面到達
> 不是飛機在正上方時發出的聲音走了 $24\ \mathrm{s}$；那樣會得到 $h = vt = 8.2\ \mathrm{km}$。

## 加選：海嘯

### EUP 14.83 to 14.86
題目：[[PHY1 HW Ch14 Questions#EUP 14.83 to 14.86|EUP 14.83 to 14.86]]

![EUP Figure 14.38|280](../Attachments/PHY1%20Ch14%20Fig%2014.38.png)

> [!solution] 答案
> 淺水波 $v = \sqrt{gd}$，所以 $v \propto \sqrt{d}$。
> - **83.** b. 接近岸邊時水深 $d$ 變小，速率減小。
> - **84.** a. 淺水波要求水深遠小於波長，所以波長必須和水深相當或更長。
> - **85.** b. $v' = \sqrt{2}(430\ \mathrm{km/h}) = 608\ \mathrm{km/h} \approx 610\ \mathrm{km/h}$。
> - **86.** d. 沒有能量損失，總能量和向岸邊攜帶能量的速率都不變；頻率由波源決定，也不變。波長變短是因為 $v$ 變小、$f$ 不變（$\lambda = v/f$）。

> [!warning] 頻率不變
> 波進入不同深度的水時，改變的是波速和波長，頻率不變。

## 加選：數據題

### EUP 14.82
題目：[[PHY1 HW Ch14 Questions#EUP 14.82|EUP 14.82]]

> [!solution] 答案
> 由 (14.10)，$I = I_{0}10^{\beta/10}$。把飛機當成點波源，由 (14.8) $I = \dfrac{P}{4\pi}\cdot\dfrac{1}{r^{2}}$，所以 $I$ 對 $1/r^{2}$ 作圖是直線，斜率 $P/4\pi$：
>
> | $1/r^{2}$ ($10^{-7}\ \mathrm{m^{-2}}$) | $10.0$ | $6.94$ | $4.44$ | $2.50$ | $1.11$ | $0.625$ |
> | --- | --- | --- | --- | --- | --- | --- |
> | $I$ ($10^{-5}\ \mathrm{W/m^2}$) | $11.7$ | $8.71$ | $4.90$ | $2.63$ | $1.45$ | $0.759$ |
>
> 最小平方擬合的斜率 $1.20 \times 10^{2}\ \mathrm{W}$（截距 $-8 \times 10^{-7}\ \mathrm{W/m^2}$，幾乎為零），所以
> $$
> P = 4\pi(1.20 \times 10^{2}\ \mathrm{W}) = 1.5 \times 10^{3}\ \mathrm{W}.
> $$
>
> ![EUP 14.82 fit|480](../Attachments/PHY1%20Ch14%20Problem%2014.82%20fit.png)
