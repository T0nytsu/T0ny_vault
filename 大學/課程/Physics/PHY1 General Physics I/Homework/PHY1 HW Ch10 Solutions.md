---
course: [PHY1]
semester: "115-1"
chapter: ["10.1", "10.2", "10.3", "10.4", "10.5"]
tags: [physics, homework, solutions, rotation]
source:
  - "Own solutions; every number recomputed with Python, symbolic results with sympy"
  - "[[PHY1 Ch10 中文課本]]"
  - "[[PHY1 Ch10 Fig 10.26.png]]"
  - "[[PHY1 Ch10 Fig 10.27.png]]"
  - "[[PHY1 Ch10 Fig 10.28.png]]"
  - "[[PHY1 Ch10 Fig 10.29.png]]"
  - "[[PHY1 Ch10 Fig 10.30.png]]"
  - "[[PHY1 Ch10 Fig 10.32.png]]"
  - "[[PHY1 Ch10 Fig 10.33.png]]"
  - "[[PHY1 Ch10 Problem 10.79 fit.png]]"
created: 2026-12-02
questions: "[[PHY1 HW Ch10 Questions]]"
up: "[[PHY1 Index]]"
format: "physics-notes 1.1"
---
> [!note] 符號與公式
> - 式號照課本：$\bar{\omega} = \Delta\theta/\Delta t$ (10.1)；$v = \omega r$ (10.3)，**$\omega$ 只限 $\mathrm{rad/s}$**；$\alpha = d\omega/dt$ (10.4)，平均角加速度 $\Delta\omega/\Delta t$；$a_{\mathrm{t}} = r\alpha$ (10.5)，$a_{\mathrm{r}} = \omega^{2}r$。
> - 等角加速度，**只限 $\alpha$ 為常數**：$\bar{\omega} = \tfrac{1}{2}(\omega_{0} + \omega)$ (10.6)，$\omega = \omega_{0} + \alpha t$ (10.7)，$\theta = \theta_{0} + \omega_{0}t + \tfrac{1}{2}\alpha t^{2}$ (10.8)，$\omega^{2} = \omega_{0}^{2} + 2\alpha(\theta - \theta_{0})$ (10.9)。
> - 力矩 $\tau = rF\sin\theta$ (10.10)，$\theta$ 是 $\vec{r}$ 與 $\vec{F}$ 的夾角；$\tau = I\alpha$ (10.11)，**$\tau$ 是淨外力矩，$\tau$ 與 $I$ 對同一轉軸**。
> - 轉動慣量 $I = \sum m_{i}r_{i}^{2}$ (10.12)、$I = \int r^{2}\,dm$ (10.13)，$r$ 是到**轉軸**的距離。細桿繞中點 $\tfrac{1}{12}ML^{2}$ (10.14)，細環或空心圓柱 $MR^{2}$ (10.15)，圓盤或實心圓柱 $\tfrac{1}{2}MR^{2}$ (10.16)；表 10.2：實心球 $\tfrac{2}{5}MR^{2}$，球殼 $\tfrac{2}{3}MR^{2}$。平行軸定理 $I = I_{\mathrm{cm}} + Md^{2}$ (10.17)，**兩軸平行、其中一條通過質心**。
> - 轉動動能 $K_{\mathrm{rot}} = \tfrac{1}{2}I\omega^{2}$ (10.18)；$W = \int \tau\,d\theta = \Delta K_{\mathrm{rot}}$ (10.19)，力矩恆定時 $W = \tau\,\Delta\theta$。
> - 滾動：$K_{\mathrm{total}} = \tfrac{1}{2}Mv^{2} + \tfrac{1}{2}I_{\mathrm{cm}}\omega^{2}$ (10.20)，$v = \omega R$ (10.21)，**只限不打滑**；不打滑時摩擦力不作功，力學能守恆 $K + U = K_{0} + U_{0}$ (7.6)。
> - $1\ \mathrm{rev} = 2\pi\ \mathrm{rad}$，$1\ \mathrm{rpm} = \dfrac{2\pi}{60}\ \mathrm{rad/s}$。$g = 9.8\ \mathrm{m/s^2}$。中間值多留一位有效數字。

## 答案總表

