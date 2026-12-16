%% unit-summary v1.4 · Stewart Calculus 9e §3.9、§4.1–4.5、§5.1–5.3、§5.5、§6.1、§6.2*、§6.3*、§7.1；CAL1 期末是非選擇題庫；Ch3–6 Review T/F · 2026-12-16 %%

# CAL1 期末考前總整理

範圍：§3.9、§4.1–4.5、§5.1–5.3、§5.5、§6.1、§6.2\*、§6.3\*、§7.1（不考 §5.4、§6.4 之後、§7.2 之後）。只考勾選習題的內容；證明題只有勾選的 7.1.57、7.1.59。

每節三塊：**必背**（定理、公式、條件）→ **題型**（怎麼做）→ **陷阱**（是非題最愛的漏條件）。

## 考前 30 秒清單

> - 先看條件：**連續**？**區間**？**$a \le b$**？**$x>0$**？是非題九成在考漏條件
> - 定積分代換：**上下限一起換**，換完不再換回 $x$
> - 面積、距離、旋轉體半徑：都是「**距離**」，要絕對值或「大減小」
> - 墊圈：$\pi(R^2-r^2)$，不是 $\pi(R-r)^2$
> - 反函數導數：代 $f^{-1}(a)$，不是代 $a$
> - $\ln$ 的對數律要 $x>0$；$\displaystyle\int \frac{1}{x}\,dx = \ln\lvert x\rvert + C$ 不能跨過 0
> - FTC 碰到「被積函數在區間內爆掉」（$\frac{1}{x^2}$、$\sec^2 x$ 過 $\frac{\pi}{2}$）就不能用

---

# Chapter 3

## 3.9 Antiderivatives ★★

**必背**
- $F$ is an antiderivative of $f$ on $I$ if $F'(x)=f(x)$ for all $x$ in $I$.
- **Theorem 1**: If $F$ is an antiderivative of $f$ on an **interval** $I$, then the most general antiderivative of $f$ on $I$ is $F(x)+C$.

> - 定義域不是一個區間 ⇒ 每段各自一個常數
>   ex. $f(x)=x^{-2}$：$F(x)=-\frac{1}{x}+C_1$（$x<0$）、$-\frac{1}{x}+C_2$（$x>0$）
> - $F'=G'$ ⇒ $F-G$ 在**每個區間上**是常數（跨過缺口可以不同）

Table of antidifferentiation formulas

| $f(x)$ | 反導函數 |
| --- | --- |
| $x^n$（$n\ne-1$） | $\frac{x^{n+1}}{n+1}$ |
| $\cos x$ | $\sin x$ |
| $\sin x$ | $-\cos x$ |
| $\sec^2 x$ | $\tan x$ |
| $\sec x\tan x$ | $\sec x$ |

**題型**
1. 求最一般反導函數：先拆成冪次（$\sqrt{x}=x^{1/2}$、$\frac{1}{x^3}=x^{-3}$），分式先除開，再逐項 + $C$
2. 給 $f''$ 和兩個條件：積兩次，兩個常數用兩個條件解
3. 直線運動：$a \to v \to s$，用 $v(0)$ 定第一個常數、$s(0)$ 定第二個
4. 由 $f$ 的圖畫 $F$：$f>0$ 處 $F$ 增、$f$ 的零點是 $F$ 的極值點

**陷阱**
> - 忘了 $+C$；兩個條件只用了一個
> - $\int x^{-1}$ 不能用冪次律（$n\ne-1$）
> - 乘積、商**不能**逐項積：先展開或化簡

---

# Chapter 4 Integrals

## 4.1 Areas and Distances ★★

**必背**

$$A=\lim_{n\to\infty}R_n=\lim_{n\to\infty}\sum_{i=1}^{n} f(x_i)\,\Delta x,\qquad \Delta x=\frac{b-a}{n},\quad x_i=a+i\,\Delta x$$

> - 左端點 $L_n$、右端點 $R_n$、任意樣本點 $x_i^*$ 的極限都一樣（$f$ 連續）
> - $f$ **遞增**：$L_n \le A \le R_n$；遞減反過來（不遞增時 $R_n$ 不一定是上估計）
> - $R_n-L_n=\Delta x\,[f(b)-f(a)]$（任何 $f$ 都成立）
> - 距離（$v\ge0$）$\approx \sum v(t_i)\,\Delta t$

