---
course: [PHY1]
semester: "115-1"
chapter: ["11.1", "11.2", "11.3", "11.4", "11.5"]
tags: [physics, homework, solutions, rotation]
source:
  - "Own solutions; every number recomputed with Python, symbolic results with sympy"
  - "[[PHY1 Ch11 中文課本]]"
  - "[[PHY1 Ch11 Fig 11.8.png]]"
  - "[[PHY1 Ch11 Fig 11.10.png]]"
  - "[[PHY1 Ch11 Fig 11.14.png]]"
  - "[[PHY1 Ch11 Fig 11.15.png]]"
  - "[[PHY1 Ch11 Fig 11.17.png]]"
  - "[[PHY1 Ch11 Fig 11.18.png]]"
  - "[[PHY1 Ch11 Fig 11.19.png]]"
  - "[[PHY1 Ch11 Fig 11.21.png]]"
  - "[[PHY1 Ch11 Problem 11.63 fit.png]]"
created: 2026-12-02
questions: "[[PHY1 HW Ch11 Questions]]"
up: "[[PHY1 Index]]"
format: "physics-notes 1.1"
---
> [!note] 符號與公式
> - 式號照課本：$\vec{\alpha} = d\vec{\omega}/dt$ (11.1)，不取極限就是平均角加速度 $\Delta\vec{\omega}/\Delta t$，**向量相減**；$\vec{\tau} = \vec{r} \times \vec{F}$ (11.2)，$\vec{r}$ 從選定的點指向施力點；$\vec{L} = \vec{r} \times \vec{p}$ (11.3)；$\vec{L} = I\vec{\omega}$ (11.4)，**只限繞固定軸轉動的對稱物體**；$d\vec{L}/dt = \vec{\tau}$ (11.5)，$\vec{\tau}$ 是淨外力矩，**$\vec{L}$ 與 $\vec{\tau}$ 對同一點**。
> - 外積：$C = AB\sin\theta$，方向由右手定則；$\hat{\imath} \times \hat{\jmath} = \hat{k}$，$\hat{\jmath} \times \hat{k} = \hat{\imath}$，$\hat{k} \times \hat{\imath} = \hat{\jmath}$，順序反過來差一個負號，自己和自己的外積為零。在 $x$–$y$ 平面上 $\vec{\tau} = (xF_{y} - yF_{x})\hat{k}$。
> - 角動量守恆 $I_{1}\omega_{1} = I_{2}\omega_{2}$：**只限淨外力矩為零**；力學能不一定守恆。$K_{\mathrm{rot}} = \tfrac{1}{2}I\omega^{2}$ (10.18) $= L^{2}/2I$。
> - 轉動慣量：質點 $mr^{2}$；細環 $MR^{2}$ (10.15)；圓盤或實心圓柱 $\tfrac{1}{2}MR^{2}$ (10.16)；細桿繞一端 $\tfrac{1}{3}ML^{2}$、實心球 $\tfrac{2}{5}MR^{2}$、球殼 $\tfrac{2}{3}MR^{2}$（表 10.2）；平行軸定理 $I = I_{\mathrm{cm}} + Md^{2}$ (10.17)。
> - 座標是右手座標，$z$ 指出紙面；俯視圖中出紙面就是鉛直向上。$1\ \mathrm{rpm} = \dfrac{2\pi}{60}\ \mathrm{rad/s}$；$\omega$ 出現在等式兩邊時可以不換成 $\mathrm{rad/s}$，算動能時要換。$g = 9.8\ \mathrm{m/s^2}$。中間值多留一位有效數字。

## 答案總表