| 題目 | 答案 |
| --- | --- |
| [[PHY1 HW Ch10 Questions#EUP 10.15\|EUP 10.15]] | (a) $0.068\ \mathrm{rpm/s}$；(b) $7.1 \times 10^{-3}\ \mathrm{rad/s^2}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.17\|EUP 10.17]] | (a) $0.17\ \mathrm{rev}$；(b) $0.077\ \mathrm{rad/s}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.19\|EUP 10.19]] | 輪圈 $3 \times 10^{2}\ \mathrm{N \cdot m}$，碟煞 $4 \times 10^{2}\ \mathrm{N \cdot m}$；碟煞較大，約 $1.3$ 倍 |
| [[PHY1 HW Ch10 Questions#EUP 10.21\|EUP 10.21]] | $0.056\ \mathrm{N \cdot m}$，順時針 |
| [[PHY1 HW Ch10 Questions#EUP 10.23\|EUP 10.23]] | (a) $2mL^{2}$；(b) $mL^{2}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.50\|EUP 10.50]] | (a) $\tfrac{2}{3}mL^{2}$；(b) $\tfrac{2}{3}mL^{2}$；(c) $\tfrac{4}{3}mL^{2}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.51\|EUP 10.51]] | $\tfrac{5}{8}MR^{2}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.25\|EUP 10.25]] | (a) $6.6 \times 10^{-4}\ \mathrm{kg \cdot m^2}$；(b) $2.1 \times 10^{-3}\ \mathrm{N \cdot m}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.28\|EUP 10.28]] | (a) $1.0 \times 10^{-3}\ \mathrm{kg \cdot m^2}$；(b) $0.72\ \mathrm{N \cdot m}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.30\|EUP 10.30]] | (a) $4.0 \times 10^{2}\ \mathrm{J}$；(b) $1.1 \times 10^{2}\ \mathrm{W}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.32\|EUP 10.32]] | $1.1 \times 10^{-3}$（約 $0.11\%$） |
| [[PHY1 HW Ch10 Questions#EUP 10.34\|EUP 10.34]] | (a) $66\ \mathrm{J}$；(b) $26\ \mathrm{J}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.61\|EUP 10.61]] | $v = \sqrt{\tfrac{6}{5}gd\sin\theta}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.62\|EUP 10.62]] | $0.53\ \mathrm{m}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.47\|EUP 10.47]] | (a) $1.7 \times 10^{2}\ \mathrm{rad/s^2}$；(b) $2.9\ \mathrm{m/s^2}$；(c) $1.5 \times 10^{2}\ \mathrm{rev}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.26\|EUP 10.26]] | (a) $38\ \mathrm{kg}$；(b) 質量放得較靠近轉軸 |
| [[PHY1 HW Ch10 Questions#EUP 10.38\|EUP 10.38]] | 離中點 $\tfrac{1}{6}L$（離一端 $\tfrac{1}{3}L$） |
| [[PHY1 HW Ch10 Questions#EUP 10.65\|EUP 10.65]] | $\tfrac{253}{512}MR^{2} \approx 0.494MR^{2}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.69\|EUP 10.69]] | (a) $\tfrac{2}{3}\pi\rho_{0}wR^{2}$；(b) $\tfrac{3}{5}MR^{2}$，介於圓盤與圓環之間 |
| [[PHY1 HW Ch10 Questions#EUP 10.29\|EUP 10.29]] | $1.2 \times 10^{3}\ \mathrm{s}$（約 $20\ \mathrm{min}$） |
| [[PHY1 HW Ch10 Questions#EUP 10.55\|EUP 10.55]] | $3.0 \times 10^{4}\ \mathrm{s}$（約 $8.4\ \mathrm{h}$）；$2.5 \times 10^{3}\ \mathrm{rev}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.66\|EUP 10.66]] | (a) $96\ \mathrm{N}$；(b) $38\ \mathrm{kg}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.57\|EUP 10.57]] | $\mu_{\mathrm{k}} = 0.32$ |
| [[PHY1 HW Ch10 Questions#EUP 10.59\|EUP 10.59]] | $1.9\ \mathrm{rad/s}$（$18\ \mathrm{rpm}$） |
| [[PHY1 HW Ch10 Questions#EUP 10.60\|EUP 10.60]] | $12\ \mathrm{rad/s}$（$1.2 \times 10^{2}\ \mathrm{rpm}$） |
| [[PHY1 HW Ch10 Questions#EUP 10.36\|EUP 10.36]] | 空心 |
| [[PHY1 HW Ch10 Questions#EUP 10.43\|EUP 10.43]] | (a) $11.9\ \mathrm{m/s}$；(b) 介於兩者之間（$I = 0.74MR^{2}$） |
| [[PHY1 HW Ch10 Questions#EUP 10.44\|EUP 10.44]] | 木盤 $8.4\ \mathrm{kg}$，輪緣 $6.3\ \mathrm{kg}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.64\|EUP 10.64]] | $\tfrac{5}{7}h$ |
| [[PHY1 HW Ch10 Questions#EUP 10.68\|EUP 10.68]] | $2.7R$ |
| [[PHY1 HW Ch10 Questions#EUP 10.79\|EUP 10.79]] | $t^{2}$ 對 $MR^{2}$ 作圖；$k = 0.400$、$0.667$；$I_{0} = 4.9 \times 10^{-5}\ \mathrm{kg \cdot m^2}$ |
| [[PHY1 HW Ch10 Questions#EUP 10.80 to 10.84\|EUP 10.80 to 10.84]] | a, a, b, b, c |

## 老師勾選：角速度與等角加速度

### EUP 10.15
題目：[[PHY1 HW Ch10 Questions#EUP 10.15|EUP 10.15]]

> [!solution] 答案
> 平均角加速度是 $\Delta\omega/\Delta t$，$\Delta t = 71\ \mathrm{min} = 4260\ \mathrm{s}$：
> $$
> \begin{aligned}
> \bar{\alpha} &= \frac{480\ \mathrm{rpm} - 190\ \mathrm{rpm}}{4260\ \mathrm{s}} = 0.068\ \mathrm{rpm/s} \\
> &= (0.0681\ \mathrm{rpm/s})\left(\frac{2\pi\ \mathrm{rad/s}}{60\ \mathrm{rpm}}\right) = 7.1 \times 10^{-3}\ \mathrm{rad/s^2}.
> \end{aligned}
> $$

> [!warning] 正負號
> 實際的 CD 從內圈播到外圈，轉速由快變慢；若題目是由 $480\ \mathrm{rpm}$ 降到 $190\ \mathrm{rpm}$，角加速度為負，大小相同。

### EUP 10.17
題目：[[PHY1 HW Ch10 Questions#EUP 10.17|EUP 10.17]]

> [!solution] 答案
> 由靜止，$\omega_{0} = 0$。
>
> **(a)** 由 (10.8)，
> $$
> \Delta\theta = \tfrac{1}{2}\alpha t^{2} = \tfrac{1}{2}(0.011\ \mathrm{rad/s^2})(14\ \mathrm{s})^{2} = 1.08\ \mathrm{rad} = 0.17\ \mathrm{rev}.
> $$
> **(b)** 由 (10.1)，$\bar{\omega} = \dfrac{\Delta\theta}{\Delta t} = \dfrac{1.08\ \mathrm{rad}}{14\ \mathrm{s}} = 0.077\ \mathrm{rad/s}$。

## 老師勾選：力矩

### EUP 10.19
題目：[[PHY1 HW Ch10 Questions#EUP 10.19|EUP 10.19]]

> [!solution] 答案
> 煞車的摩擦力沿切線，垂直於半徑，由 (10.10) $\tau = rF$，$r$ 是直徑的一半：
> - 輪圈煞車：$\tau = (0.30\ \mathrm{m})(1\ \mathrm{kN}) = 3 \times 10^{2}\ \mathrm{N \cdot m}$。
> - 碟煞：$\tau = (0.10\ \mathrm{m})(4\ \mathrm{kN}) = 4 \times 10^{2}\ \mathrm{N \cdot m}$。
>
> 碟煞的力矩較大，約 $\tfrac{4}{3} \approx 1.3$ 倍。

### EUP 10.21
題目：[[PHY1 HW Ch10 Questions#EUP 10.21|EUP 10.21]]

> [!solution] 答案
> 整點過 10 分，分針指向 2，與鉛直向上夾 $60^{\circ}$；$\vec{r}$ 沿分針，重力向下，夾角 $\theta = 180^{\circ} - 60^{\circ} = 120^{\circ}$。由 (10.10)，
> $$
> \tau = rmg\sin\theta = (0.22\ \mathrm{m})(0.030\ \mathrm{kg})(9.8\ \mathrm{m/s^2})\sin 120^{\circ} = 0.056\ \mathrm{N \cdot m},
> $$
> 順時針（把分針往下拉）。

## 老師勾選：轉動慣量

### EUP 10.23
題目：[[PHY1 HW Ch10 Questions#EUP 10.23|EUP 10.23]]

> [!solution] 答案
> 由 (10.12)，$r$ 是每個質量到轉軸的距離：
> - (a) 兩個質量在轉軸上（$r = 0$），另兩個離軸 $L$：$I = 2mL^{2}$。
> - (b) 四個質量都離軸 $\tfrac{1}{2}L$：$I = 4m\left(\tfrac{1}{2}L\right)^{2} = mL^{2}$。

### EUP 10.50
題目：[[PHY1 HW Ch10 Questions#EUP 10.50|EUP 10.50]]

![EUP Figure 10.27|300](../Attachments/PHY1%20Ch10%20Fig%2010.27.png)

> [!solution] 答案
> 圖 10.27：(a) 轉軸在框的平面上，通過中心、平行於兩邊；(b) 轉軸沿對角線；(c) 轉軸通過中心、垂直於框的平面。
>
> **(a)** 平行於轉軸的兩根，每一點都離軸 $\tfrac{1}{2}L$；垂直於轉軸的兩根繞自己的中點轉 (10.14)：
> $$
> I_{\mathrm{a}} = 2m\left(\tfrac{1}{2}L\right)^{2} + 2\left(\tfrac{1}{12}mL^{2}\right) = \tfrac{2}{3}mL^{2}.
> $$
> **(b)** 每根桿都有一端在對角線上、與對角線夾 $45^{\circ}$，離那一端 $s$ 的點到轉軸的距離是 $s\sin 45^{\circ}$。由 (10.13)，
> $$
> I_{\mathrm{b}} = 4\int_{0}^{L}(s\sin 45^{\circ})^{2}\,\frac{m}{L}\,ds = 4\cdot\frac{m}{L}\cdot\frac{1}{2}\cdot\frac{L^{3}}{3} = \tfrac{2}{3}mL^{2}.
> $$
> **(c)** 每根桿的中點離轉軸 $\tfrac{1}{2}L$，由 (10.14) 與 (10.17)：
> $$
> I_{\mathrm{c}} = 4\left[\tfrac{1}{12}mL^{2} + m\left(\tfrac{1}{2}L\right)^{2}\right] = \tfrac{4}{3}mL^{2}.
> $$

### EUP 10.51
題目：[[PHY1 HW Ch10 Questions#EUP 10.51|EUP 10.51]]

> [!solution] 答案
> 照 Example 10.7 分成圓環。面密度 $\sigma = \dfrac{M}{\pi\left(R^{2} - \tfrac{1}{4}R^{2}\right)} = \dfrac{4M}{3\pi R^{2}}$，半徑 $r$、寬 $dr$ 的環 $dm = \sigma\,2\pi r\,dr$。由 (10.13)，
> $$
> \begin{aligned}
> I &= \int_{R/2}^{R} r^{2}\,\frac{4M}{3\pi R^{2}}\,2\pi r\,dr = \frac{8M}{3R^{2}}\,\frac{r^{4}}{4}\bigg|_{R/2}^{R} \\
> &= \frac{2M}{3R^{2}}\left(R^{4} - \frac{R^{4}}{16}\right) = \frac{5}{8}MR^{2}.
> \end{aligned}
> $$

## 老師勾選：轉動版牛頓第二定律

### EUP 10.25
題目：[[PHY1 HW Ch10 Questions#EUP 10.25|EUP 10.25]]

> [!solution] 答案
> **(a)** 圓柱壁是細環 (10.15)，兩端蓋是圓盤 (10.16)，半徑都是 $R = 0.073\ \mathrm{m}$：
> $$
> \begin{aligned}
> I &= M_{\mathrm{c}}R^{2} + 2\left(\tfrac{1}{2}m_{\mathrm{e}}R^{2}\right) = (M_{\mathrm{c}} + m_{\mathrm{e}})R^{2} \\
> &= (0.100\ \mathrm{kg} + 0.024\ \mathrm{kg})(0.073\ \mathrm{m})^{2} = 6.6 \times 10^{-4}\ \mathrm{kg \cdot m^2}.
> \end{aligned}
> $$
> **(b)** 由 (10.11)，$\tau = I\alpha = (6.61 \times 10^{-4}\ \mathrm{kg \cdot m^2})(3.2\ \mathrm{rad/s^2}) = 2.1 \times 10^{-3}\ \mathrm{N \cdot m}$。

### EUP 10.28
題目：[[PHY1 HW Ch10 Questions#EUP 10.28|EUP 10.28]]

> [!solution] 答案
> **(a)** 一半質量是圓盤 (10.16)，一半是細環 (10.15)，$R = 0.115\ \mathrm{m}$：
> $$
> \begin{aligned}
> I &= \tfrac{1}{2}\left(\tfrac{1}{2}M\right)R^{2} + \left(\tfrac{1}{2}M\right)R^{2} = \tfrac{3}{4}MR^{2} \\
> &= \tfrac{3}{4}(0.102\ \mathrm{kg})(0.115\ \mathrm{m})^{2} = 1.0 \times 10^{-3}\ \mathrm{kg \cdot m^2}.
> \end{aligned}
> $$
> **(b)** $\omega = 450\ \mathrm{rpm} = 47.1\ \mathrm{rad/s}$，$\Delta\theta = \tfrac{1}{4}\ \mathrm{rev} = \tfrac{\pi}{2}\ \mathrm{rad}$，$\omega_{0} = 0$。由 (10.9) 得 $\alpha = \omega^{2}/2\Delta\theta$，再由 (10.11)：
> $$
> \tau = I\,\frac{\omega^{2}}{2\Delta\theta} = (1.01 \times 10^{-3}\ \mathrm{kg \cdot m^2})\,\frac{(47.1\ \mathrm{rad/s})^{2}}{2(\pi/2\ \mathrm{rad})} = 0.72\ \mathrm{N \cdot m}.
> $$

## 老師勾選：轉動動能

### EUP 10.30
題目：[[PHY1 HW Ch10 Questions#EUP 10.30|EUP 10.30]]

> [!solution] 答案
> 圓盤 (10.16)：$I = \tfrac{1}{2}MR^{2} = \tfrac{1}{2}(0.85\ \mathrm{kg})(0.165\ \mathrm{m})^{2} = 0.01157\ \mathrm{kg \cdot m^2}$；$\omega = 2500\ \mathrm{rpm} = 261.8\ \mathrm{rad/s}$。
>
> **(a)** 由 (10.18)，
> $$
> K_{\mathrm{rot}} = \tfrac{1}{2}I\omega^{2} = \tfrac{1}{2}(0.01157\ \mathrm{kg \cdot m^2})(261.8\ \mathrm{rad/s})^{2} = 4.0 \times 10^{2}\ \mathrm{J}.
> $$
> **(b)** 由 (10.19)，馬達作的功等於 $\Delta K_{\mathrm{rot}}$；平均功率是功除以時間：$\bar{P} = \dfrac{397\ \mathrm{J}}{3.5\ \mathrm{s}} = 1.1 \times 10^{2}\ \mathrm{W}$。

### EUP 10.32
題目：[[PHY1 HW Ch10 Questions#EUP 10.32|EUP 10.32]]

> [!solution] 答案
> $K_{\mathrm{trans}} = \tfrac{1}{2}Mv^{2} = \tfrac{1}{2}(0.120\ \mathrm{kg})(26\ \mathrm{m/s})^{2} = 40.6\ \mathrm{J}$。實心球 $I = \tfrac{2}{5}MR^{2}$，由 (10.18)，
> $$
> K_{\mathrm{rot}} = \tfrac{1}{2}\left(\tfrac{2}{5}MR^{2}\right)\omega^{2} = \tfrac{1}{5}(0.120\ \mathrm{kg})(0.030\ \mathrm{m})^{2}(45\ \mathrm{rad/s})^{2} = 0.0437\ \mathrm{J}.
> $$
> 比例 $\dfrac{K_{\mathrm{rot}}}{K_{\mathrm{trans}} + K_{\mathrm{rot}}} = \dfrac{0.0437\ \mathrm{J}}{40.6\ \mathrm{J}} = 1.1 \times 10^{-3}$，約 $0.11\%$。

> [!warning] 不是滾動
> 球在空中，$v \ne \omega R$（$\omega R = 1.35\ \mathrm{m/s}$），兩種動能要分開用 $v$ 和 $\omega$ 算。

## 老師勾選：滾動

### EUP 10.34
題目：[[PHY1 HW Ch10 Questions#EUP 10.34|EUP 10.34]]

> [!solution] 答案
> 滾動，$\omega = v/R$ (10.21)；實心球 $I = \tfrac{2}{5}MR^{2}$。
> - (a) $K_{\mathrm{trans}} = \tfrac{1}{2}Mv^{2} = \tfrac{1}{2}(2.6\ \mathrm{kg})(7.1\ \mathrm{m/s})^{2} = 66\ \mathrm{J}$。
> - (b) $K_{\mathrm{rot}} = \tfrac{1}{2}\left(\tfrac{2}{5}MR^{2}\right)\left(\dfrac{v}{R}\right)^{2} = \tfrac{1}{5}Mv^{2} = \tfrac{1}{5}(2.6\ \mathrm{kg})(7.1\ \mathrm{m/s})^{2} = 26\ \mathrm{J}$。

### EUP 10.61
題目：[[PHY1 HW Ch10 Questions#EUP 10.61|EUP 10.61]]

> [!solution] 答案
> 位能零點取在終點；沿斜坡走 $d$，下降 $d\sin\theta$。不打滑，摩擦力不作功，力學能守恆 (7.6)；球殼 $I = \tfrac{2}{3}MR^{2}$，$\omega = v/R$ (10.21)：
> $$
> Mgd\sin\theta = \tfrac{1}{2}Mv^{2} + \tfrac{1}{2}\left(\tfrac{2}{3}MR^{2}\right)\left(\frac{v}{R}\right)^{2} = \tfrac{5}{6}Mv^{2} \implies v = \sqrt{\tfrac{6}{5}gd\sin\theta}.
> $$

### EUP 10.62
題目：[[PHY1 HW Ch10 Questions#EUP 10.62|EUP 10.62]]

> [!solution] 答案
> 不打滑滾上坡，摩擦力不作功；最高點 $v = 0$、$\omega = 0$。由 10.61 的 $\tfrac{5}{6}Mv^{2} = Mgh$，
> $$
> h = \frac{5v^{2}}{6g} = \frac{5(2.5\ \mathrm{m/s})^{2}}{6(9.8\ \mathrm{m/s^2})} = 0.53\ \mathrm{m}.
> $$

## 加選：等角加速度與切向加速度

### EUP 10.47
題目：[[PHY1 HW Ch10 Questions#EUP 10.47|EUP 10.47]]

> [!solution] 答案
> **(a)** 由 (10.7)，
> $$
> \begin{aligned}
> \alpha = \frac{\omega - \omega_{0}}{t} &= \frac{5500\ \mathrm{rpm} - 1200\ \mathrm{rpm}}{2.7\ \mathrm{s}} = 1.59 \times 10^{3}\ \mathrm{rpm/s} \\
> &= 1.7 \times 10^{2}\ \mathrm{rad/s^2}.
> \end{aligned}
> $$
> **(b)** 由 (10.5)，$a_{\mathrm{t}} = r\alpha = (0.0175\ \mathrm{m})(166.8\ \mathrm{rad/s^2}) = 2.9\ \mathrm{m/s^2}$。
>
> **(c)** 由 (10.6)，$t = 2.7\ \mathrm{s} = 0.045\ \mathrm{min}$：
> $$
> \Delta\theta = \tfrac{1}{2}(\omega_{0} + \omega)t = \tfrac{1}{2}(1200\ \mathrm{rpm} + 5500\ \mathrm{rpm})(0.045\ \mathrm{min}) = 1.5 \times 10^{2}\ \mathrm{rev}.
> $$

## 加選：轉動慣量與平行軸定理

### EUP 10.26
題目：[[PHY1 HW Ch10 Questions#EUP 10.26|EUP 10.26]]

> [!solution] 答案
> **(a)** $R = 0.435\ \mathrm{m}$。每個質量元素離轉軸最多 $R$，所以 $I \le MR^{2}$，質量全在輪緣（細環 (10.15)）時取等號，質量最小：
> $$
> M_{\min} = \frac{I}{R^{2}} = \frac{7.1\ \mathrm{kg \cdot m^2}}{(0.435\ \mathrm{m})^{2}} = 38\ \mathrm{kg}.
> $$
> **(b)** 把質量放得比較靠近轉軸。例如做成均勻圓盤，$M = 2I/R^{2} = 75\ \mathrm{kg}$。

### EUP 10.38
題目：[[PHY1 HW Ch10 Questions#EUP 10.38|EUP 10.38]]

> [!solution] 答案
> 由 (10.14) 與 (10.17)，$d$ 是轉軸到中點的距離：
> $$
> \tfrac{1}{12}ML^{2} + Md^{2} = \tfrac{1}{9}ML^{2} \implies d^{2} = \tfrac{1}{36}L^{2} \implies d = \tfrac{1}{6}L.
> $$
> 轉軸離中點 $\tfrac{1}{6}L$，也就是離一端 $\tfrac{1}{3}L$。

### EUP 10.65
題目：[[PHY1 HW Ch10 Questions#EUP 10.65|EUP 10.65]]

![EUP Figure 10.29|200](../Attachments/PHY1%20Ch10%20Fig%2010.29.png)

> [!solution] 答案
> 挖掉的是半徑 $\tfrac{1}{4}R$ 的圓盤，質量 $m = M\dfrac{(R/4)^{2}}{R^{2}} = \tfrac{1}{16}M$，中心離轉軸 $\tfrac{1}{4}R$。由 (10.16) 與 (10.17)：
> $$
> I_{\mathrm{hole}} = \tfrac{1}{2}m\left(\tfrac{1}{4}R\right)^{2} + m\left(\tfrac{1}{4}R\right)^{2} = \tfrac{3}{32}mR^{2} = \tfrac{3}{512}MR^{2},
> $$
> $$
> I = \tfrac{1}{2}MR^{2} - \tfrac{3}{512}MR^{2} = \tfrac{253}{512}MR^{2} \approx 0.494MR^{2}.
> $$
> $M$ 是挖洞前的質量。

## 加選：用積分求轉動慣量

### EUP 10.69
題目：[[PHY1 HW Ch10 Questions#EUP 10.69|EUP 10.69]]

> [!solution] 答案
> 半徑 $r$、寬 $dr$、厚 $w$ 的圓環：$dm = \rho\,dV = \rho_{0}\dfrac{r}{R}\,w\,2\pi r\,dr$。
>
> **(a)**
> $$
> M = \frac{2\pi\rho_{0}w}{R}\int_{0}^{R}r^{2}\,dr = \tfrac{2}{3}\pi\rho_{0}wR^{2}.
> $$
> **(b)** 由 (10.13)，
> $$
> I = \frac{2\pi\rho_{0}w}{R}\int_{0}^{R}r^{4}\,dr = \tfrac{2}{5}\pi\rho_{0}wR^{4} = \tfrac{3}{5}MR^{2}.
> $$
> 介於均勻圓盤 $\tfrac{1}{2}MR^{2}$ 與圓環 $MR^{2}$ 之間：質量偏向外緣，所以比均勻圓盤大，但不是全在邊緣，所以比圓環小。

## 加選：力矩與角加速度

### EUP 10.29
題目：[[PHY1 HW Ch10 Questions#EUP 10.29|EUP 10.29]]

> [!solution] 答案
> 摩擦力切向作用在軸的表面，力臂是軸的半徑 $r = 0.205\ \mathrm{m}$；實心飛輪 $I = \tfrac{1}{2}MR^{2}$ (10.16)。由 (10.10)、(10.11)，
> $$
> \alpha = \frac{rF}{\tfrac{1}{2}MR^{2}} = \frac{(0.205\ \mathrm{m})(34 \times 10^{3}\ \mathrm{N})}{\tfrac{1}{2}(7.7 \times 10^{4}\ \mathrm{kg})(2.4\ \mathrm{m})^{2}} = 0.0314\ \mathrm{rad/s^2}.
> $$
> $\omega_{0} = 360\ \mathrm{rpm} = 37.7\ \mathrm{rad/s}$，停下時 $\omega = 0$，由 (10.7)，$t = \dfrac{\omega_{0}}{\alpha} = \dfrac{37.7\ \mathrm{rad/s}}{0.0314\ \mathrm{rad/s^2}} = 1.2 \times 10^{3}\ \mathrm{s}$（約 $20\ \mathrm{min}$）。

> [!warning] 兩個半徑
> 力矩的力臂用軸的半徑，轉動慣量用飛輪的半徑。

### EUP 10.55
題目：[[PHY1 HW Ch10 Questions#EUP 10.55|EUP 10.55]]

> [!solution] 答案
> $R = 9.0\ \mathrm{m}$，質量在輪緣，$I = MR^{2} = (9 \times 10^{5}\ \mathrm{kg})(9.0\ \mathrm{m})^{2} = 7.29 \times 10^{7}\ \mathrm{kg \cdot m^2}$。目標 $a_{\mathrm{r}} = \omega^{2}R = g$，$\omega = \sqrt{g/R} = 1.043\ \mathrm{rad/s}$。兩具火箭沿切線推，$\tau = 2FR = 2(140\ \mathrm{N})(9.0\ \mathrm{m}) = 2520\ \mathrm{N \cdot m}$。由 (10.11) 與 (10.7)，
> $$
> t = \frac{\omega}{\alpha} = \frac{\omega I}{\tau} = \frac{(1.043\ \mathrm{rad/s})(7.29 \times 10^{7}\ \mathrm{kg \cdot m^2})}{2520\ \mathrm{N \cdot m}} = 3.0 \times 10^{4}\ \mathrm{s} \approx 8.4\ \mathrm{h}.
> $$
> 由 (10.6)，$\Delta\theta = \tfrac{1}{2}\omega t = \tfrac{1}{2}(1.043\ \mathrm{rad/s})(3.02 \times 10^{4}\ \mathrm{s}) = 1.58 \times 10^{4}\ \mathrm{rad} = 2.5 \times 10^{3}\ \mathrm{rev}$。

## 加選：轉動與直線運動耦合

### EUP 10.66
題目：[[PHY1 HW Ch10 Questions#EUP 10.66|EUP 10.66]]

> [!solution] 答案
> 物體向下為正：$mg - T = ma$。鼓：$RT = I\alpha = \tfrac{1}{2}MR^{2}(a/R)$，所以 $T = \tfrac{1}{2}Ma$（同 Example 10.9）。
> - (a) $T = m(g - a) = (20\ \mathrm{kg})(9.8\ \mathrm{m/s^2} - 5.0\ \mathrm{m/s^2}) = 96\ \mathrm{N}$。
> - (b) $M = \dfrac{2T}{a} = \dfrac{2(96\ \mathrm{N})}{5.0\ \mathrm{m/s^2}} = 38\ \mathrm{kg}$。

### EUP 10.57
題目：[[PHY1 HW Ch10 Questions#EUP 10.57|EUP 10.57]]

![EUP Figure 10.28|280](../Attachments/PHY1%20Ch10%20Fig%2010.28.png)

> [!solution] 答案
> 木塊沿斜面向下為正，$\theta = 30^{\circ}$（圖 10.28）。鼓輪：$RT = \tfrac{1}{2}MR^{2}(a/R)$，$T = \tfrac{1}{2}Ma = \tfrac{1}{2}(0.90\ \mathrm{kg})(1.9\ \mathrm{m/s^2}) = 0.855\ \mathrm{N}$。木塊：$mg\sin\theta - \mu_{\mathrm{k}}mg\cos\theta - T = ma$，
> $$
> \begin{aligned}
> \mu_{\mathrm{k}} &= \frac{mg\sin\theta - T - ma}{mg\cos\theta} \\
> &= \frac{14.7\ \mathrm{N} - 0.855\ \mathrm{N} - 5.7\ \mathrm{N}}{(3.0\ \mathrm{kg})(9.8\ \mathrm{m/s^2})\cos 30^{\circ}} = 0.32.
> \end{aligned}
> $$

> [!warning] 半徑用不到
> $T = \tfrac{1}{2}Ma$ 與鼓輪的半徑無關，$4.5\ \mathrm{cm}$ 是多餘的數據。

## 加選：轉動的功與能量守恆

### EUP 10.59
題目：[[PHY1 HW Ch10 Questions#EUP 10.59|EUP 10.59]]

> [!solution] 答案
> 力沿切線，力臂 $R = 0.375\ \mathrm{m}$，力矩恆定；$\Delta\theta = \tfrac{1}{8}(2\pi\ \mathrm{rad}) = \tfrac{\pi}{4}\ \mathrm{rad}$，$I = \tfrac{1}{2}MR^{2}$，由靜止。由 (10.19)，
> $$
> \begin{aligned}
> FR\,\Delta\theta = \tfrac{1}{2}\left(\tfrac{1}{2}MR^{2}\right)\omega^{2} \implies \omega &= \sqrt{\frac{4F\,\Delta\theta}{MR}} \\
> &= \sqrt{\frac{4(60\ \mathrm{N})(\pi/4\ \mathrm{rad})}{(140\ \mathrm{kg})(0.375\ \mathrm{m})}} = 1.9\ \mathrm{rad/s},
> \end{aligned}
> $$
> 約 $18\ \mathrm{rpm}$。

### EUP 10.60
題目：[[PHY1 HW Ch10 Questions#EUP 10.60|EUP 10.60]]

> [!solution] 答案
> 錨的質量 $m = W/g = 510\ \mathrm{kg}$；鼓是空心圓柱，$I = M_{\mathrm{d}}R^{2}$ (10.15)；錨鏈不打滑，$v = \omega R$。軸無摩擦，力學能守恆 (7.6)，錨落下 $h = 16\ \mathrm{m}$：
> $$
> mgh = \tfrac{1}{2}mv^{2} + \tfrac{1}{2}I\omega^{2} = \tfrac{1}{2}(m + M_{\mathrm{d}})R^{2}\omega^{2},
> $$
> $$
> \omega = \frac{1}{R}\sqrt{\frac{2mgh}{m + M_{\mathrm{d}}}} = \frac{1}{1.1\ \mathrm{m}}\sqrt{\frac{2(5.0 \times 10^{3}\ \mathrm{N})(16\ \mathrm{m})}{510\ \mathrm{kg} + 380\ \mathrm{kg}}} = 12\ \mathrm{rad/s},
> $$
> 約 $1.2 \times 10^{2}\ \mathrm{rpm}$。

## 加選：滾動

### EUP 10.36
題目：[[PHY1 HW Ch10 Questions#EUP 10.36|EUP 10.36]]

> [!solution] 答案
> 設 $I = kMR^{2}$。由 (10.20)、(10.21)，
> $$
> \frac{K_{\mathrm{rot}}}{K_{\mathrm{trans}}} = \frac{\tfrac{1}{2}kMR^{2}(v/R)^{2}}{\tfrac{1}{2}Mv^{2}} = k = \frac{40\ \mathrm{J}}{100\ \mathrm{J} - 40\ \mathrm{J}} = \frac{2}{3}.
> $$
> $\tfrac{2}{3}$ 是球殼的係數（實心球是 $\tfrac{2}{5}$），所以球是**空心**的。

### EUP 10.43
題目：[[PHY1 HW Ch10 Questions#EUP 10.43|EUP 10.43]]

> [!solution] 答案
> **(a)** $I/R^{2} = 3.58\ \mathrm{kg \cdot m^2}/(0.406\ \mathrm{m})^{2} = 21.7\ \mathrm{kg}$。照 Example 10.12，力學能守恆，$\omega = v/R$：
> $$
> \begin{aligned}
> Mgh = \tfrac{1}{2}\left(M + \frac{I}{R^{2}}\right)v^{2} \implies v &= \sqrt{\frac{2Mgh}{M + I/R^{2}}} \\
> &= \sqrt{\frac{2(29.5\ \mathrm{kg})(9.8\ \mathrm{m/s^2})(12.6\ \mathrm{m})}{29.5\ \mathrm{kg} + 21.7\ \mathrm{kg}}} \\
> &= 11.9\ \mathrm{m/s}.
> \end{aligned}
> $$
> **(b)** $\dfrac{I}{MR^{2}} = \dfrac{21.7\ \mathrm{kg}}{29.5\ \mathrm{kg}} = 0.74$，介於均勻實心（$0.5$）與全在輪緣（$1$）之間。

### EUP 10.44
題目：[[PHY1 HW Ch10 Questions#EUP 10.44|EUP 10.44]]

> [!solution] 答案
> 木盤 $m_{\mathrm{d}}$、輪緣 $m_{\mathrm{r}}$：$m_{\mathrm{d}} + m_{\mathrm{r}} = M = 14.7\ \mathrm{kg}$，$I/R^{2} = \tfrac{1}{2}m_{\mathrm{d}} + m_{\mathrm{r}}$。由 10.43 的能量式解出 $I/R^{2}$：
> $$
> \frac{I}{R^{2}} = M\left(\frac{2gh}{v^{2}} - 1\right) = (14.7\ \mathrm{kg})\left[\frac{2(9.8\ \mathrm{m/s^2})(1.00\ \mathrm{m})}{(3.38\ \mathrm{m/s})^{2}} - 1\right] = 10.52\ \mathrm{kg}.
> $$
> 兩式相減：$\tfrac{1}{2}m_{\mathrm{d}} = 14.7\ \mathrm{kg} - 10.52\ \mathrm{kg} = 4.18\ \mathrm{kg}$，所以木盤 $m_{\mathrm{d}} = 8.4\ \mathrm{kg}$，輪緣 $m_{\mathrm{r}} = 6.3\ \mathrm{kg}$。

### EUP 10.64
題目：[[PHY1 HW Ch10 Questions#EUP 10.64|EUP 10.64]]

![EUP Figure 10.26|280](../Attachments/PHY1%20Ch10%20Fig%2010.26.png)

> [!solution] 答案
> 左側不打滑，到底部時 $Mgh = \tfrac{7}{10}Mv^{2}$（Example 10.12），平移動能 $\tfrac{1}{2}Mv^{2} = \tfrac{5}{7}Mgh$，轉動動能 $\tfrac{2}{7}Mgh$。右側無摩擦，正向力與重力都通過質心，沒有力矩，$\omega$ 不變，轉動動能一直是 $\tfrac{2}{7}Mgh$；只有平移動能變回位能：
> $$
> Mgh' = \tfrac{5}{7}Mgh \implies h' = \tfrac{5}{7}h.
> $$

> [!warning] 轉動動能帶不上去
> 無摩擦的一側沒有力矩讓球停止轉動，答案不是 $h$。

### EUP 10.68
題目：[[PHY1 HW Ch10 Questions#EUP 10.68|EUP 10.68]]

![EUP Figure 10.30|420](../Attachments/PHY1%20Ch10%20Fig%2010.30.png)

> [!solution] 答案
> 在迴圈頂端（高 $2R$）剛好貼著軌道時，正向力為零，重力提供向心力：$mg = mv^{2}/R$，$v^{2} = gR$（彈珠半徑 $\ll R$）。不打滑，實心球的動能是 $\tfrac{7}{10}mv^{2}$（Example 10.12）。力學能守恆 (7.6)：
> $$
> mgh = mg(2R) + \tfrac{7}{10}mv^{2} = 2mgR + \tfrac{7}{10}mgR \implies h = 2.7R.
> $$

> [!warning] 彈珠小，轉動不小
> 轉動動能占 $\tfrac{2}{7}$，與彈珠半徑無關；當成滑動的質點會得到 $2.5R$。

## 加選：數據題

### EUP 10.79
題目：[[PHY1 HW Ch10 Questions#EUP 10.79|EUP 10.79]]

![EUP Figure 10.32|240](../Attachments/PHY1%20Ch10%20Fig%2010.32.png)

> [!solution] 答案
> 設球的 $I = kMR^{2}$。物體：$mg - T = ma$；線軸–軸–球：$bT = (I_{0} + kMR^{2})\alpha$，$\alpha = a/b$。消去 $T$：$a = \dfrac{mg}{m + (I_{0} + kMR^{2})/b^{2}}$。由靜止落下 $h$，由 (2.10) $h = \tfrac{1}{2}at^{2}$：
> $$
> t^{2} = \frac{2h}{a} = \frac{2h}{mgb^{2}}\left(mb^{2} + I_{0}\right) + \frac{2h}{mgb^{2}}\,k\,MR^{2}.
> $$
> 以 $t^{2}$ 對 $MR^{2}$ 作圖：實心、空心各一條直線，截距相同，斜率 $Ck$，其中
> $$
> C = \frac{2h}{mgb^{2}} = \frac{2(1.00\ \mathrm{m})}{(0.0778\ \mathrm{kg})(9.8\ \mathrm{m/s^2})(0.0250\ \mathrm{m})^{2}} = 4197\ \mathrm{s^2/(kg \cdot m^2)}.
> $$
>
> | $MR^{2}$ ($10^{-3}\ \mathrm{kg \cdot m^2}$) | $3.059$ | $0.644$ | $2.495$ | $6.008$ | $2.886$ |
> | --- | --- | --- | --- | --- | --- |
> | $t^{2}$ ($\mathrm{s^2}$) | $5.570$ | $1.488$ | $7.398$ | $10.50$ | $8.468$ |
> | 落在 | 實心 | 實心 | 空心 | 實心 | 空心 |
>
> | $MR^{2}$ ($10^{-3}\ \mathrm{kg \cdot m^2}$) | $4.264$ | $0.561$ | $3.522$ | $1.186$ | $4.153$ |
> | --- | --- | --- | --- | --- | --- |
> | $t^{2}$ ($\mathrm{s^2}$) | $7.562$ | $1.988$ | $6.300$ | $3.725$ | $12.04$ |
> | 落在 | 實心 | 空心 | 實心 | 空心 | 空心 |
>
> 兩組各自的最佳擬合直線：
> - 下方那條：斜率 $1.679 \times 10^{3}\ \mathrm{s^2/(kg \cdot m^2)}$，$k = 1679/4197 = 0.400 = \tfrac{2}{5}$，實心球。
> - 上方那條：斜率 $2.798 \times 10^{3}\ \mathrm{s^2/(kg \cdot m^2)}$，$k = 2798/4197 = 0.667 = \tfrac{2}{3}$，空心球。
>
> 兩條的截距都是 $0.410\ \mathrm{s^2} = C(mb^{2} + I_{0})$：
> $$
> I_{0} = \frac{0.410\ \mathrm{s^2}}{4197\ \mathrm{s^2/(kg \cdot m^2)}} - (0.0778\ \mathrm{kg})(0.0250\ \mathrm{m})^{2} = 4.9 \times 10^{-5}\ \mathrm{kg \cdot m^2}.
> $$
>
> ![EUP 10.79 fit|480](../Attachments/PHY1%20Ch10%20Problem%2010.79%20fit.png)

## 加選：離心機

### EUP 10.80 to 10.84
題目：[[PHY1 HW Ch10 Questions#EUP 10.80 to 10.84|EUP 10.80 to 10.84]]

![EUP Figure 10.33|360](../Attachments/PHY1%20Ch10%20Fig%2010.33.png)

> [!solution] 答案
> - **80.** a. 總質量、半徑相同，設計 A 中間挖空，質量集中在外圈，離轉軸較遠。
> - **81.** a. 轉動慣量只取決於質量到轉軸的距離；沿轉軸方向加厚不改變這個距離分布。
> - **82.** b. 樣本管斜向外插（側視圖），加長的部分離轉軸更遠，而且多了質量。
> - **83.** b. 樣本作圓周運動，淨力是指向轉軸的向心力。
> - **84.** c. $I \propto MR^{2}$，$2 \times 2^{2} = 8$。