**題型**
1. 把面積寫成 $\lim\sum$（Definition 2 列式）：先寫 $\Delta x$、$x_i$，再寫 $f(x_i)\Delta x$
2. 反推：給 $\lim\sum$，認出 $\Delta x$ 和 $x_i$ ⇒ 讀出 $a,b,f$（答案不唯一，$[1,3]$ 的 $x^2$ = $[0,2]$ 的 $(1+x)^2$）
3. 由表格或圖算 $L_n$、$R_n$ 估計值、上下界

**陷阱**
> - 起點 $a$ 弄丟：$x_i=a+i\Delta x$，不是 $i\Delta x$
> - $\Delta x$ 的分子是區間長 $b-a$

## 4.2 The Definite Integral ★★★

**必背**
- **Definition 2**：$\displaystyle\int_a^b f(x)\,dx=\lim_{n\to\infty}\sum_{i=1}^n f(x_i^*)\,\Delta x$（極限存在、且與樣本點的取法無關時）
- **Theorem 3**：$f$ 在 $[a,b]$ **連續**，或只有**有限個跳躍不連續** ⇒ $f$ 在 $[a,b]$ 可積
- **Theorem 4**：$f$ 可積 ⇒ 可用右端點 $x_i=a+i\Delta x$ 算
- 定積分 = **淨面積**（上方面積 − 下方面積）
- 求和公式：$\sum i=\frac{n(n+1)}{2}$、$\sum i^2=\frac{n(n+1)(2n+1)}{6}$、$\sum i^3=\left[\frac{n(n+1)}{2}\right]^2$、$\sum c=nc$
- Midpoint Rule：$\displaystyle\int_a^b f\approx\Delta x\,[f(\bar{x}_1)+\cdots+f(\bar{x}_n)]$，$\bar{x}_i$ = 第 $i$ 段中點

Properties

$$\int_b^a f=-\int_a^b f,\qquad \int_a^a f=0$$

1. $\int_a^b c\,dx=c(b-a)$
2. $\int_a^b[f+g]=\int_a^b f+\int_a^b g$
3. $\int_a^b cf=c\int_a^b f$（$c$ 是**常數**）
4. $\int_a^b[f-g]=\int_a^b f-\int_a^b g$
5. $\int_a^c f+\int_c^b f=\int_a^b f$（$a,b,c$ **任何順序**都成立）

Comparison Properties（**只在 $a\le b$**）

6. $f(x)\ge0$ ⇒ $\int_a^b f\ge0$
7. $f(x)\ge g(x)$ ⇒ $\int_a^b f\ge\int_a^b g$
8. $m\le f(x)\le M$ ⇒ $m(b-a)\le\int_a^b f\le M(b-a)$

**題型**
1. 用定義（右端點 + 求和公式）算定積分
2. 用幾何（三角形、半圓）算：$\int_0^3\sqrt{9-x^2}\,dx=\frac{9\pi}{4}$
3. 用性質 5 拼湊：給 $\int_0^{10}f$、$\int_0^8 f$，求 $\int_8^{10}f$
4. 用性質 8 估計範圍：先找 $[a,b]$ 上的最大最小值

**陷阱**
> - $\int fg\ne\int f\cdot\int g$；$\int\sqrt{f}\ne\sqrt{\int f}$；$\int x f(x)\,dx\ne x\int f(x)\,dx$
> - $\int_a^b f=0$ ⇏ $f\equiv0$，ex. $f=2x-1$ 在 $[0,1]$（但 $f$ 連續且 $\ge0$ 時就會 $\equiv0$）
> - $f\ge g$ ⇏ $f'\ge g'$
> - $\int_0^2(x-x^3)\,dx=-2$ 是淨面積，不是面積
> - 有跳躍不連續**仍可積**；無限不連續（無界）才不行
> - $\int_3^1 f$ 在 $f\ge0$ 時是**負的**（性質 6 要 $a\le b$）

## 4.3 The Fundamental Theorem of Calculus ★★★

**必背**
- **FTC1**：$f$ 在 $[a,b]$ **連續**，$g(x)=\displaystyle\int_a^x f(t)\,dt$ ⇒ $g$ 在 $[a,b]$ 連續、在 $(a,b)$ 可微，且 $g'(x)=f(x)$
- **FTC2**：$f$ 在 $[a,b]$ **連續**，$F$ 是 $f$ 的任一反導函數 ⇒ $\displaystyle\int_a^b f(x)\,dx=F(b)-F(a)$

