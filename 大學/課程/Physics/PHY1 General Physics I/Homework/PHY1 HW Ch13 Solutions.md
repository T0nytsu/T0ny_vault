---
course: [PHY1]
semester: "115-1"
chapter: ["13.1", "13.2", "13.3", "13.4", "13.5", "13.6", "13.7"]
tags: [physics, homework, solutions, oscillations]
source:
  - "Own solutions; every number recomputed with Python, symbolic results with sympy"
  - "[[PHY1 Ch13 中文課本]]"
  - "[[PHY1 Ch13 Fig 13.12.png]]"
  - "[[PHY1 Ch13 Fig 13.27.png]]"
  - "[[PHY1 Ch13 Fig 13.28.png]]"
  - "[[PHY1 Ch13 Fig 13.29.png]]"
  - "[[PHY1 Ch13 Fig 13.30.png]]"
  - "[[PHY1 Ch13 Fig 13.32.png]]"
  - "[[PHY1 Ch13 Fig 13.33.png]]"
  - "[[PHY1 Ch13 Fig 13.34.png]]"
  - "[[PHY1 Ch13 Fig 13.38.png]]"
  - "[[PHY1 Ch13 Problem 13.79 fit.png]]"
created: 2026-12-02
questions: "[[PHY1 HW Ch13 Questions]]"
up: "[[PHY1 Index]]"
format: "physics-notes 1.1"
---
> [!note] 符號與公式
> - 式號照課本：$f = 1/T$ (13.1)；$F = -kx$ (13.2)，回復力**正比於位移**才是簡諧運動；$m\,d^{2}x/dt^{2} = -kx$ (13.3)；$T = 2\pi/\omega$ (13.5)、$f = \omega/2\pi$ (13.6)。
> - 質量–彈簧系統 $\omega = \sqrt{k/m}$ (13.7a)、$f = \tfrac{1}{2\pi}\sqrt{k/m}$ (13.7b)、$T = 2\pi\sqrt{m/k}$ (13.7c)，**鉛直放置也一樣**（重力只改變平衡位置）；$x = A\cos(\omega t + \varphi)$ (13.8)；$v_{\max} = \omega A$ (13.9)、$a_{\max} = \omega^{2}A$ (13.10)。
> - 扭擺 $\tau = -\kappa\theta$、$\omega = \sqrt{\kappa/I}$ (13.12)；擺 $\omega = \sqrt{mgL/I}$ (13.13)，**只限小振幅**，$L$ 是支點到重心的距離、$I$ 對支點；單擺 $\omega = \sqrt{g/L}$ (13.14)、$T = 2\pi\sqrt{L/g}$ (13.15)。
> - 能量 $E = \tfrac{1}{2}mv^{2} + \tfrac{1}{2}kx^{2} = \tfrac{1}{2}kA^{2}$，**沒有耗散力時**守恆；扭擺對應 $E = \tfrac{1}{2}I(d\theta/dt)^{2} + \tfrac{1}{2}\kappa\theta^{2}$。
> - 阻尼 $x = Ae^{-bt/2m}\cos(\omega t + \varphi)$ (13.17)；受迫振盪的振幅 (13.19)，$\omega_{0} = \sqrt{k/m}$ 是自然頻率。
> - Ch. 10：表 10.2 的轉動慣量（細桿繞中心 $\tfrac{1}{12}ML^{2}$、圓盤 $\tfrac{1}{2}MR^{2}$、實心球 $\tfrac{2}{5}MR^{2}$、薄球殼 $\tfrac{2}{3}MR^{2}$），平行軸定理 $I = I_{\mathrm{cm}} + Md^{2}$ (10.17)，滾動動能 (10.20)、不打滑 $v = \omega R$ (10.21)。其他：$a = v^{2}/r$ (3.16)、$f_{\mathrm{s}} \leq \mu_{\mathrm{s}}n$ (5.2)、$T^{2} = 4\pi^{2}r^{3}/GM$ (8.4)。
> - 「角頻率」$\omega$ 和轉動的「角速率」$d\theta/dt$ 是不同的量；扭擺的角速率寫成 $d\theta/dt$。
> - $g = 9.8\ \mathrm{m/s^2}$。中間值多留一位有效數字。

## 答案總表