| 題目 | 答案 |
| --- | --- |
| [[PHY1 HW Ch11 Questions#EUP 11.15\|EUP 11.15]] | (a) $-12\hat{k}\ \mathrm{N \cdot m}$；(b) $36\hat{k}\ \mathrm{N \cdot m}$；(c) $(12\hat{\imath} - 36\hat{\jmath})\ \mathrm{N \cdot m}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.16\|EUP 11.16]] | (a) $8.1\hat{k}\ \mathrm{N \cdot m}$；(b) $15\hat{k}\ \mathrm{N \cdot m}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.21\|EUP 11.21]] | $2.7\ \mathrm{kg \cdot m^2/s}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.39\|EUP 11.39]] | $\tfrac{1}{3}mav$ |
| [[PHY1 HW Ch11 Questions#EUP 11.44\|EUP 11.44]] | (a) $14\ \mathrm{kg \cdot m^2/s}$；(b) $56\ \mathrm{N \cdot m}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.60\|EUP 11.60]] | $L(t) = at + \dfrac{b}{c}(1 - \cos ct)$ |
| [[PHY1 HW Ch11 Questions#EUP 11.23\|EUP 11.23]] | $18.3\ \mathrm{rpm}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.25\|EUP 11.25]] | $8.4 \times 10^{-3}\ \mathrm{yr}$（約 $3.1$ 天） |
| [[PHY1 HW Ch11 Questions#EUP 11.26\|EUP 11.26]] | $5.5\ \mathrm{rev/s}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.55\|EUP 11.55]] | (a) $\dfrac{\omega(md^{2} - I)}{2md}$；(b) $\omega d$；(c) $\dfrac{\omega(I + 2md^{2})}{md}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.11 and 11.12\|EUP 11.11 and 11.12]] | 11：$63\ \mathrm{rad/s}$，向西；12：$3.5\ \mathrm{rad/s^2}$，向東南 |
| [[PHY1 HW Ch11 Questions#EUP 11.13\|EUP 11.13]] | (a) $0.52\ \mathrm{rad/s^2}$；(b) $37^{\circ}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.36\|EUP 11.36]] | 沿 $+x$ 軸，或從 $x$ 軸逆時針 $240^{\circ}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.40\|EUP 11.40]] | $\vec{L} = -mvb\hat{k}$，大小 $mvb$（證明） |
| [[PHY1 HW Ch11 Questions#EUP 11.41\|EUP 11.41]] | $1.8 \times 10^{5}\ \mathrm{kg \cdot m^2/s}$，鉛直向上（出紙面） |
| [[PHY1 HW Ch11 Questions#EUP 11.37\|EUP 11.37]] | $2.4 \times 10^{3}\ \mathrm{N \cdot m}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.34\|EUP 11.34]] | (a) $1.04\ \mathrm{rev/s}$；(b) $0.784\ \mathrm{rev/s}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.47\|EUP 11.47]] | $0.53\ \mathrm{rev}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.49\|EUP 11.49]] | $5.1\ \mathrm{m/s}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.57\|EUP 11.57]] | 表面積增加 $61\%$；一天變成 $2.2$ 倍長 |
| [[PHY1 HW Ch11 Questions#EUP 11.24\|EUP 11.24]] | (a) $0.17\ \mathrm{rev/s}$；(b) $3.9 \times 10^{2}\ \mathrm{J}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.48\|EUP 11.48]] | (a) $45\ \mathrm{kg}$；(b) $22\ \mathrm{J}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.58\|EUP 11.58]] | (a) $1.5 \times 10^{2}\ \mathrm{rpm}$；(b) $0.17$ |
| [[PHY1 HW Ch11 Questions#EUP 11.59\|EUP 11.59]] | (a) $\tfrac{2}{7}\omega_{0}$；(b) $\dfrac{2\omega_{0}R}{7\mu_{\mathrm{k}}g}$ |
| [[PHY1 HW Ch11 Questions#EUP 11.61\|EUP 11.61]] | $\Omega = mgr/L$（證明） |
| [[PHY1 HW Ch11 Questions#EUP 11.65 to 11.68\|EUP 11.65 to 11.68]] | d, b, d, a |
| [[PHY1 HW Ch11 Questions#EUP 11.63\|EUP 11.63]] | $-9.3 \times 10^{26}\ \mathrm{N \cdot m}$（和 $\vec{L}$ 反向） |

## 老師勾選：力矩向量

### EUP 11.15
題目：[[PHY1 HW Ch11 Questions#EUP 11.15|EUP 11.15]]

> [!solution] 答案
> 由 (11.2)，$\vec{r} = (3\hat{\imath} + \hat{\jmath})\ \mathrm{m}$，$F = 12\ \mathrm{N}$：
> - (a) $\vec{\tau} = (3\hat{\imath} + \hat{\jmath})\ \mathrm{m} \times (12\ \mathrm{N})\hat{\imath} = (12\ \mathrm{N \cdot m})(\hat{\jmath} \times \hat{\imath}) = -12\hat{k}\ \mathrm{N \cdot m}$。
> - (b) $\vec{\tau} = (3\hat{\imath} + \hat{\jmath})\ \mathrm{m} \times (12\ \mathrm{N})\hat{\jmath} = (36\ \mathrm{N \cdot m})(\hat{\imath} \times \hat{\jmath}) = 36\hat{k}\ \mathrm{N \cdot m}$。
> - (c) $\vec{\tau} = (3\hat{\imath} + \hat{\jmath})\ \mathrm{m} \times (12\ \mathrm{N})\hat{k} = (36\ \mathrm{N \cdot m})(\hat{\imath} \times \hat{k}) + (12\ \mathrm{N \cdot m})(\hat{\jmath} \times \hat{k}) = (12\hat{\imath} - 36\hat{\jmath})\ \mathrm{N \cdot m}$。

### EUP 11.16
題目：[[PHY1 HW Ch11 Questions#EUP 11.16|EUP 11.16]]

> [!solution] 答案
> 由 (11.2)，在 $x$–$y$ 平面上 $\vec{\tau} = (xF_{y} - yF_{x})\hat{k}$，$x$、$y$ 是從選定的點到施力點的位移分量。
>
> **(a)** $\vec{r} = 3.0\hat{\imath}\ \mathrm{m}$：$\tau_{z} = (3.0\ \mathrm{m})(2.7\ \mathrm{N}) - 0 = 8.1\ \mathrm{N \cdot m}$，$\vec{\tau} = 8.1\hat{k}\ \mathrm{N \cdot m}$。
>
> **(b)** $\vec{r} = [3.0 - (-1.3)]\hat{\imath} + (0 - 2.4)\hat{\jmath} = (4.3\hat{\imath} - 2.4\hat{\jmath})\ \mathrm{m}$：
> $$
> \tau_{z} = (4.3\ \mathrm{m})(2.7\ \mathrm{N}) - (-2.4\ \mathrm{m})(1.3\ \mathrm{N}) = 14.7\ \mathrm{N \cdot m},
> $$
> $\vec{\tau} = 15\hat{k}\ \mathrm{N \cdot m}$。

> [!warning] $\vec{r}$ 從新的點量起
> 對另一點的力矩，$\vec{r}$ 是從那一點到施力點的位移，不是施力點的座標。

## 老師勾選：角動量

### EUP 11.21
題目：[[PHY1 HW Ch11 Questions#EUP 11.21|EUP 11.21]]

> [!solution] 答案
> 細環 (10.15)，$R = 0.475\ \mathrm{m}$，$\omega = 170\ \mathrm{rpm} = 17.80\ \mathrm{rad/s}$。由 (11.4)，
> $$
> L = MR^{2}\omega = (0.660\ \mathrm{kg})(0.475\ \mathrm{m})^{2}(17.80\ \mathrm{rad/s}) = 2.7\ \mathrm{kg \cdot m^2/s},
> $$
> 方向沿轉軸。

### EUP 11.39
題目：[[PHY1 HW Ch11 Questions#EUP 11.39|EUP 11.39]]

> [!solution] 答案
> 細桿繞一端 $I = \tfrac{1}{3}ma^{2}$（表 10.2）；另一端離轉軸 $a$，由 (10.3) $\omega = v/a$。由 (11.4)，
> $$
> L = I\omega = \tfrac{1}{3}ma^{2}\cdot\frac{v}{a} = \tfrac{1}{3}mav,
> $$
> 方向沿轉軸，由右手定則決定。

### EUP 11.44
題目：[[PHY1 HW Ch11 Questions#EUP 11.44|EUP 11.44]]

![EUP Figure 11.15|420](../Attachments/PHY1%20Ch11%20Fig%2011.15.png)

> [!solution] 答案
> 由圖 11.15，$P$ 到質心 $d = 0.43\ \mathrm{m}$，$P$ 到遠端 $\ell = 0.43\ \mathrm{m} + 0.31\ \mathrm{m} = 0.74\ \mathrm{m}$。
>
> **(a)** 由 (10.17) 與 (10.3)：
> $$
> \begin{aligned}
> I_{P} &= I_{\mathrm{cm}} + Md^{2} = 0.048\ \mathrm{kg \cdot m^2} + (0.930\ \mathrm{kg})(0.43\ \mathrm{m})^{2} = 0.2200\ \mathrm{kg \cdot m^2}, \\
> \omega &= \frac{v}{\ell} = \frac{47\ \mathrm{m/s}}{0.74\ \mathrm{m}} = 63.5\ \mathrm{rad/s}.
> \end{aligned}
> $$
> 由 (11.4)，$L = I_{P}\omega = (0.2200\ \mathrm{kg \cdot m^2})(63.5\ \mathrm{rad/s}) = 14\ \mathrm{kg \cdot m^2/s}$。
>
> **(b)** 由 (11.5)，從靜止開始、力矩恆定：$\tau = \dfrac{\Delta L}{\Delta t} = \dfrac{13.97\ \mathrm{kg \cdot m^2/s}}{0.25\ \mathrm{s}} = 56\ \mathrm{N \cdot m}$。

> [!warning] 兩個不同的距離
> 平行軸用 $P$ 到質心的 $0.43\ \mathrm{m}$；$\omega = v/\ell$ 用 $P$ 到遠端的 $0.74\ \mathrm{m}$，不是圖上的 $0.31\ \mathrm{m}$。

## 老師勾選：力矩與角動量的變化率

### EUP 11.60
題目：[[PHY1 HW Ch11 Questions#EUP 11.60|EUP 11.60]]

> [!solution] 答案
> 由 (11.5) $dL/dt = \tau$，從靜止開始 $L(0) = 0$：
> $$
> L(t) = \int_{0}^{t}\left(a + b\sin ct'\right)dt' = at + \frac{b}{c}\left(1 - \cos ct\right).
> $$

## 老師勾選：角動量守恆

### EUP 11.23
題目：[[PHY1 HW Ch11 Questions#EUP 11.23|EUP 11.23]]

> [!solution] 答案
> 轆轤自由轉動，沒有外力矩，角動量守恆；黏土丟上去時沒有繞轉軸的速度，不帶角動量。黏土 $mr^{2} = (2.50\ \mathrm{kg})(0.480\ \mathrm{m})^{2} = 0.576\ \mathrm{kg \cdot m^2}$：
> $$
> \omega_{2} = \frac{I\omega_{1}}{I + mr^{2}} = \frac{(6.20\ \mathrm{kg \cdot m^2})(20.0\ \mathrm{rpm})}{6.20\ \mathrm{kg \cdot m^2} + 0.576\ \mathrm{kg \cdot m^2}} = 18.3\ \mathrm{rpm}.
> $$

### EUP 11.25
題目：[[PHY1 HW Ch11 Questions#EUP 11.25|EUP 11.25]]

> [!solution] 答案
> 沒有外力矩，角動量守恆；氣體雲和恆星都當均勻球，$I = \tfrac{2}{5}MR^{2}$，$M$ 不變。$\omega = 2\pi/T$，所以 $R_{1}^{2}/T_{1} = R_{2}^{2}/T_{2}$：
> $$
> T_{2} = T_{1}\left(\frac{R_{2}}{R_{1}}\right)^{2} = (1.5 \times 10^{6}\ \mathrm{yr})\left(\frac{7.5 \times 10^{8}\ \mathrm{m}}{1.0 \times 10^{13}\ \mathrm{m}}\right)^{2} = 8.4 \times 10^{-3}\ \mathrm{yr},
> $$
> 約 $3.1$ 天。

> [!warning] 多餘的數據
> 質量 $2.0 \times 10^{30}\ \mathrm{kg}$ 在兩邊消去，用不到。

### EUP 11.26
題目：[[PHY1 HW Ch11 Questions#EUP 11.26|EUP 11.26]]

> [!solution] 答案
> 沒有外力矩，角動量守恆。伸直時要加上兩個重物；收回後重物在轉軸上，只剩她自己的 $3.8\ \mathrm{kg \cdot m^2}$：
> $$
> I_{1} = 5.3\ \mathrm{kg \cdot m^2} + 2(1.8\ \mathrm{kg})(0.68\ \mathrm{m})^{2} = 6.96\ \mathrm{kg \cdot m^2}, \qquad I_{2} = 3.8\ \mathrm{kg \cdot m^2}.
> $$
> $$
> \omega_{2} = \frac{I_{1}}{I_{2}}\,\omega_{1} = \frac{6.96\ \mathrm{kg \cdot m^2}}{3.8\ \mathrm{kg \cdot m^2}}(3.0\ \mathrm{rev/s}) = 5.5\ \mathrm{rev/s}.
> $$

> [!warning] 重物也要算
> 只用 $5.3/3.8$ 會得到 $4.2\ \mathrm{rev/s}$。

### EUP 11.55
題目：[[PHY1 HW Ch11 Questions#EUP 11.55|EUP 11.55]]

![EUP Figure 11.17|280](../Attachments/PHY1%20Ch11%20Fig%2011.17.png)

> [!solution] 答案
> $\vec{v}$ 垂直於半徑、和轉動同向，由 11.40 黏土對轉軸的角動量是 $mvd$；黏上後轉動慣量加 $md^{2}$。轉軸無摩擦，角動量守恆：
> $$
> I\omega + mvd = (I + md^{2})\,\omega_{\mathrm{f}} \implies v = \frac{(I + md^{2})\,\omega_{\mathrm{f}} - I\omega}{md}.
> $$
> - (a) $\omega_{\mathrm{f}} = \tfrac{1}{2}\omega$：$v = \dfrac{\omega(md^{2} - I)}{2md}$。
> - (b) $\omega_{\mathrm{f}} = \omega$：$v = \omega d$，和轉盤在那一點的速率相同。
> - (c) $\omega_{\mathrm{f}} = 2\omega$：$v = \dfrac{\omega(I + 2md^{2})}{md}$。

> [!warning] (a) 不一定做得到
> $v > 0$ 需要 $md^{2} > I$；否則黏土要逆著轉動方向丟。

## 加選：角速度與角加速度向量

### EUP 11.11 and 11.12
題目：[[PHY1 HW Ch11 Questions#EUP 11.11 and 11.12|EUP 11.11 and 11.12]]

> [!solution] 答案
> **11.** $v = 70\ \mathrm{km/h} = 19.44\ \mathrm{m/s}$，$R = 0.31\ \mathrm{m}$，由 (10.3)：
> $$
> \omega = \frac{v}{R} = \frac{19.44\ \mathrm{m/s}}{0.31\ \mathrm{m}} = 63\ \mathrm{rad/s}.
> $$
> 車向北開，車輪頂部向北轉；右手四指沿轉動方向彎曲，大拇指指向**西**（車的左方）。
>
> **12.** 設車速不變。左轉 $90^{\circ}$ 後車向西開，$\vec{\omega}$ 指向車的左方，也就是**南**，大小仍是 $62.7\ \mathrm{rad/s}$。由 (11.1)，
> $$
> \bar{\alpha} = \frac{\lvert \vec{\omega}_{\mathrm{S}} - \vec{\omega}_{\mathrm{W}} \rvert}{\Delta t} = \frac{\sqrt{2}\,(62.7\ \mathrm{rad/s})}{25\ \mathrm{s}} = 3.5\ \mathrm{rad/s^2},
> $$
> 方向是向南的減去向西的，指向東南。

> [!warning] 角速率不變也有角加速度
> $\vec{\omega}$ 只改方向也是改變；兩個 $\vec{\omega}$ 要向量相減，答案不是零。

### EUP 11.13
題目：[[PHY1 HW Ch11 Questions#EUP 11.13|EUP 11.13]]

> [!solution] 答案
> 取 $\vec{\omega}_{1}$ 鉛直向上，$\vec{\omega}_{2}$ 水平。由 (11.1)，$\bar{\vec{\alpha}} = (\vec{\omega}_{2} - \vec{\omega}_{1})/\Delta t$；兩個向量互相垂直。
>
> **(a)** $\lvert \Delta\vec{\omega} \rvert = \sqrt{(60\ \mathrm{rpm})^{2} + (45\ \mathrm{rpm})^{2}} = 75\ \mathrm{rpm} = 7.85\ \mathrm{rad/s}$：
> $$
> \bar{\alpha} = \frac{7.85\ \mathrm{rad/s}}{15\ \mathrm{s}} = 0.52\ \mathrm{rad/s^2}.
> $$
> **(b)** $\Delta\vec{\omega}$ 的水平分量 $60\ \mathrm{rpm}$（沿 $\vec{\omega}_{2}$）、鉛直分量 $-45\ \mathrm{rpm}$：$\tan\varphi = \dfrac{45}{60}$，$\varphi = 37^{\circ}$，在水平之下（$\vec{\omega}_{1}$ 若向下則在水平之上）。

> [!warning] 不是 $(60 - 45)\ \mathrm{rpm}$
> 方向不同的角速度要向量相減。

## 加選：外積

### EUP 11.36
題目：[[PHY1 HW Ch11 Questions#EUP 11.36|EUP 11.36]]

> [!solution] 答案
> $\vec{A} \times \vec{B}$ 沿 $-z$，垂直於 $\vec{B}$，所以 $\vec{B}$ 在 $x$–$y$ 平面上。大小：$AB\sin\theta = A(2A)\sin\theta = A^{2}$，$\sin\theta = \tfrac{1}{2}$，$\theta = 30^{\circ}$ 或 $150^{\circ}$。指向 $-z$：由右手定則，從 $\vec{A}$ **順時針**轉到 $\vec{B}$。$\vec{A}$ 在 $30^{\circ}$，所以 $\vec{B}$ 在
> - $30^{\circ} - 30^{\circ} = 0^{\circ}$：沿 $+x$ 軸；或
> - $30^{\circ} - 150^{\circ} = -120^{\circ}$：從 $x$ 軸逆時針 $240^{\circ}$。

> [!warning] 兩個解
> $\sin\theta = \tfrac{1}{2}$ 有兩個角，兩個方向都滿足條件。

## 加選：直線運動的角動量

### EUP 11.40
題目：[[PHY1 HW Ch11 Questions#EUP 11.40|EUP 11.40]]

> [!solution] 答案
> 以那一點為原點，運動直線為 $y = b$，$\vec{v} = v\hat{\imath}$；質點在 $\vec{r} = x\hat{\imath} + b\hat{\jmath}$。由 (11.3)，
> $$
> \vec{L} = \vec{r} \times m\vec{v} = (x\hat{\imath} + b\hat{\jmath}) \times mv\hat{\imath} = mvb\,(\hat{\jmath} \times \hat{\imath}) = -mvb\hat{k}.
> $$
> 大小 $mvb$，和 $x$ 無關；方向也不變，所以角動量是常數（質點不受力、不受力矩，和 (11.5) 一致）。

### EUP 11.41
題目：[[PHY1 HW Ch11 Questions#EUP 11.41|EUP 11.41]]

![EUP Figure 11.14|520](../Attachments/PHY1%20Ch11%20Fig%2011.14.png)

> [!solution] 答案
> 由 11.40，每輛車對中線上一點的角動量大小是 $mvb$，$b = 2.3\ \mathrm{m}$，$v = 75\ \mathrm{km/h} = 20.83\ \mathrm{m/s}$。圖 11.14 是俯視圖：下方的車在中線下方向右，上方的車在中線上方向左；由右手定則兩者的 $\vec{L}$ 都出紙面，相加：
> $$
> L = 2mvb = 2(1900\ \mathrm{kg})(20.83\ \mathrm{m/s})(2.3\ \mathrm{m}) = 1.8 \times 10^{5}\ \mathrm{kg \cdot m^2/s},
> $$
> 出紙面，也就是鉛直向上（從上方看逆時針）。

## 加選：平均力矩

### EUP 11.37
題目：[[PHY1 HW Ch11 Questions#EUP 11.37|EUP 11.37]]

> [!solution] 答案
> $\vec{r}$ 鉛直、$\vec{v}$ 水平，由 (11.3) 球對肩膀的角動量 $L = mvr = (0.145\ \mathrm{kg})(41\ \mathrm{m/s})(0.59\ \mathrm{m}) = 3.51\ \mathrm{kg \cdot m^2/s}$，停住後為零。設手後退 $d = 3.00\ \mathrm{cm}$ 時等減速，平均速率 $v/2$：
> $$
> \Delta t = \frac{2d}{v} = \frac{2(0.0300\ \mathrm{m})}{41\ \mathrm{m/s}} = 1.46 \times 10^{-3}\ \mathrm{s}.
> $$
> 由 (11.5)，
> $$
> \bar{\tau} = \frac{\lvert \Delta L \rvert}{\Delta t} = \frac{3.51\ \mathrm{kg \cdot m^2/s}}{1.46 \times 10^{-3}\ \mathrm{s}} = 2.4 \times 10^{3}\ \mathrm{N \cdot m}.
> $$

> [!warning] 時間要自己求
> 題目只給停止距離：假設等減速，才能由 $3.00\ \mathrm{cm}$ 求出 $\Delta t$。

## 加選：角動量守恆

### EUP 11.34
題目：[[PHY1 HW Ch11 Questions#EUP 11.34|EUP 11.34]]

> [!solution] 答案
> 冰面無摩擦，溜冰者加球不受鉛直方向的外力矩，角動量守恆。$\omega_{0} = 0.950\ \mathrm{rev/s} = 5.969\ \mathrm{rad/s}$，$I\omega_{0} = 31.70\ \mathrm{kg \cdot m^2/s}$，向上。$\vec{v}$ 垂直於手臂，由 11.40 球的角動量大小 $mvr = (0.146\ \mathrm{kg})(24.7\ \mathrm{m/s})(1.23\ \mathrm{m}) = 4.436\ \mathrm{kg \cdot m^2/s}$；接住後 $I_{\mathrm{f}} = 5.31\ \mathrm{kg \cdot m^2} + (0.146\ \mathrm{kg})(1.23\ \mathrm{m})^{2} = 5.531\ \mathrm{kg \cdot m^2}$。
>
> 設球從他的正前方飛來。他從上方看逆時針轉；由右手定則，打到左手的球角動量向上，打到右手的向下：
> $$
> \omega_{\mathrm{f}} = \frac{I\omega_{0} \pm mvr}{I_{\mathrm{f}}} = \frac{31.70\ \mathrm{kg \cdot m^2/s} \pm 4.436\ \mathrm{kg \cdot m^2/s}}{5.531\ \mathrm{kg \cdot m^2}}.
> $$
> - (a) 左手：$\omega_{\mathrm{f}} = 6.53\ \mathrm{rad/s} = 1.04\ \mathrm{rev/s}$。
> - (b) 右手：$\omega_{\mathrm{f}} = 4.93\ \mathrm{rad/s} = 0.784\ \mathrm{rev/s}$。

> [!warning] 球從哪邊來
> 精簡版題目沒說球的方向；球若從他背後飛來，(a)、(b) 的答案對調。

### EUP 11.47
題目：[[PHY1 HW Ch11 Questions#EUP 11.47|EUP 11.47]]

> [!solution] 答案
> 狗加轉盤不受外力矩，總角動量一直是零：$mR^{2}\omega_{\mathrm{d}} + I\omega_{\mathrm{t}} = 0$；對時間積分，兩者對地轉過的角度滿足 $mR^{2}\theta_{\mathrm{d}} + I\theta_{\mathrm{t}} = 0$。狗相對轉盤走一圈：$\theta_{\mathrm{d}} - \theta_{\mathrm{t}} = 1\ \mathrm{rev}$。消去 $\theta_{\mathrm{t}}$：
> $$
> \theta_{\mathrm{d}} = \frac{I}{I + mR^{2}}(1\ \mathrm{rev}) = \frac{85\ \mathrm{kg \cdot m^2}}{85\ \mathrm{kg \cdot m^2} + (20\ \mathrm{kg})(1.95\ \mathrm{m})^{2}}(1\ \mathrm{rev}) = 0.53\ \mathrm{rev}.
> $$

> [!warning] 轉盤反向轉
> 狗對地只走了約半圈，轉盤反向轉了另外 $0.47$ 圈。

### EUP 11.49
題目：[[PHY1 HW Ch11 Questions#EUP 11.49|EUP 11.49]]

> [!solution] 答案
> 停下的那人受冰面的力作用在他自己的位置，對這一點沒有力矩，系統對這一點的角動量守恆。溜冰者離他 $r_{k} = ks$，$s = \tfrac{11}{7}\ \mathrm{m}$，$k = 0, 1, \dots, 7$；原本都以 $v$ 垂直於隊伍滑行，由 11.40 每人的角動量是 $mvr_{k}$：
> $$
> mv\sum r_{k} = \left(\sum mr_{k}^{2}\right)\omega \implies \omega = \frac{v\sum k}{s\sum k^{2}} = \frac{28v}{140s} = \frac{v}{5s}.
> $$
> 最外面的人離轉軸 $7s = 11\ \mathrm{m}$，速率 $\omega(7s) = 1.4v$，手要提供向心力 $m\omega^{2}(7s)$：
> - 速率：$1.4v \le 9.8\ \mathrm{m/s}$，$v \le 7.0\ \mathrm{m/s}$。
> - 力：$\omega \le \sqrt{\dfrac{300\ \mathrm{N}}{(65\ \mathrm{kg})(11\ \mathrm{m})}} = 0.648\ \mathrm{rad/s}$，$v = 5s\,\omega = (7.857\ \mathrm{m})(0.648\ \mathrm{rad/s}) = 5.1\ \mathrm{m/s}$。
>
> 力的限制較嚴：轉動前的速率最大 $5.1\ \mathrm{m/s}$。

> [!warning] 兩個條件都要檢查
> 只看速率會得到 $7.0\ \mathrm{m/s}$，這時最外面那人手上受 $5.7 \times 10^{2}\ \mathrm{N}$。

### EUP 11.57
題目：[[PHY1 HW Ch11 Questions#EUP 11.57|EUP 11.57]]

> [!solution] 答案
> 設密度不變，物質不增減，所以體積不變；殼的內半徑 $R_{\mathrm{i}} = \tfrac{4}{5}R_{\mathrm{o}}$：
> $$
> R_{\mathrm{o}}^{3} - \left(\tfrac{4}{5}R_{\mathrm{o}}\right)^{3} = R^{3} \implies R_{\mathrm{o}} = \left(\tfrac{125}{61}\right)^{1/3}R = 1.270R.
> $$
> 外表面積變成 $(R_{\mathrm{o}}/R)^{2} = 1.613$ 倍，增加 $61\%$。
>
> 厚球殼 = 半徑 $R_{\mathrm{o}}$ 的實心球挖掉半徑 $R_{\mathrm{i}}$ 的實心球；實心球 $\tfrac{2}{5}MR^{2} = \tfrac{8}{15}\pi\rho R^{5}$：
> $$
> \begin{aligned}
> I_{\mathrm{shell}} &= \tfrac{8}{15}\pi\rho\left(R_{\mathrm{o}}^{5} - R_{\mathrm{i}}^{5}\right) = \tfrac{2}{5}M\,\frac{R_{\mathrm{o}}^{5} - R_{\mathrm{i}}^{5}}{R_{\mathrm{o}}^{3} - R_{\mathrm{i}}^{3}} \\
> &= \tfrac{2}{5}MR_{\mathrm{o}}^{2}\,\frac{1 - (4/5)^{5}}{1 - (4/5)^{3}} = 1.378\left(\tfrac{2}{5}MR_{\mathrm{o}}^{2}\right).
> \end{aligned}
> $$
> 角動量守恆，$I\omega$ 不變，一天的長度 $T = 2\pi/\omega \propto I$：
> $$
> \frac{T_{2}}{T_{1}} = \frac{I_{\mathrm{shell}}}{\tfrac{2}{5}MR^{2}} = 1.378\,(1.270)^{2} = 2.2,
> $$
> 一天變成約 $2.2$ 倍長。

## 加選：角動量守恆與動能的變化

### EUP 11.24
題目：[[PHY1 HW Ch11 Questions#EUP 11.24|EUP 11.24]]

> [!solution] 答案
> 小孩坐上去之前不帶角動量，旋轉木馬自由轉動，角動量守恆。$R = 1.5\ \mathrm{m}$，小孩 $4mR^{2} = 4(25\ \mathrm{kg})(1.5\ \mathrm{m})^{2} = 225\ \mathrm{kg \cdot m^2}$。
>
> **(a)** $\omega_{2} = \dfrac{I\omega_{1}}{I + 4mR^{2}} = \dfrac{(120\ \mathrm{kg \cdot m^2})(0.50\ \mathrm{rev/s})}{345\ \mathrm{kg \cdot m^2}} = 0.17\ \mathrm{rev/s}$。
>
> **(b)** $K = L^{2}/2I$，$L$ 不變，所以 $K_{2} = K_{1}I_{1}/I_{2}$。$\omega_{1} = 0.50\ \mathrm{rev/s} = \pi\ \mathrm{rad/s}$：
> $$
> \begin{aligned}
> K_{1} &= \tfrac{1}{2}(120\ \mathrm{kg \cdot m^2})(\pi\ \mathrm{rad/s})^{2} = 592\ \mathrm{J}, \\
> K_{1} - K_{2} &= (592\ \mathrm{J})\left(1 - \frac{120}{345}\right) = 3.9 \times 10^{2}\ \mathrm{J}.
> \end{aligned}
> $$

### EUP 11.48
題目：[[PHY1 HW Ch11 Questions#EUP 11.48|EUP 11.48]]

![EUP Figure 11.8|200](../Attachments/PHY1%20Ch11%20Fig%2011.8.png)

> [!solution] 答案
> 轉盤無摩擦，沒有鉛直方向的外力矩；系統原本的角動量就是輪子的 $I_{\mathrm{w}}\omega_{\mathrm{w}}$（向上）。倒過來後輪子是 $-I_{\mathrm{w}}\omega_{\mathrm{w}}$，學生和轉盤以 $\Omega$ 轉：
> $$
> \begin{aligned}
> I_{\mathrm{w}}\omega_{\mathrm{w}} &= -I_{\mathrm{w}}\omega_{\mathrm{w}} + (I_{\mathrm{t}} + I_{\mathrm{s}})\Omega \\
> I_{\mathrm{t}} + I_{\mathrm{s}} &= \frac{2I_{\mathrm{w}}\omega_{\mathrm{w}}}{\Omega} = \frac{2(0.22\ \mathrm{kg \cdot m^2})(130\ \mathrm{rpm})}{70\ \mathrm{rpm}} = 0.817\ \mathrm{kg \cdot m^2}.
> \end{aligned}
> $$
> **(a)** $I_{\mathrm{s}} = 0.817\ \mathrm{kg \cdot m^2} - 0.31\ \mathrm{kg \cdot m^2} = 0.507\ \mathrm{kg \cdot m^2}$；圓柱 (10.16) $I_{\mathrm{s}} = \tfrac{1}{2}MR^{2}$，$R = 0.15\ \mathrm{m}$：
> $$
> M = \frac{2I_{\mathrm{s}}}{R^{2}} = \frac{2(0.507\ \mathrm{kg \cdot m^2})}{(0.15\ \mathrm{m})^{2}} = 45\ \mathrm{kg}.
> $$
> **(b)** 輪子的轉速不變，轉動動能也不變；增加的是學生和轉盤的。$\Omega = 70\ \mathrm{rpm} = 7.33\ \mathrm{rad/s}$：
> $$
> W = \tfrac{1}{2}(I_{\mathrm{t}} + I_{\mathrm{s}})\Omega^{2} = \tfrac{1}{2}(0.817\ \mathrm{kg \cdot m^2})(7.33\ \mathrm{rad/s})^{2} = 22\ \mathrm{J}.
> $$

### EUP 11.58
題目：[[PHY1 HW Ch11 Questions#EUP 11.58|EUP 11.58]]

![EUP Figure 11.18|340](../Attachments/PHY1%20Ch11%20Fig%2011.18.png)

> [!solution] 答案
> 兩盤之間的摩擦力矩是內力矩，軸無摩擦，角動量守恆。由 (10.16)：
> $$
> \begin{aligned}
> I_{1} &= \tfrac{1}{2}(0.480\ \mathrm{kg})(0.032\ \mathrm{m})^{2} = 2.458 \times 10^{-4}\ \mathrm{kg \cdot m^2}, \\
> I_{2} &= \tfrac{1}{2}(0.250\ \mathrm{kg})(0.020\ \mathrm{m})^{2} = 5.00 \times 10^{-5}\ \mathrm{kg \cdot m^2}.
> \end{aligned}
> $$
> **(a)**
> $$
> \omega_{\mathrm{f}} = \frac{I_{1}\omega_{1}}{I_{1} + I_{2}} = \frac{(2.458 \times 10^{-4}\ \mathrm{kg \cdot m^2})(180\ \mathrm{rpm})}{2.958 \times 10^{-4}\ \mathrm{kg \cdot m^2}} = 1.5 \times 10^{2}\ \mathrm{rpm}.
> $$
> **(b)** $K = L^{2}/2I$，$L$ 不變，$K_{\mathrm{f}}/K_{\mathrm{i}} = I_{1}/(I_{1} + I_{2})$；損失的比例
> $$
> \frac{I_{2}}{I_{1} + I_{2}} = \frac{5.00 \times 10^{-5}\ \mathrm{kg \cdot m^2}}{2.958 \times 10^{-4}\ \mathrm{kg \cdot m^2}} = 0.17.
> $$

## 加選：從滑動到滾動

### EUP 11.59
題目：[[PHY1 HW Ch11 Questions#EUP 11.59|EUP 11.59]]

![EUP Figure 11.19|440](../Attachments/PHY1%20Ch11%20Fig%2011.19.png)

> [!solution] 答案
> 取地面上的固定點 $O$（球落地的位置）。摩擦力沿地面、通過 $O$ 所在的直線，對 $O$ 沒有力矩；落地後重力和正向力大小相等、在同一條鉛直線上，力矩抵消。所以球對 $O$ 的角動量守恆：自轉的 $I_{\mathrm{cm}}\omega$ 加上質心運動的 $MvR$（11.40，$b = R$）。剛落地 $v = 0$；純滾動時 $v = \omega R$：
>
> **(a)**
> $$
> \tfrac{2}{5}MR^{2}\omega_{0} = \tfrac{2}{5}MR^{2}\omega + MR(\omega R) = \tfrac{7}{5}MR^{2}\omega \implies \omega = \tfrac{2}{7}\omega_{0},
> $$
> 方向和 $\omega_{0}$ 相同。
>
> **(b)** 摩擦力 $\mu_{\mathrm{k}}Mg$ 使質心加速：$a = \mu_{\mathrm{k}}g$，$v = \mu_{\mathrm{k}}gt$。純滾動時 $v = \omega R = \tfrac{2}{7}\omega_{0}R$：
> $$
> t = \frac{2\omega_{0}R}{7\mu_{\mathrm{k}}g}.
> $$

> [!warning] 對接觸線取角動量
> 對質心取，摩擦力有力矩；對地面上的點取，摩擦力的力矩為零，角動量才守恆。

## 加選：進動

### EUP 11.61
題目：[[PHY1 HW Ch11 Questions#EUP 11.61|EUP 11.61]]

![EUP Figure 11.10|340](../Attachments/PHY1%20Ch11%20Fig%2011.10.png)

> [!solution] 答案
> 快速自轉，$\vec{L}$ 沿轉軸、水平，大小 $L$；重力對支點的力矩 $\tau = mgr$，水平且垂直於 $\vec{L}$（圖 11.10）。由 (11.5)，$dt$ 時間內 $d\vec{L} = \vec{\tau}\,dt$ 垂直於 $\vec{L}$，只改方向、不改大小，$\vec{L}$ 在水平面上轉過
> $$
> d\varphi = \frac{\lvert d\vec{L} \rvert}{L} = \frac{\tau\,dt}{L} \implies \Omega = \frac{d\varphi}{dt} = \frac{\tau}{L} = \frac{mgr}{L}.
> $$
> 轉軸跟著 $\vec{L}$ 轉，$\Omega$ 就是進動角速率。

### EUP 11.65 to 11.68
題目：[[PHY1 HW Ch11 Questions#EUP 11.65 to 11.68|EUP 11.65 to 11.68]]

![EUP Figure 11.21|380](../Attachments/PHY1%20Ch11%20Fig%2011.21.png)

> [!solution] 答案
> 圖 11.21 的箭頭指向遠離支點，所以 $\vec{L}$ 沿轉軸指向箭頭那端。$\vec{L}$ 的改變沿 $\vec{\tau} = \vec{r} \times \vec{F}$（$\vec{r}$ 從支點指向施力點），箭頭那端跟著 $\vec{L}$ 移動。取 $x$ 向右（指向箭頭）、$y$ 向上、$z$ 出紙面。
> - **65.** d. $\vec{F}$ 入紙面：$\vec{\tau} \propto \hat{\imath} \times (-\hat{k}) = \hat{\jmath}$，向上。
> - **66.** b. $\vec{F}$ 向上：$\vec{\tau} \propto \hat{\imath} \times \hat{\jmath} = \hat{k}$，出紙面。
> - **67.** d. 左端加重：$\vec{\tau} \propto (-\hat{\imath}) \times (-\hat{\jmath}) = \hat{k}$，箭頭那端持續往出紙面偏，$\vec{L}$ 在水平面上從 $+x$ 轉向 $+z$；轉動向量 $\hat{\imath} \times \hat{k} = -\hat{\jmath}$ 向下，從上方看是順時針。
> - **68.** a. 由 11.61，$\Omega = \tau/L$；$L$ 變大，$\Omega$ 變小。

> [!warning] 不是順著推的方向
> 自轉的陀螺儀，轉軸往力矩的方向偏，和推的方向垂直。

## 加選：數據題

### EUP 11.63
題目：[[PHY1 HW Ch11 Questions#EUP 11.63|EUP 11.63]]

> [!solution] 答案
> 由 (11.5)，力矩是 $L$–$t$ 圖的斜率。五點的最佳擬合直線斜率：
> $$
> \frac{dL}{dt} = -2.92 \times 10^{34}\ \mathrm{kg \cdot m^2/s}\ \text{per yr}.
> $$
> $1\ \mathrm{yr} = 3.156 \times 10^{7}\ \mathrm{s}$：
> $$
> \tau = \frac{-2.92 \times 10^{34}\ \mathrm{kg \cdot m^2/s}}{3.156 \times 10^{7}\ \mathrm{s}} = -9.3 \times 10^{26}\ \mathrm{N \cdot m},
> $$
> 負號表示力矩和 $\vec{L}$ 反向，使脈衝星變慢。
>
> ![EUP 11.63 fit|480](../Attachments/PHY1%20Ch11%20Problem%2011.63%20fit.png)

> [!warning] 課本誤印與多餘數據
> 照表頭把數據當成角動量；轉動慣量 $1.12 \times 10^{38}\ \mathrm{kg \cdot m^2}$ 求力矩用不到。