配連鎖律（必考）

$$\frac{d}{dx}\int_a^{h(x)} f(t)\,dt=f(h(x))\,h'(x)$$

$$\frac{d}{dx}\int_{k(x)}^{h(x)} f(t)\,dt=f(h(x))\,h'(x)-f(k(x))\,k'(x)\quad\text{（中間拆一個常數）}$$

> - 變數在**下限**：先翻成 $-\int_a^x$，ex. $g(x)=\int_x^3 f(t)\,dt$ ⇒ $g'=-f(x)$
> - $\frac{d}{dx}\int_a^b f(x)\,dx=0$（是常數）
> - FTC2 只要 $f$ 連續，不需要 $f$ 可微，ex. $\int_{-1}^2\lvert x\rvert\,dx$ 可用 $F=\frac{x\lvert x\rvert}{2}$

**題型**
1. 對積分函數微分（上限是 $x^2$、$\sin x$、兩端都是函數）
2. 由 $f$ 的圖判斷 $g(x)=\int_a^x f$：$g'=f$（$f>0$ 處 $g$ 增，$f$ 由正變負處 $g$ 局部極大），$g''=f'$（$f$ 增處 $g$ 凹向上）
3. 用 FTC2 算定積分（先找反導函數）
4. Riemann sum 的極限 → 認成定積分 → 用 FTC2：$\lim\frac{1}{n}\sum\left(\frac{i}{n}\right)^2=\int_0^1x^2\,dx=\frac13$

**陷阱**
> - 忘了乘 $h'(x)$
> - $\int_{-1}^1\frac{1}{x^2}\,dx\ne-2$：被積函數在 0 無限不連續，FTC2 不適用（正的函數積出負的就是破綻）
> - $\int_0^\pi\sec^2x\,dx$、$\int_{\pi/3}^{\pi}\sec x\tan x\,dx$ 跨過 $\frac{\pi}{2}$，同樣不能用

## 4.4 Indefinite Integrals and the Net Change Theorem ★★

**必背**
- $\displaystyle\int f(x)\,dx=F(x)$ means $F'(x)=f(x)$（不定積分是**函數族**，定積分是**數字**）
- **Net Change Theorem**：$\displaystyle\int_a^b F'(x)\,dx=F(b)-F(a)$（$F'$ 連續）
- 位移 $=\int_{t_1}^{t_2}v(t)\,dt$；距離 $=\int_{t_1}^{t_2}\lvert v(t)\rvert\,dt$

不定積分表（加 4.4 的新公式）

| $f(x)$ | $\int f\,dx$ |
| --- | --- |
| $\csc^2x$ | $-\cot x+C$ |
| $\csc x\cot x$ | $-\csc x+C$ |

**題型**
1. 不定積分：化簡後逐項（$\frac{\sin\theta}{\cos^2\theta}=\sec\theta\tan\theta$）
2. 含絕對值的定積分：在零點拆開
3. 直線運動：位移 vs 距離（先解 $v=0$，在零點拆開，負的那段取負號）
4. 變化率問題：給 rate，積分得總變化量

**陷阱**
> - $\int v$ 是位移不是距離，ex. $v=t-1$ 在 $[0,2]$：位移 0、距離 1
> - 位移 = 0 ⇒ 起訖位置相同（中間可能來回）
> - 是非題「$\int_a^b f'(x)[f(x)]^4dx=\frac15[f(x)]^5+C$」錯：左邊是數字

## 4.5 The Substitution Rule ★★★

**必背**
- **Substitution Rule**：$u=g(x)$ 可微、值域是區間 $I$，$f$ 在 $I$ 連續 ⇒ $\displaystyle\int f(g(x))\,g'(x)\,dx=\int f(u)\,du$
- **定積分版（Box 5）**：$g'$ 在 $[a,b]$ 連續、$f$ 在 $u=g(x)$ 的值域連續 ⇒

$$\int_a^b f(g(x))\,g'(x)\,dx=\int_{g(a)}^{g(b)} f(u)\,du$$