| 題目                                                                  | 答案                                                                                                        |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| [[PHY1 HW Ch13 Questions#EUP 13.12\|EUP 13.12]]                     | $2.27\ \mathrm{ms}$                                                                                       |
| [[PHY1 HW Ch13 Questions#EUP 13.13\|EUP 13.13]]                     | $1.15 \times 10^{-14}\ \mathrm{s}$                                                                        |
| [[PHY1 HW Ch13 Questions#EUP 13.16\|EUP 13.16]]                     | (a) $0.94\ \mathrm{Hz}$；(b) $1.1\ \mathrm{s}$；(c) $1.3\ \mathrm{m/s}$；(d) $1.2\ \mathrm{N}$               |
| [[PHY1 HW Ch13 Questions#EUP 13.19\|EUP 13.19]]                     | (a) $17\ \mathrm{s^{-1}}$；(b) $0.37\ \mathrm{s}$；(c) $78\ \mathrm{m/s^2}$                                 |
| [[PHY1 HW Ch13 Questions#EUP 13.40\|EUP 13.40]]                     | $1.7 \times 10^{3}\ \mathrm{N/m}$                                                                         |
| [[PHY1 HW Ch13 Questions#EUP 13.43\|EUP 13.43]]                     | (a) $\pi\sqrt{m/k}$；(b) $v_{0}\sqrt{m/k}$                                                                 |
| [[PHY1 HW Ch13 Questions#EUP 13.59\|EUP 13.59]]                     | $m\,d^{2}x/dt^{2} = -(k_{1} + k_{2})x$（證明）                                                                |
| [[PHY1 HW Ch13 Questions#EUP 13.21\|EUP 13.21]]                     | $1.17\ \mathrm{s}$                                                                                        |
| [[PHY1 HW Ch13 Questions#EUP 13.22\|EUP 13.22]]                     | $0.200\ \mathrm{N \cdot m/rad}$（薄球殼）                                                                      |
| [[PHY1 HW Ch13 Questions#EUP 13.50\|EUP 13.50]]                     | $R = \sqrt{2\kappa/k}$                                                                                    |
| [[PHY1 HW Ch13 Questions#EUP 13.24\|EUP 13.24]]                     | (a) $12.0\ \mathrm{Hz}$；(b) $75.4\ \mathrm{s^{-1}}$                                                       |
| [[PHY1 HW Ch13 Questions#EUP 13.27\|EUP 13.27]]                     | $1.6\ \mathrm{rad}$（$92^{\circ}$）；$2.3\ \mathrm{rad/s}$                                                   |
| [[PHY1 HW Ch13 Questions#EUP 13.69\|EUP 13.69]]                     | $f = \dfrac{1}{2\pi}\sqrt{\dfrac{2a}{m}}$                                                                 |
| [[PHY1 HW Ch13 Questions#EUP 13.29\|EUP 13.29]]                     | $0.16\ \mathrm{s}$                                                                                        |
| [[PHY1 HW Ch13 Questions#EUP 13.31\|EUP 13.31]]                     | $22\ \mathrm{m/s}$（$78\ \mathrm{km/h}$）                                                                   |
| [[PHY1 HW Ch13 Questions#EUP 13.48\|EUP 13.48]]                     | $0.25\ \mathrm{s}$                                                                                        |
| [[PHY1 HW Ch13 Questions#EUP 13.54\|EUP 13.54]]                     | 增加 $8.5\%$                                                                                                |
| [[PHY1 HW Ch13 Questions#EUP 13.57\|EUP 13.57]]                     | (a) $8.8\ \mathrm{N/m}$；(b) $0.73\ \mathrm{kg}$                                                           |
| [[PHY1 HW Ch13 Questions#EUP 13.74\|EUP 13.74]]                     | $0.32$                                                                                                    |
| [[PHY1 HW Ch13 Questions#EUP 13.46\|EUP 13.46]]                     | (a) $2\pi\sqrt{L/g}$；(b) $2\pi\sqrt{2L/3g}$；(c) $2\pi\sqrt{2L/g}$；(d) 不振盪                                 |
| [[PHY1 HW Ch13 Questions#EUP 13.82\|EUP 13.82]]                     | $3.7\ \mathrm{m/s^2}$                                                                                     |
| [[PHY1 HW Ch13 Questions#EUP 13.56\|EUP 13.56]]                     | $6.0 \times 10^{2}\ \mathrm{N}$，在最低點                                                                      |
| [[PHY1 HW Ch13 Questions#EUP 13.41\|EUP 13.41]]                     | 單擺 $1.877\ \mathrm{s}$，物理擺 $1.880\ \mathrm{s}$；誤差 $0.15\%$                                                |
| [[PHY1 HW Ch13 Questions#EUP 13.68\|EUP 13.68]]                     | $1.6\ \mathrm{s}$                                                                                         |
| [[PHY1 HW Ch13 Questions#EUP 13.77\|EUP 13.77]]                     | 離圓心 $R/\sqrt{2}$；$T_{\min} = 2\pi\sqrt{\sqrt{2}R/g}$                                                      |
| [[PHY1 HW Ch13 Questions#EUP 13.51\|EUP 13.51]]                     | $9.5 \times 10^{2}\ \mathrm{kg}$                                                                          |
| [[PHY1 HW Ch13 Questions#EUP 13.53\|EUP 13.53]]                     | (a) $A$；(b) $A\omega(\cos\omega t\,\hat{\imath} - \sin\omega t\,\hat{\jmath})$；(c) $A\omega$；(d) $\omega$ |
| [[PHY1 HW Ch13 Questions#EUP 13.62 and 13.63\|EUP 13.62 and 13.63]] | 62：證明；63：$\omega = \sqrt{2k/3M}$                                                                          |
| [[PHY1 HW Ch13 Questions#EUP 13.64\|EUP 13.64]]                     | $T = 2\pi/\sqrt{2ga}$                                                                                     |
| [[PHY1 HW Ch13 Questions#EUP 13.76\|EUP 13.76]]                     | (b) $T = 2\pi\sqrt{R_{\mathrm{E}}/g_{0}}$；(c) $84\ \mathrm{min}$，和近地軌道週期相同                                |
| [[PHY1 HW Ch13 Questions#EUP 13.72\|EUP 13.72]]                     | (a) $f_{1} = \tfrac{1}{4}f_{2}$；(b) $a_{1} = \tfrac{1}{4}a_{2}$                                           |
| [[PHY1 HW Ch13 Questions#EUP 13.30\|EUP 13.30]]                     | 共振時的振幅是高 10% 時的 $1.52$ 倍、低 10% 時的 $1.31$ 倍                                                                |
| [[PHY1 HW Ch13 Questions#EUP 13.86 to 13.89\|EUP 13.86 to 13.89]]   | c, a, c, d                                                                                                |
| [[PHY1 HW Ch13 Questions#EUP 13.79\|EUP 13.79]]                     | $U$ 對 $x^{2}$ 作圖；$f = 1.2\ \mathrm{Hz}$                                                                   |

## 老師勾選：週期與頻率

### EUP 13.12
題目：[[PHY1 HW Ch13 Questions#EUP 13.12|EUP 13.12]]

> [!solution] 答案
> 由 (13.1)，
> $$
> T = \frac{1}{f} = \frac{1}{440\ \mathrm{Hz}} = 2.27 \times 10^{-3}\ \mathrm{s} = 2.27\ \mathrm{ms}.
> $$

### EUP 13.13
題目：[[PHY1 HW Ch13 Questions#EUP 13.13|EUP 13.13]]

> [!solution] 答案
> 完成一次振盪的時間就是週期，由 (13.1)，
> $$
> T = \frac{1}{f} = \frac{1}{8.66 \times 10^{13}\ \mathrm{Hz}} = 1.15 \times 10^{-14}\ \mathrm{s}.
> $$

## 老師勾選：質量–彈簧系統

### EUP 13.16
題目：[[PHY1 HW Ch13 Questions#EUP 13.16|EUP 13.16]]

> [!solution] 答案
> $m = 0.160\ \mathrm{kg}$、$k = 5.6\ \mathrm{N/m}$、$A = 0.22\ \mathrm{m}$。由 (13.7a)，
> $$
> \omega = \sqrt{\frac{k}{m}} = \sqrt{\frac{5.6\ \mathrm{N/m}}{0.160\ \mathrm{kg}}} = 5.92\ \mathrm{s^{-1}}.
> $$
> - (a) 由 (13.6)，$f = \dfrac{\omega}{2\pi} = \dfrac{5.92\ \mathrm{s^{-1}}}{2\pi} = 0.94\ \mathrm{Hz}$。
> - (b) $T = 1/f = 1.1\ \mathrm{s}$。
> - (c) 由 (13.9)，$v_{\max} = \omega A = (5.92\ \mathrm{s^{-1}})(0.22\ \mathrm{m}) = 1.3\ \mathrm{m/s}$。
> - (d) 彈力在 $x = \pm A$ 最大：$F_{\max} = kA = (5.6\ \mathrm{N/m})(0.22\ \mathrm{m}) = 1.2\ \mathrm{N}$。

### EUP 13.19
題目：[[PHY1 HW Ch13 Questions#EUP 13.19|EUP 13.19]]

> [!solution] 答案
> - (a) 由 (13.9)，$\omega = \dfrac{v_{\max}}{A} = \dfrac{4.6\ \mathrm{m/s}}{0.27\ \mathrm{m}} = 17\ \mathrm{s^{-1}}$。
> - (b) 由 (13.5)，$T = \dfrac{2\pi}{\omega} = \dfrac{2\pi}{17.0\ \mathrm{s^{-1}}} = 0.37\ \mathrm{s}$。
> - (c) 由 (13.10)，$a_{\max} = \omega^{2}A = \dfrac{v_{\max}^{2}}{A} = \dfrac{(4.6\ \mathrm{m/s})^{2}}{0.27\ \mathrm{m}} = 78\ \mathrm{m/s^2}$。

### EUP 13.40
題目：[[PHY1 HW Ch13 Questions#EUP 13.40|EUP 13.40]]

![EUP Figure 13.27|360](../Attachments/PHY1%20Ch13%20Fig%2013.27.png)

> [!solution] 答案
> 碳原子不動，每個氧原子只接一根彈簧，就是一般的質量–彈簧系統。$m = 16\ \mathrm{u} = 16(1.66 \times 10^{-27}\ \mathrm{kg}) = 2.66 \times 10^{-26}\ \mathrm{kg}$。由 (13.7b) 解出 $k$：
> $$
> k = m(2\pi f)^{2} = (2.66 \times 10^{-26}\ \mathrm{kg})\left[2\pi(4.0 \times 10^{13}\ \mathrm{Hz})\right]^{2} = 1.7 \times 10^{3}\ \mathrm{N/m}.
> $$

> [!warning] 用一個氧原子的質量
> 兩個氧原子各自振盪，不是 $32\ \mathrm{u}$ 接在一根彈簧上。

### EUP 13.43
題目：[[PHY1 HW Ch13 Questions#EUP 13.43|EUP 13.43]]

![EUP Figure 13.28|340](../Attachments/PHY1%20Ch13%20Fig%2013.28.png)

> [!solution] 答案
> 接觸期間質量只受彈力，做 $\omega = \sqrt{k/m}$ 的簡諧運動：從平衡位置以 $v_{0}$ 進入，壓到最大、再回到平衡位置離開，剛好半個週期。
> - (a) 由 (13.7c)，$t = \tfrac{1}{2}T = \pi\sqrt{\dfrac{m}{k}}$。
> - (b) 最大壓縮時動能全部變成位能：$\tfrac{1}{2}mv_{0}^{2} = \tfrac{1}{2}kx_{\max}^{2} \implies x_{\max} = v_{0}\sqrt{\dfrac{m}{k}}$（也就是 (13.9) 的 $A = v_{0}/\omega$）。

> [!warning] 接觸時間和 $v_{0}$ 無關
> 簡諧運動的週期和振幅無關，撞得快只會壓得深。

### EUP 13.59
題目：[[PHY1 HW Ch13 Questions#EUP 13.59|EUP 13.59]]

![EUP Figure 13.32|340](../Attachments/PHY1%20Ch13%20Fig%2013.32.png)

> [!solution] 答案
> 取平衡位置為 $x = 0$、向右為正。質量右移 $x$ 時，左彈簧多伸長 $x$，力的變化 $-k_{1}x$；右彈簧多壓縮 $x$，力的變化 $-k_{2}x$（兩個都向左）。平衡時兩力抵銷，所以淨力
> $$
> m\frac{d^{2}x}{dt^{2}} = -(k_{1} + k_{2})x.
> $$
> 這是 (13.3) 把 $k$ 換成 $k_{1} + k_{2}$，由 (13.7a)，$\omega = \sqrt{(k_{1} + k_{2})/m}$。$\blacksquare$

> [!warning] 兩根彈簧是並聯
> 同一個位移同時改變兩根彈簧的力，等效常數相加；串聯（一根接一根）時才是 $1/k = 1/k_{1} + 1/k_{2}$。

## 老師勾選：擺與扭擺

### EUP 13.21
題目：[[PHY1 HW Ch13 Questions#EUP 13.21|EUP 13.21]]

> [!solution] 答案
> 擺一個週期到達左、右兩側的最大位移各一次，所以滴答的間隔是半個週期。由 (13.15)，
> $$
> \frac{T}{2} = \pi\sqrt{\frac{L}{g}} = \pi\sqrt{\frac{1.35\ \mathrm{m}}{9.8\ \mathrm{m/s^2}}} = 1.17\ \mathrm{s}.
> $$

> [!warning] 半個週期
> 兩側都滴答，間隔是 $T/2$，不是 $T = 2.33\ \mathrm{s}$。

### EUP 13.22
題目：[[PHY1 HW Ch13 Questions#EUP 13.22|EUP 13.22]]

> [!solution] 答案
> 把排球當成薄球殼，$I = \tfrac{2}{3}MR^{2}$（表 10.2），$R = 0.105\ \mathrm{m}$。由 (13.12)，$\kappa = I\omega^{2} = \tfrac{2}{3}MR^{2}(2\pi f)^{2}$：
> $$
> \kappa = \tfrac{2}{3}(0.280\ \mathrm{kg})(0.105\ \mathrm{m})^{2}\left[2\pi(1.57\ \mathrm{Hz})\right]^{2} = 0.200\ \mathrm{N \cdot m/rad}.
> $$

> [!warning] 排球是空心的
> 用實心球的 $\tfrac{2}{5}MR^{2}$ 會得到 $0.120\ \mathrm{N \cdot m/rad}$。

### EUP 13.50
題目：[[PHY1 HW Ch13 Questions#EUP 13.50|EUP 13.50]]

![EUP Figure 13.29|180](../Attachments/PHY1%20Ch13%20Fig%2013.29.png)

> [!solution] 答案
> 鉛直振盪由 (13.7c)，$T_{1} = 2\pi\sqrt{M/k}$；扭轉振盪由 (13.12)、(13.5)，$T_{2} = 2\pi\sqrt{I/\kappa}$，圓盤 $I = \tfrac{1}{2}MR^{2}$。$T_{1} = T_{2}$：
> $$
> \frac{M}{k} = \frac{\tfrac{1}{2}MR^{2}}{\kappa} \implies R = \sqrt{\frac{2\kappa}{k}}.
> $$

## 老師勾選：圓周運動與簡諧運動

### EUP 13.24
題目：[[PHY1 HW Ch13 Questions#EUP 13.24|EUP 13.24]]

> [!solution] 答案
> 從側邊看到的是圓周運動的一個分量，簡諧運動的週期就是轉一圈的時間（13.4 節）。
> - (a) $f = \left(720\ \dfrac{\mathrm{rev}}{\mathrm{min}}\right)\left(\dfrac{1\ \mathrm{min}}{60\ \mathrm{s}}\right) = 12.0\ \mathrm{Hz}$。
> - (b) 由 (13.6)，$\omega = 2\pi f = 2\pi(12.0\ \mathrm{Hz}) = 75.4\ \mathrm{s^{-1}}$。

## 老師勾選：簡諧運動的能量

### EUP 13.27
題目：[[PHY1 HW Ch13 Questions#EUP 13.27|EUP 13.27]]

> [!solution] 答案
> 角位移最大時能量全是位能，通過平衡時全是動能：
> $$
> \begin{aligned}
> E = \tfrac{1}{2}\kappa\theta_{\max}^{2} &\implies \theta_{\max} = \sqrt{\frac{2E}{\kappa}} = \sqrt{\frac{2(4.4\ \mathrm{J})}{3.4\ \mathrm{N \cdot m/rad}}} = 1.6\ \mathrm{rad}\ (92^{\circ}), \\
> E = \tfrac{1}{2}I\left(\frac{d\theta}{dt}\right)_{\max}^{2} &\implies \left(\frac{d\theta}{dt}\right)_{\max} = \sqrt{\frac{2E}{I}} = \sqrt{\frac{2(4.4\ \mathrm{J})}{1.6\ \mathrm{kg \cdot m^2}}} = 2.3\ \mathrm{rad/s}.
> \end{aligned}
> $$

> [!warning] 最大角速率不是 $\omega$
> 角頻率 $\omega = \sqrt{\kappa/I} = 1.46\ \mathrm{s^{-1}}$；最大角速率是 $\omega\theta_{\max}$，類比 (13.9)。

### EUP 13.69
題目：[[PHY1 HW Ch13 Questions#EUP 13.69|EUP 13.69]]

> [!solution] 答案
> 由位能求力：$F = -\dfrac{dU}{dx} = -2ax$，回復力正比於位移（$a > 0$），和 (13.2) 比較，$k = 2a$。由 (13.7a)、(13.7b)，
> $$
> \omega = \sqrt{\frac{2a}{m}}, \qquad f = \frac{1}{2\pi}\sqrt{\frac{2a}{m}}.
> $$

> [!warning] $k$ 是 $2a$
> $U = \tfrac{1}{2}kx^{2}$ 有 $\tfrac{1}{2}$，所以 $k = 2a$，不是 $a$。

## 老師勾選：阻尼與共振

### EUP 13.29
題目：[[PHY1 HW Ch13 Questions#EUP 13.29|EUP 13.29]]

> [!solution] 答案
> 由 (13.17)，振幅是 $Ae^{-(b/2m)t}$。降到一半：
> $$
> e^{-(4.4\ \mathrm{s^{-1}})t} = \tfrac{1}{2} \implies t = \frac{\ln 2}{4.4\ \mathrm{s^{-1}}} = 0.16\ \mathrm{s}.
> $$

### EUP 13.31
題目：[[PHY1 HW Ch13 Questions#EUP 13.31|EUP 13.31]]

> [!solution] 答案
> 以等速 $v$ 行駛，每經過一個凸起就被推一下，驅動頻率 $f_{\mathrm{d}} = v/d$，$d = 48\ \mathrm{m}$。驅動頻率等於自然頻率時共振（13.7 節）：
> $$
> v = f_{0}d = (0.45\ \mathrm{Hz})(48\ \mathrm{m}) = 22\ \mathrm{m/s}\ (78\ \mathrm{km/h}).
> $$

## 加選：質量–彈簧系統

### EUP 13.48
題目：[[PHY1 HW Ch13 Questions#EUP 13.48|EUP 13.48]]

> [!solution] 答案
> 振盪對稱於平衡位置，所以平衡在最高點與最低點的中間：平衡時伸長 $x_{1} = 1.5\ \mathrm{cm}$（振幅也是 $1.5\ \mathrm{cm}$）。平衡時 $kx_{1} = mg$，所以 $m/k = x_{1}/g$。由 (13.7c)，
> $$
> T = 2\pi\sqrt{\frac{m}{k}} = 2\pi\sqrt{\frac{x_{1}}{g}} = 2\pi\sqrt{\frac{0.015\ \mathrm{m}}{9.8\ \mathrm{m/s^2}}} = 0.25\ \mathrm{s}.
> $$

> [!warning] 平衡不是最低點
> 質量從原長處靜止放開，會衝過平衡位置；平衡伸長是 $1.5\ \mathrm{cm}$，不是 $3.0\ \mathrm{cm}$。

### EUP 13.54
題目：[[PHY1 HW Ch13 Questions#EUP 13.54|EUP 13.54]]

> [!solution] 答案
> 由 (13.7b)，$k$ 不變時 $f \propto 1/\sqrt{m}$：
> $$
> \frac{f'}{f} = \sqrt{\frac{m}{0.85m}} = 1.085.
> $$
> 頻率**增加** $8.5\%$。

### EUP 13.57
題目：[[PHY1 HW Ch13 Questions#EUP 13.57|EUP 13.57]]

> [!solution] 答案
> 振盪的質量是受試者 $m$ 加籠子 $m_{\mathrm{c}}$。由 (13.7c) 平方，
> $$
> T^{2} = \frac{4\pi^{2}}{k}(m + m_{\mathrm{c}}) = \frac{4\pi^{2}m_{\mathrm{c}}}{k} + \frac{4\pi^{2}}{k}m.
> $$
> 和校正式逐項比較：
> - (a) $\dfrac{4\pi^{2}}{k} = 4.5\ \mathrm{s^2/kg} \implies k = \dfrac{4\pi^{2}}{4.5\ \mathrm{s^2/kg}} = 8.8\ \mathrm{N/m}$。
> - (b) $\dfrac{4\pi^{2}m_{\mathrm{c}}}{k} = 3.3\ \mathrm{s^2} \implies m_{\mathrm{c}} = \dfrac{3.3\ \mathrm{s^2}}{4.5\ \mathrm{s^2/kg}} = 0.73\ \mathrm{kg}$。

### EUP 13.74
題目：[[PHY1 HW Ch13 Questions#EUP 13.74|EUP 13.74]]

> [!solution] 答案
> 兩木塊一起做簡諧運動，上面木塊（質量 $m$）的加速度只能由靜摩擦提供，由 (5.2)：$ma \leq \mu_{\mathrm{s}}mg$。加速度在端點最大，由 (13.10) $a_{\max} = \omega^{2}A = (2\pi/T)^{2}A$。剛好開始滑時取等號：
> $$
> \mu_{\mathrm{s}} = \frac{\omega^{2}A}{g} = \frac{(2\pi/2.1\ \mathrm{s})^{2}(0.35\ \mathrm{m})}{9.8\ \mathrm{m/s^2}} = 0.32.
> $$

> [!warning] 多餘的數據
> $m$ 消掉了，$600\ \mathrm{g}$ 和 $k$ 用不到（週期已經給了 $\omega$）；開始滑是在端點，不是在平衡位置。

## 加選：擺

### EUP 13.46
題目：[[PHY1 HW Ch13 Questions#EUP 13.46|EUP 13.46]]

> [!solution] 答案
> 在火箭裡看，擺錘靜止時繩子的張力是 $m(g + a)$（向上加速 $a$ 為正），所以回復力矩 $-m(g + a)L\sin\theta$：(13.15) 的 $g$ 換成等效值 $g_{\mathrm{eff}} = g + a$，$T = 2\pi\sqrt{L/g_{\mathrm{eff}}}$。
> - (a) $g_{\mathrm{eff}} = g$：$T = 2\pi\sqrt{L/g}$。
> - (b) $g_{\mathrm{eff}} = \tfrac{3}{2}g$：$T = 2\pi\sqrt{2L/3g}$。
> - (c) $g_{\mathrm{eff}} = \tfrac{1}{2}g$：$T = 2\pi\sqrt{2L/g}$。
> - (d) $g_{\mathrm{eff}} = 0$：沒有回復力矩，擺不振盪（$T \to \infty$）。

### EUP 13.82
題目：[[PHY1 HW Ch13 Questions#EUP 13.82|EUP 13.82]]

> [!solution] 答案
> 跑道上水平加速 $a$，在飛機裡看等效重力是 $\vec{g} - \vec{a}$，大小 $g_{\mathrm{eff}} = \sqrt{g^{2} + a^{2}}$。由 (13.15)，$T \propto 1/\sqrt{g_{\mathrm{eff}}}$，而週期反比於每分鐘的週期數：
> $$
> \frac{g_{\mathrm{eff}}}{g} = \left(\frac{T_{0}}{T}\right)^{2} = \left(\frac{93}{90}\right)^{2} \implies a = g\sqrt{\left(\frac{93}{90}\right)^{4} - 1} = 3.7\ \mathrm{m/s^2}.
> $$

> [!warning] 水平加速不是 $g + a$
> 加速度和重力垂直，等效重力要用向量相加。

### EUP 13.56
題目：[[PHY1 HW Ch13 Questions#EUP 13.56|EUP 13.56]]

![EUP Figure 13.12|420](../Attachments/PHY1%20Ch13%20Fig%2013.12.png)

> [!solution] 答案
> $L = 25\ \mathrm{m}$，起點離固定點正下方的水平距離 $4.0\ \mathrm{m}$：$\cos\theta_{0} = \sqrt{L^{2} - (4.0\ \mathrm{m})^{2}}/L = 0.9871$。由能量守恆，擺過角度 $\theta$ 時 $v^{2} = 2gL(\cos\theta - \cos\theta_{0})$；徑向由 (3.16)，$T - mg\cos\theta = mv^{2}/L$：
> $$
> T = mg(3\cos\theta - 2\cos\theta_{0}).
> $$
> 最大在最低點 $\theta = 0$：
> $$
> T_{\max} = mg(3 - 2\cos\theta_{0}) = (60\ \mathrm{kg})(9.8\ \mathrm{m/s^2})(3 - 2 \times 0.9871) = 6.0 \times 10^{2}\ \mathrm{N}.
> $$
> 只比體重 $588\ \mathrm{N}$ 大約 $2.6\%$，因為擺幅只有 $9.2^{\circ}$。

## 加選：物理擺

### EUP 13.41
題目：[[PHY1 HW Ch13 Questions#EUP 13.41|EUP 13.41]]

> [!solution] 答案
> 支點到球心 $L = 80.0\ \mathrm{cm} + 7.50\ \mathrm{cm} = 0.875\ \mathrm{m}$，$R = 0.0750\ \mathrm{m}$。單擺由 (13.15)：
> $$
> T_{\mathrm{s}} = 2\pi\sqrt{\frac{L}{g}} = 2\pi\sqrt{\frac{0.875\ \mathrm{m}}{9.8\ \mathrm{m/s^2}}} = 1.877\ \mathrm{s}.
> $$
> 物理擺：由 (10.17)，$I = \tfrac{2}{5}MR^{2} + ML^{2}$；由 (13.13)、(13.5)，
> $$
> \begin{aligned}
> T_{\mathrm{p}} &= 2\pi\sqrt{\frac{I}{MgL}} = 2\pi\sqrt{\frac{L^{2} + \tfrac{2}{5}R^{2}}{gL}} \\
> &= 2\pi\sqrt{\frac{(0.875\ \mathrm{m})^{2} + \tfrac{2}{5}(0.0750\ \mathrm{m})^{2}}{(9.8\ \mathrm{m/s^2})(0.875\ \mathrm{m})}} = 1.880\ \mathrm{s}.
> \end{aligned}
> $$
> 單擺近似偏小 $(T_{\mathrm{p}} - T_{\mathrm{s}})/T_{\mathrm{p}} = 0.15\%$。

> [!warning] $L$ 量到球心
> 繩長 $80.0\ \mathrm{cm}$ 要加上半徑；誤差只來自球繞自己質心的 $\tfrac{2}{5}MR^{2}$。

### EUP 13.68
題目：[[PHY1 HW Ch13 Questions#EUP 13.68|EUP 13.68]]

> [!solution] 答案
> 支點在 $30\ \mathrm{cm}$ 刻度、重心在 $50\ \mathrm{cm}$ 刻度，$L = 0.20\ \mathrm{m}$。由 (10.17)，
> $$
> I = \tfrac{1}{12}M(1.00\ \mathrm{m})^{2} + M(0.20\ \mathrm{m})^{2} = (0.1233\ \mathrm{m^2})M.
> $$
> 由 (13.13)、(13.5)，
> $$
> T = 2\pi\sqrt{\frac{I}{MgL}} = 2\pi\sqrt{\frac{0.1233\ \mathrm{m^2}}{(9.8\ \mathrm{m/s^2})(0.20\ \mathrm{m})}} = 1.6\ \mathrm{s}.
> $$

### EUP 13.77
題目：[[PHY1 HW Ch13 Questions#EUP 13.77|EUP 13.77]]

![EUP Figure 13.34|240](../Attachments/PHY1%20Ch13%20Fig%2013.34.png)

> [!solution] 答案
> 支點離圓心 $h$（$0 < h \leq R$）。由 (10.17)，$I = \tfrac{1}{2}MR^{2} + Mh^{2}$，支點到重心 $L = h$；由 (13.13)、(13.5)，
> $$
> T = 2\pi\sqrt{\frac{\tfrac{1}{2}R^{2} + h^{2}}{gh}} = 2\pi\sqrt{\frac{1}{g}\left(\frac{R^{2}}{2h} + h\right)}.
> $$
> 括號最小時 $T$ 最小：$\dfrac{d}{dh}\left(\dfrac{R^{2}}{2h} + h\right) = -\dfrac{R^{2}}{2h^{2}} + 1 = 0 \implies h = \dfrac{R}{\sqrt{2}} = 0.707R$。代回，
> $$
> T_{\min} = 2\pi\sqrt{\frac{\sqrt{2}R}{g}}.
> $$

> [!warning] 兩個效應互相拉扯
> 支點靠近圓心時 $mgL$ 很小，靠近邊緣時 $I$ 很大，週期都變長。

## 加選：扭擺

### EUP 13.51
題目：[[PHY1 HW Ch13 Questions#EUP 13.51|EUP 13.51]]

![EUP Figure 13.30|360](../Attachments/PHY1%20Ch13%20Fig%2013.30.png)

> [!solution] 答案
> 樑長 $\ell$、質量 $M$，繞中點轉：$I_{0} = \tfrac{1}{12}M\ell^{2}$；兩個工人 $m = 83\ \mathrm{kg}$ 在兩端：$I = I_{0} + 2m(\ell/2)^{2} = \tfrac{1}{12}M\ell^{2} + \tfrac{1}{2}m\ell^{2}$。$\kappa$ 不變，由 (13.12) $f \propto 1/\sqrt{I}$，$f = 0.810f_{0}$：
> $$
> \frac{I}{I_{0}} = \left(\frac{f_{0}}{f}\right)^{2} = \frac{1}{(0.810)^{2}} = 1.524 = 1 + \frac{6m}{M},
> $$
> $$
> M = \frac{6m}{0.524} = \frac{6(83\ \mathrm{kg})}{0.524} = 9.5 \times 10^{2}\ \mathrm{kg}.
> $$

> [!warning] 減少 19.0%
> $f = (1 - 0.190)f_{0}$，不是 $f_{0}/1.19$；樑長 $\ell$ 會消掉。

## 加選：圓周運動與簡諧運動

### EUP 13.53
題目：[[PHY1 HW Ch13 Questions#EUP 13.53|EUP 13.53]]

> [!solution] 答案
> - (a) $\lvert \vec{r} \rvert = \sqrt{A^{2}\sin^{2}\omega t + A^{2}\cos^{2}\omega t} = A$，不隨時間變，路徑是半徑 $A$ 的圓。
> - (b) $\vec{v} = \dfrac{d\vec{r}}{dt} = A\omega\cos\omega t\,\hat{\imath} - A\omega\sin\omega t\,\hat{\jmath}$。
> - (c) $\lvert \vec{v} \rvert = A\omega\sqrt{\cos^{2}\omega t + \sin^{2}\omega t} = A\omega$，不變。
> - (d) 由 (10.3)，角速率 $= \lvert \vec{v} \rvert/A = \omega$（$t = 0$ 在 $(0, A)$、向 $+x$ 走，所以是順時針）。

## 加選：由能量或力認出簡諧運動

### EUP 13.62 and 13.63
題目：[[PHY1 HW Ch13 Questions#EUP 13.62 and 13.63|EUP 13.62 and 13.63]]

![EUP Figure 13.33|300](../Attachments/PHY1%20Ch13%20Fig%2013.33.png)

> [!solution] 答案
> **62.** $E$ 不變，$dE/dt = 0$；用 $v = dx/dt$，
> $$
> \frac{dE}{dt} = mv\frac{dv}{dt} + kx\frac{dx}{dt} = v\left(m\frac{d^{2}x}{dt^{2}} + kx\right) = 0.
> $$
> $v$ 不恆為零，所以 $m\,d^{2}x/dt^{2} = -kx$，即 (13.3)。$\blacksquare$
>
> **63.** 軸心位移 $x$、速率 $v$；不打滑由 (10.21) 轉動的角速率是 $v/R$，由 (10.20)，
> $$
> E = \tfrac{1}{2}Mv^{2} + \tfrac{1}{2}\left(\tfrac{1}{2}MR^{2}\right)\left(\frac{v}{R}\right)^{2} + \tfrac{1}{2}kx^{2} = \tfrac{3}{4}Mv^{2} + \tfrac{1}{2}kx^{2}.
> $$
> 同 62 微分得 $\tfrac{3}{2}M\dfrac{d^{2}x}{dt^{2}} = -kx$，即 (13.3) 的 $m$ 換成 $\tfrac{3}{2}M$：
> $$
> \omega = \sqrt{\frac{2k}{3M}}.
> $$

> [!warning] 力學能守恆
> 不打滑時接觸點不滑動，靜摩擦不作功，所以能量式成立。

### EUP 13.64
題目：[[PHY1 HW Ch13 Questions#EUP 13.64|EUP 13.64]]

> [!solution] 答案
> 位能 $U = mgy = mgax^{2}$，和 $\tfrac{1}{2}kx^{2}$ 比較，等效 $k = 2mga$。小振幅時軌道幾乎水平，動能 $\approx \tfrac{1}{2}m(dx/dt)^{2}$，能量式和質量–彈簧系統相同（Problem 62）。由 (13.7a)、(13.5)，
> $$
> \omega = \sqrt{\frac{2mga}{m}} = \sqrt{2ga}, \qquad T = \frac{2\pi}{\sqrt{2ga}}.
> $$

> [!warning] 只限小振幅
> 振幅大時速度的鉛直分量不可忽略，運動不再是簡諧運動。

### EUP 13.76
題目：[[PHY1 HW Ch13 Questions#EUP 13.76|EUP 13.76]]

> [!solution] 答案
> 沿洞取座標 $x$，原點在地心（另一側 $x < 0$）。
> - (a) $F = -mg_{0}\dfrac{x}{R_{\mathrm{E}}}$，所以 $m\dfrac{d^{2}x}{dt^{2}} = -\dfrac{mg_{0}}{R_{\mathrm{E}}}x$，是 (13.3) 的形式，$k = mg_{0}/R_{\mathrm{E}}$。
> - (b) 由 (13.7a)、(13.5)，$\omega = \sqrt{g_{0}/R_{\mathrm{E}}}$，$T = 2\pi\sqrt{R_{\mathrm{E}}/g_{0}}$。
> - (c) $T = 2\pi\sqrt{\dfrac{6.37 \times 10^{6}\ \mathrm{m}}{9.8\ \mathrm{m/s^2}}} = 5.07 \times 10^{3}\ \mathrm{s} = 84\ \mathrm{min}$。近地軌道 $r = R_{\mathrm{E}}$，由 (8.4) 和 $GM_{\mathrm{E}} = g_{0}R_{\mathrm{E}}^{2}$，$T = 2\pi\sqrt{R_{\mathrm{E}}^{3}/GM_{\mathrm{E}}} = 2\pi\sqrt{R_{\mathrm{E}}/g_{0}}$，**完全相同**（洞中的運動就是軌道運動的一個分量，13.4 節）。

## 加選：簡諧運動的能量

### EUP 13.72
題目：[[PHY1 HW Ch13 Questions#EUP 13.72|EUP 13.72]]

> [!solution] 答案
> $E = \tfrac{1}{2}kA^{2}$ 相同，所以 $k \propto 1/A^{2}$：$k_{1}/k_{2} = (A_{2}/A_{1})^{2} = \tfrac{1}{16}$。
> - (a) 由 (13.7b)，$m$ 相同時 $f \propto \sqrt{k}$：$f_{1}/f_{2} = \tfrac{1}{4}$。
> - (b) 由 (13.10)，$a_{\max} = \omega^{2}A = kA/m$：$a_{1}/a_{2} = \tfrac{1}{16} \times 4 = \tfrac{1}{4}$。

## 加選：共振

### EUP 13.30
題目：[[PHY1 HW Ch13 Questions#EUP 13.30|EUP 13.30]]

> [!solution] 答案
> 令 $x = \omega_{\mathrm{d}}/\omega_{0}$；$b/m = \omega_{0}/5$ 代入 (13.19)：
> $$
> A = \frac{F_{\mathrm{d}}}{m\omega_{0}^{2}D}, \qquad D = \sqrt{(x^{2} - 1)^{2} + \frac{x^{2}}{25}}.
> $$
> $D(1) = 0.200$，$D(1.1) = \sqrt{(0.21)^{2} + 1.21/25} = 0.304$，$D(0.9) = \sqrt{(0.19)^{2} + 0.81/25} = 0.262$。$A \propto 1/D$：
> $$
> \frac{A(\omega_{0})}{A(1.1\omega_{0})} = \frac{0.304}{0.200} = 1.52, \qquad \frac{A(\omega_{0})}{A(0.9\omega_{0})} = \frac{0.262}{0.200} = 1.31.
> $$
> 以 $\omega_{0}$ 驅動的振幅是高 10% 時的 1.52 倍、低 10% 時的 1.31 倍。

> [!warning] 高低不對稱
> 共振曲線在 $\omega_{0}$ 兩側不對稱，阻尼項 $b^{2}\omega_{\mathrm{d}}^{2}/m^{2}$ 也隨 $\omega_{\mathrm{d}}$ 變。

## 加選：身體質量測量裝置

### EUP 13.86 to 13.89
題目：[[PHY1 HW Ch13 Questions#EUP 13.86 to 13.89|EUP 13.86 to 13.89]]

![EUP Figure 13.38|300](../Attachments/PHY1%20Ch13%20Fig%2013.38.png)

> [!solution] 答案
> 振盪的質量是太空人加椅子，$m_{\mathrm{t}} = 80\ \mathrm{kg}$，$T = 6.0\ \mathrm{s}/3 = 2.0\ \mathrm{s}$；由 (13.7c)，$T \propto \sqrt{m_{\mathrm{t}}}$。
> - **86.** c. $m_{\mathrm{t}}$ 從 $80\ \mathrm{kg}$ 變成 $110\ \mathrm{kg}$，時間乘上 $\sqrt{110/80} = 1.17$，長 $17\%$。
> - **87.** a. 週期只由 $m$、$k$ 決定；重力只改變平衡位置（13.3 節）。
> - **88.** c. $T = 2\pi\sqrt{m_{\mathrm{t}}/k}$，$dT/dt \propto (dm_{\mathrm{t}}/dt)/\sqrt{m_{\mathrm{t}}}$，$m_{\mathrm{t}}$ 越小減得越快。
> - **89.** d. $k = \dfrac{4\pi^{2}m_{\mathrm{t}}}{T^{2}} = \dfrac{4\pi^{2}(80\ \mathrm{kg})}{(2.0\ \mathrm{s})^{2}} = 80\pi^{2}\ \mathrm{N/m}$。

> [!warning] 要加椅子的質量
> 振盪的是 $60\ \mathrm{kg} + 20\ \mathrm{kg}$；只用太空人的質量，89 會算成 $60\pi^{2}\ \mathrm{N/m}$。

## 加選：數據題

### EUP 13.79
題目：[[PHY1 HW Ch13 Questions#EUP 13.79|EUP 13.79]]

> [!solution] 答案
> 小偏折時樑像彈簧，$U = \tfrac{1}{2}kx^{2}$，所以 $U$ 對 $x^{2}$ 作圖是直線，斜率 $k/2$：
>
> | $x^{2}$ ($\mathrm{cm^2}$) | $20.6$ | $12.2$ | $6.86$ | $1.49$ | $0.201$ | $0$ | $0.533$ | $1.66$ | $4.54$ | $11.5$ | $22.1$ |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | $U$ ($\mathrm{J}$) | $164$ | $141$ | $71.9$ | $9.15$ | $0.162$ | $0$ | $4.13$ | $16.3$ | $34.0$ | $115$ | $225$ |
>
> 最小平方擬合（$x^{2}$ 換成 $\mathrm{m^2}$）的斜率 $9.52 \times 10^{4}\ \mathrm{J/m^2}$，所以 $k = 1.90 \times 10^{5}\ \mathrm{N/m}$。由 (13.7b)，
> $$
> f = \frac{1}{2\pi}\sqrt{\frac{k}{m}} = \frac{1}{2\pi}\sqrt{\frac{1.90 \times 10^{5}\ \mathrm{N/m}}{3320\ \mathrm{kg}}} = 1.2\ \mathrm{Hz}.
> $$
>
> ![EUP 13.79 fit|480](../Attachments/PHY1%20Ch13%20Problem%2013.79%20fit.png)