- **對稱（Box 6，自擬：課本 p.354 缺頁，照 Stewart 標準敘述）**：$f$ 在 $[-a,a]$ **連續**
  - $f$ 偶函數（$f(-x)=f(x)$）⇒ $\int_{-a}^a f=2\int_0^a f$
  - $f$ 奇函數（$f(-x)=-f(x)$）⇒ $\int_{-a}^a f=0$

**題型**
1. 不定積分代換：$u$ = 內層函數，它的導數（差常數倍）也出現在被積函數
2. 剩下的 $x$ 用 $u$ 表示回來：$\int x\sqrt{2x+1}\,dx$，$u=2x+1$，$x=\frac{u-1}{2}$
3. 定積分代換：**同時換上下限**，直接算到底（或先求不定積分再代 $x$ 的上下限，二選一）
4. 奇偶對稱：$\int_{-2}^2(x^6+1)\,dx=2\int_0^2$；$\int_{-1}^1\frac{\tan x}{1+x^2+x^4}\,dx=0$
5. 證明型：$\int_0^1 x(1-x)^9dx=\int_0^1x^9(1-x)\,dx$（令 $u=1-x$）

**陷阱**
> - 換了 $u$ 卻沒換上下限，或 $x$、$u$ 混在同一個積分裡
> - 常數倍弄反：$du=2x\,dx$ ⇒ $x\,dx=\frac12du$
> - 奇函數積分為 0 要**連續**，ex. $\frac{1}{x^3}$ 在 $[-1,1]$ 不可積

---

# Chapter 5 Applications of Integration

## 5.1 Areas Between Curves ★★

**必背**

$$A=\int_a^b\lvert f(x)-g(x)\rvert\,dx\qquad\text{（$f\ge g$ 時就是 $\int_a^b[f-g]\,dx$）}$$

$$A=\int_c^d\left[x_R-x_L\right]dy\qquad\text{（對 $y$：右減左）}$$

**題型（步驟）**
1. 解交點（上下限）
2. 判斷誰在上（代一個測試點）
3. 曲線交叉 ⇒ 在交點拆開，各段「上減下」
4. 左右邊界各是一條曲線、上下邊界要拆段 ⇒ 改對 $y$ 積（ex. $y=x-1$ 與 $y^2=2x+6$：對 $y$ 一個積分，對 $x$ 要拆兩塊，面積 18）

**陷阱**
> - $\int(f-g)$ 在交叉時會互相抵銷，ex. $\sin x$、$\cos x$ 在 $[0,\frac{\pi}{2}]$：$\int(\cos x-\sin x)=0$，真面積 $2\sqrt2-2$
> - 對 $y$ 積分時邊界要寫成 $x=\cdots$

## 5.2 Volumes ★

**必背**
- **Definition of Volume**：$A(x)$ 連續（截面積）⇒ $V=\displaystyle\int_a^b A(x)\,dx$
- 旋轉體（截面**垂直**於旋轉軸）：
  - 圓盤 disk：$A=\pi R^2$
  - 墊圈 washer：$A=\pi\left(R_{\text{out}}^2-R_{\text{in}}^2\right)$
- 半徑 = 到**旋轉軸**的距離：繞 $y=k$ ⇒ $R=\lvert f(x)-k\rvert$；繞 $x=h$ ⇒ $R=\lvert x(y)-h\rvert$

**題型**
1. 繞 $x$ 軸（或水平線）⇒ 對 $x$ 積；繞 $y$ 軸（或垂直線）⇒ 對 $y$ 積
2. 繞非座標軸：外、內半徑都要減掉軸的位置（繞 $x=6$：$R=6-y^2$）
3. 非旋轉體：底在區域上、截面是正方形 $A=s^2$、正三角形 $A=\frac{\sqrt3}{4}s^2$、半圓 $A=\frac{\pi}{8}s^2$（$s$ = 截面邊長或直徑）

**陷阱**
> - $\pi(R-r)^2\ne\pi(R^2-r^2)$（最常考）
> - 積分變數要**垂直**於旋轉軸（截面法）

## 5.3 Volumes by Cylindrical Shells ★

**必背**

$$V=\int_a^b 2\pi x\,f(x)\,dx\qquad\text{（$y=f(x)\ge0$ 下方，$0\le a<b$，繞 $y$ 軸）}$$

一般式：$V=\int 2\pi\,(\text{半徑})(\text{高})\,d(\cdot)$，半徑 = 到旋轉軸距離，積分變數**平行**於旋轉軸

| 繞 | 圓盤／墊圈 | 殼層 |
| --- | --- | --- |
| $x$ 軸、水平線 | $dx$ | $dy$ |
| $y$ 軸、垂直線 | $dy$ | $dx$ |

**題型**
1. 繞 $y$ 軸但 $x$ 很難用 $y$ 表示（$y=2x^2-x^3$）⇒ 殼層
2. 繞 $x=h$：半徑 $\lvert x-h\rvert$（繞 $x=-2$ 用 $x+2$；繞 $x=6$ 用 $6-x$）
3. 同一題兩種方法列式（選擇題常考「哪些式子都對」）

**陷阱**
> - 殼半徑寫成 $x$ 但軸不是 $y$ 軸
> - 高 = 上減下（區域在兩曲線之間時）

## 5.5 Average Value of a Function ★★

**必背**

$$f_{\text{ave}}=\frac{1}{b-a}\int_a^b f(x)\,dx$$

- **Mean Value Theorem for Integrals**：$f$ 在 $[a,b]$ **連續** ⇒ 存在 $c\in[a,b]$ 使 $f(c)=f_{\text{ave}}$，即 $\int_a^b f=f(c)(b-a)$

**題型**
1. 求 $f_{\text{ave}}$
2. 求 $c$：解 $f(c)=f_{\text{ave}}$，只留在 $[a,b]$ 裡的解（可能不只一個，ex. $1+x^2$ 在 $[-1,2]$：$c=\pm1$）
3. 已知 $\int$ 求平均：$\int_2^5 f=12$ ⇒ $f_{\text{ave}}=4$

**陷阱**
> - $f_{\text{ave}}\ne\frac{f(a)+f(b)}{2}$
> - $c$ 是 $x$ 值，不是 $f_{\text{ave}}$
> - 沒有連續就不保證有 $c$（跳躍函數可以從不等於平均值）

---

# Chapter 6 Inverse Functions

## 6.1 Inverse Functions and Their Derivatives ★★★

**必背**
- **Definition 1**：$f$ is one-to-one if $x_1\ne x_2$ ⇒ $f(x_1)\ne f(x_2)$；Horizontal Line Test
- **Definition 2**：$f^{-1}(y)=x\iff f(x)=y$；$f^{-1}$ 的定義域 = $f$ 的值域，值域 = $f$ 的定義域
- Cancellation：$f^{-1}(f(x))=x$（$x$ 在 $f$ 定義域）、$f(f^{-1}(y))=y$（$y$ 在 $f^{-1}$ 定義域）
- 圖形對 $y=x$ 對稱
- **Theorem 6**：$f$ one-to-one 且在**區間**上連續 ⇒ $f^{-1}$ 連續
- **Theorem 7**：$f$ one-to-one、可微，且 $f'(f^{-1}(a))\ne0$ ⇒

$$(f^{-1})'(a)=\frac{1}{f'\!\left(f^{-1}(a)\right)}$$

> - $f^{-1}\ne\frac{1}{f}$（$-1$ 不是指數）
> - 在區間上遞增（或遞減）⇒ one-to-one；$f'>0$ 在區間上 ⇒ one-to-one
> - one-to-one ⇏ 整個定義域單調，ex. $\frac1x$

**題型**
1. 判斷 one-to-one：水平線、或 $f'$ 恆正／恆負
2. 求 $f^{-1}$ 公式：$y=f(x)$ 解出 $x$，再把 $x,y$ 互換
3. $(f^{-1})'(a)$：先找 $b$ 使 $f(b)=a$（試 $0,\pm1,\pm2$），答案 $\frac{1}{f'(b)}$
   ex. $f=x^3+x+1$：$f(1)=3$ ⇒ $(f^{-1})'(3)=\frac{1}{f'(1)}=\frac14$
4. 給表格或圖讀 $f^{-1}$ 的值

**陷阱**
> - 代錯點：$\frac{1}{f'(a)}$ ✗，要 $\frac{1}{f'(f^{-1}(a))}$
> - 限定定義域才 one-to-one，ex. $x^2$ 在 $[-1,2]$ 不是

## 6.2\* The Natural Logarithmic Function ★★★

**必背**
- **Definition**：$\displaystyle\ln x=\int_1^x\frac{1}{t}\,dt$，$x>0$
- $\ln1=0$；$0<x<1$ ⇒ $\ln x<0$；$x>1$ ⇒ $\ln x>0$
- **Laws of Logarithms**（$x,y>0$，$r$ 有理數）：$\ln(xy)=\ln x+\ln y$、$\ln\frac{x}{y}=\ln x-\ln y$、$\ln(x^r)=r\ln x$
- 導數：$\dfrac{d}{dx}\ln x=\dfrac1x$；$\dfrac{d}{dx}\ln u=\dfrac{1}{u}\dfrac{du}{dx}$；$\dfrac{d}{dx}\ln\lvert x\rvert=\dfrac1x$（$x\ne0$）
- 性質：在 $(0,\infty)$ 遞增（$\frac1x>0$）、凹向下（$-\frac{1}{x^2}<0$）
- 極限：$\lim_{x\to\infty}\ln x=\infty$、$\lim_{x\to0^+}\ln x=-\infty$ ⇒ 值域 $\mathbb{R}$
- $e$ 定義為 $\ln e=1$ 的那個數
- 積分：$\displaystyle\int\frac{1}{x}\,dx=\ln\lvert x\rvert+C$（**不含 0 的區間**）；$\int\tan x\,dx=\ln\lvert\sec x\rvert+C$；$\int\cot x\,dx=\ln\lvert\sin x\rvert+C$

**題型**
1. 用對數律展開／合併
2. 對 $\ln(\cdots)$ 微分：先用對數律拆開再微分比較快
3. **Logarithmic differentiation**（步驟）：兩邊取 $\ln\lvert\cdot\rvert$ → 用對數律拆 → 隱微分 → 乘回 $y$
4. $\int\frac{g'(x)}{g(x)}\,dx=\ln\lvert g(x)\rvert+C$（分子是分母的導數），ex. $\int\frac{x}{x^2+1}\,dx=\frac12\ln(x^2+1)+C$
5. $\ln$ 的圖形、極限、單調、凹性

**陷阱**
> - $\ln(a+b)\ne\ln a+\ln b$
> - $\ln(x^2)=2\ln x$ 只在 $x>0$；$x\ne0$ 時是 $2\ln\lvert x\rvert$（但 $\frac{d}{dx}\ln(x^2)=\frac2x$ 對所有 $x\ne0$ 都對）
> - $\int_{-1}^2\frac{dx}{x}$ 不存在（跨過 0）
> - $(\ln10)'=0$（常數）
> - $\frac{\ln x}{\ln y}\ne\ln\frac{x}{y}$

## 6.3\* The Natural Exponential Function ★★★

**必背**
- **Definition**：$e^x=y\iff\ln y=x$（$\exp$ 是 $\ln$ 的反函數）
- Cancellation：$e^{\ln x}=x$（**$x>0$**）、$\ln(e^x)=x$（**所有 $x$**）
- 性質：定義域 $\mathbb{R}$、值域 $(0,\infty)$（$e^x>0$ 恆成立）、遞增、凹向上
- 極限：$\lim_{x\to-\infty}e^x=0$、$\lim_{x\to\infty}e^x=\infty$
- 指數律：$e^{x+y}=e^xe^y$、$e^{x-y}=\frac{e^x}{e^y}$、$(e^x)^r=e^{rx}$
- 導數與積分：$\dfrac{d}{dx}e^x=e^x$、$\dfrac{d}{dx}e^u=e^u\dfrac{du}{dx}$、$\displaystyle\int e^x\,dx=e^x+C$

**題型**
1. 解方程：$e^{5-3x}=10$ ⇒ 兩邊取 $\ln$；$\ln x=3$ ⇒ 兩邊取 $e$
2. 極限：$\lim\frac{e^{2x}}{e^{2x}+1}$ 上下同除最大項；單側 $e^{1/x}$（$0^+$ ⇒ $\infty$、$0^-$ ⇒ 0）
3. 微分（連鎖律）、極值與凹性（ex. $xe^{-x}$：$f'=e^{-x}(1-x)$，最大值 $\frac1e$ 在 $x=1$）
4. 代換積分：$\int x^2e^{x^3}\,dx=\frac13e^{x^3}+C$；$\int\frac{e^{1/x}}{x^2}\,dx=-e^{1/x}+C$

**陷阱**
> - $e^{\ln x}=x$ 對負的 $x$ 不成立（$\ln x$ 沒定義）
> - 連鎖律漏負號：$(e^{1/x})'=-\frac{e^{1/x}}{x^2}$
> - 跨過不連續點比大小，ex. $e^{1/x}$ 在兩段各自遞減，但 $f(-1)<f(1)$

---

# Chapter 7 Techniques of Integration

## 7.1 Integration by Parts ★★

**必背**

$$\int u\,dv=uv-\int v\,du$$

$$\int_a^b f(x)g'(x)\,dx=\Big[f(x)g(x)\Big]_a^b-\int_a^b g(x)f'(x)\,dx$$

- 選 $u$：**微分後變簡單**；$dv$：**積得出來**

**題型**
1. 多項式 × $e^x$ / $\sin$ / $\cos$：$u$ = 多項式，做到多項式消失（$x^2$ 要兩次）
2. $\ln x$ 單獨：$u=\ln x$、$dv=dx$ ⇒ $\int\ln x\,dx=x\ln x-x+C$（$\int_1^e\ln x\,dx=1$）
3. $e^{ax}\sin bx$ 類：分部兩次，回到原積分 $I$ ⇒ 移項解 $I$（$\int e^x\sin x\,dx=\frac12e^x(\sin x-\cos x)+C$）
4. 先代換再分部：$\int\sin\sqrt{x}\,dx$（令 $t=\sqrt x$）
5. **降次公式（reduction formula）**：$\displaystyle\int\sin^nx\,dx=-\frac1n\cos x\sin^{n-1}x+\frac{n-1}{n}\int\sin^{n-2}x\,dx$
   - 定積分版：$\displaystyle\int_0^{\pi/2}\sin^nx\,dx=\frac{n-1}{n}\int_0^{\pi/2}\sin^{n-2}x\,dx$（$n\ge2$）
   - $\int_0^{\pi/2}\sin^2x=\frac{\pi}{4}$、$\int_0^{\pi/2}\sin^3x=\frac23$；偶數次最後到 $\int dx$，奇數次到 $\int\sin x\,dx$
6. 證明降次公式（勾選的 7.1.57、7.1.59）：一般做法是 $u$ = 次方部分降一次、$dv$ = 剩下能積的部分，分部後整理出 $n-1$ 次的積分（**題目原文我沒能對照課本確認，考前請自己翻一下這兩題**）

**陷阱**
> - $u$、$dv$ 選反會越積越難（$u=\sin x$、$dv=x\,dx$ ✗）
> - 定積分版 $uv$ 也要代上下限
> - 分部兩次時第二次 $u$ 要選同一類，不然會繞回 $0=0$

---

# 跨節重點

## 變數代換 vs 分部積分

| 長相 | 用 | 例 |
| --- | --- | --- |
| 有「內層函數」，而它的導數（差常數倍）也在外面 | 代換 | $\int x\cos(x^2)\,dx$、$\int\frac{\ln x}{x}\,dx$、$\int\tan x\,dx$ |
| 分子是分母的導數 | 代換 → $\ln\lvert u\rvert$ | $\int\frac{2x+1}{x^2+x}\,dx$ |
| 兩種不相干的函數相乘（多項式 × 指數／三角） | 分部 | $\int xe^{x}\,dx$、$\int x\sin x\,dx$ |
| 只有 $\ln x$ | 分部（$dv=dx$） | $\int\ln x\,dx$、$\int x^2\ln x\,dx$ |
| 指數 × 三角 | 分部兩次解 $I$ | $\int e^x\cos x\,dx$ |
| 根號裡是 $x$ 的一次式 | 代換 $u$ = 根號內，剩下的 $x$ 用 $u$ 表示 | $\int x\sqrt{x+1}\,dx$ |

判斷順序：能直接查表？→ 能代換（找內層 + 它的導數）？→ 再考慮分部 → 都不行就先代換再分部。

## 定積分代換換上下限

$$\int_0^2 x(x^2+1)^3\,dx\overset{u=x^2+1}{=}\frac12\int_1^5u^3\,du=\frac12\cdot\frac{u^4}{4}\Big|_1^5=78$$

> - $x=0\to u=1$、$x=2\to u=5$：一換變數，上下限立刻跟著換
> - 換完的積分**不要**再代 $x$ 的上下限
> - 上下限可能變成上 < 下（$u=1-x$），照寫，或用 $-\int$ 翻回來

## 「連續」到處都是條件

| 定理 | 要什麼 |
| --- | --- |
| 可積（Thm 3） | 連續，或有限個跳躍 |
| FTC1、FTC2 | $f$ 在 $[a,b]$ 連續 |
| 代換定積分 | $g'$ 連續、$f$ 在 $g$ 值域連續 |
| 奇偶對稱 | $f$ 在 $[-a,a]$ 連續 |
| 積分均值定理 | $f$ 在 $[a,b]$ 連續 |
| 反函數連續（Thm 6） | 在區間上連續且 one-to-one |
| 反函數導數（Thm 7） | 可微、$f'(f^{-1}(a))\ne0$ |
| $\ln$ 對數律、$e^{\ln x}=x$ | $x>0$ |
| 最一般反導函數 $F+C$ | 在區間上 |

## 「單一壞點」反例庫（是非題專用）

> - $\frac{1}{x^2}$、$\frac{1}{x^3}$ 在 0：無界，不可積、FTC 不能用、奇函數積分不是 0
> - $\sec^2x$、$\sec x\tan x$ 在 $\frac{\pi}{2}$：同上
> - $\frac1x$：one-to-one 但不單調；$\int\frac{dx}{x}$ 不能跨 0
> - 跳躍函數：可積，但積分均值定理的 $c$ 可能不存在
> - $x^{-2}$ 的反導函數：兩段各自的常數

---

# 一頁速查表

| 節 | 一定要會的式子 | 一定要記的條件 |
| --- | --- | --- |
| 3.9 | $\int x^n=\frac{x^{n+1}}{n+1}+C$ | $n\ne-1$；$+C$ 只在區間上 |
| 4.1 | $A=\lim\sum f(a+i\Delta x)\Delta x$，$\Delta x=\frac{b-a}{n}$ | 遞增時 $L_n\le A\le R_n$ |
| 4.2 | 性質 1–8、$\sum i$、$\sum i^2$、$\sum i^3$ | 比較性質要 $a\le b$；跳躍仍可積 |
| 4.3 | $\frac{d}{dx}\int_a^{h(x)}f=f(h(x))h'(x)$；$\int_a^bf=F(b)-F(a)$ | $f$ 連續 |
| 4.4 | 位移 $\int v$、距離 $\int\lvert v\rvert$ | 不定 = 函數族、定 = 數字 |
| 4.5 | $\int_a^bf(g)g'=\int_{g(a)}^{g(b)}f(u)\,du$；奇 0、偶 $2\int_0^a$ | 換上下限；對稱要連續 |
| 5.1 | $\int\lvert f-g\rvert\,dx$；$\int(x_R-x_L)\,dy$ | 交叉處拆開 |
| 5.2 | $\pi\int(R^2-r^2)$ | 不是 $(R-r)^2$；截面垂直於軸 |
| 5.3 | $2\pi\int(\text{半徑})(\text{高})$ | 半徑到軸的距離；變數平行於軸 |
| 5.5 | $f_{\text{ave}}=\frac{1}{b-a}\int_a^bf$；$f(c)=f_{\text{ave}}$ | MVT 要連續 |
| 6.1 | $(f^{-1})'(a)=\frac{1}{f'(f^{-1}(a))}$ | 代 $f^{-1}(a)$；$f'\ne0$ |
| 6.2\* | $\ln x=\int_1^x\frac{dt}{t}$；$(\ln\lvert x\rvert)'=\frac1x$；$\int\frac{dx}{x}=\ln\lvert x\rvert$ | 對數律要 $x>0$；不跨 0 |
| 6.3\* | $(e^u)'=e^uu'$；$e^{\ln x}=x$、$\ln e^x=x$ | 前者 $x>0$、後者全部 |
| 7.1 | $\int u\,dv=uv-\int v\,du$；$\sin^n$ 降次 | $u$ 選微分後變簡單的 |

## 自擬或未能對照課本的地方
- §4.5 奇偶對稱（Box 6）：課本掃描缺 p.354，照 Stewart 標準敘述寫的
- §7.1.57、7.1.59 的題目原文：沒有對照到，只寫了降次公式證明的一般做法
- 5.2 非旋轉體的截面積公式（正方形、正三角形、半圓）、7.1 的 $e^x\sin x$ 結果、5.1/5.2/5.3/6.x 的例題數字：照 Stewart 9e 標準內容與昨晚題庫，沒有逐頁翻掃描
