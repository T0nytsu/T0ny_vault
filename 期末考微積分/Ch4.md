

**Part A — Chapter 4 Integrals**

本批共 **38 題是非題＋14 題選擇題**，包含考試範圍內全部 18 題 Chapter 4 Review True-False 原題。

|Section|主題|優先級|是非題|選擇題|
|---|---|---|--:|--:|
|§4.1|The Area and Distance Problems|★★|5|2|
|§4.2|The Definite Integral|★★★|15|3|
|§4.3|The Fundamental Theorem of Calculus|★★★|8|4|
|§4.4|Indefinite Integrals and the Net Change Theorem|★★|4|2|
|§4.5|The Substitution Rule|★★★|6|3|
|**合計**|||**38**|**14**|

建議作答時間 **55–65 分鐘**。選擇題依照老師的給分方式，必須完全選對才計分。

---

# §4.1 The Area and Distance Problems ★★

### 是非題

**Respond with true (T) or false (F) to each of the following statements.**

____ **T1.** If \(f\) is continuous, nonnegative, and increasing on \([a,b]\), then the left endpoint approximation underestimates the area under the graph of \(f\) and the right endpoint approximation overestimates it.

____ **T2.** If the left and right endpoint approximations to the area under the graph of a continuous nonnegative function are equal for some positive integer \(n\), then both approximations give the exact area.

____ **T3.** The right endpoint approximation to the area under the curve \(y=x^2\) from \(x=0\) to \(x=1\) with four subintervals of equal width is \(\dfrac{15}{32}\).

____ **T4.** If \(f\) is continuous and nonnegative on \([a,b]\), then the left endpoint approximation is always a lower sum.

____ **T5.** If \(f\) is continuous and nonnegative on \([a,b]\), then the limit of the approximating sums is the same no matter how the sample points are chosen in the subintervals.

### 選擇題

**Write the letter(s) of all correct choices in the blank. A problem may have more than one correct choice; full credit requires exactly the correct set.**

#### ____ M1.

Consider the following limit.

\[ \lim_{n\to\infty} \sum_{i=1}^{n} \left(1+\frac{2i}{n}\right)^2\frac{2}{n} \]

Which of the following choices of \(f\) and \([a,b]\) give this limit as the limit of right endpoint approximations to the area under the graph of \(f\)?

- A. \(f(x)=x^2\), \([a,b]=[1,3]\).
- B. \(f(x)=2(1+2x)^2\), \([a,b]=[0,1]\).
- C. \(f(x)=x^2\), \([a,b]=[0,2]\).
- D. \(f(x)=(1+x)^2\), \([a,b]=[0,2]\).

#### ____ M2.

The velocity \(v(t)\) of a car is an increasing continuous function of time. Some values of \(v(t)\) are given in the following table.

|\(t\) (s)|0|2|4|6|8|
|---|--:|--:|--:|--:|--:|
|\(v(t)\) (m/s)|3|5|8|9|11|

Which of the following are true regarding the distance traveled during the first 8 seconds?

- A. The left endpoint approximation with four subintervals is \(50\) m.
- B. The right endpoint approximation with four subintervals is \(33\) m.
- C. The midpoint approximation with two subintervals is \(56\) m.
- D. The exact distance traveled must be \(58\) m.

---

# §4.2 The Definite Integral ★★★

### 是非題

____ **T6.** If \(f\) and \(g\) are continuous on \([a,b]\), then

\[ \int_a^b[f(x)+g(x)]\,dx =\int_a^b f(x)\,dx+\int_a^b g(x)\,dx \]

____ **T7.** If \(f\) and \(g\) are continuous on \([a,b]\), then

\[ \int_a^b[f(x)g(x)]\,dx =\left(\int_a^b f(x)\,dx\right) \left(\int_a^b g(x)\,dx\right) \]

____ **T8.** If \(f\) is continuous on \([a,b]\), then

\[ \int_a^b5f(x)\,dx=5\int_a^b f(x)\,dx \]

____ **T9.** If \(f\) is continuous on \([a,b]\), then

\[ \int_a^b xf(x)\,dx=x\int_a^b f(x)\,dx \]

____ **T10.** If \(f\) is constant on \([0,1]\) and \(g\) is continuous on \([0,1]\), then

\[ \int_0^1 f(x)g(x)\,dx =\left(\int_0^1 f(x)\,dx\right) \left(\int_0^1 g(x)\,dx\right). \]

____ **T11.** If \(f\) is continuous on \([a,b]\) and \(f(x)\geq0\), then

\[ \int_a^b\sqrt{f(x)}\,dx =\sqrt{\int_a^b f(x)\,dx} \]

____ **T12.**

\[ \int_a^b f(x)\,dx=\int_a^b f(z)\,dz \]

____ **T13.** If \(\displaystyle\int_0^1f(x)\,dx=0\), then \(f(x)=0\) for \(0\leq x\leq1\).

____ **T14.** If \(f\) and \(g\) are continuous and \(f(x)\geq g(x)\) for \(a\leq x\leq b\), then

\[ \int_a^b f(x)\,dx\geq\int_a^b g(x)\,dx \]

____ **T15.**

\[ \int_\pi^{2\pi}\frac{\sin x}{x}\,dx =\int_\pi^{3\pi}\frac{\sin x}{x}\,dx +\int_{3\pi}^{2\pi}\frac{\sin x}{x}\,dx \]

____ **T16.** \(\displaystyle\int_0^2(x-x^3)\,dx\) represents the area under the curve \(y=x-x^3\) from \(x=0\) to \(x=2\).

____ **T17.** If \(f\) has a discontinuity at \(0\), then \(\displaystyle\int_{-1}^1 f(x)\,dx\) does not exist.

____ **T18.** The area of the region between the curve \(y=x-x^3\) and the \(x\)-axis from \(x=0\) to \(x=2\) is

\[ \int_0^1(x-x^3)\,dx-\int_1^2(x-x^3)\,dx. \]

____ **T19.** If \(f\) is continuous on \([0,1]\), \(f(x)\geq0\) for all \(x\in[0,1]\), and \(\displaystyle\int_0^1f(x)\,dx=0\), then \(f(x)=0\) for all \(x\in[0,1]\).

____ **T20.** If \(f\) is continuous on \([-1,1]\) except for a jump discontinuity at \(0\), then \(\displaystyle\int_{-1}^1f(x)\,dx\) exists.

### 選擇題

#### ____ M3.

Suppose that \(f\) is continuous on \([-1,2]\) and

\[ -1\leq f(x)\leq3 \]

for all \(x\in[-1,2]\). Which of the following must be true?

- A. \(\displaystyle\left|\int_{-1}^2f(x)\,dx\right|\leq3\).
- B. \(\displaystyle\int_{-1}^2f(x)\,dx\leq9\).
- C. \(\displaystyle\int_{-1}^2f(x)\,dx\geq-3\).
- D. \(\displaystyle\int_{-1}^2[f(x)]^2\,dx\leq9\).

#### ____ M4.

Let \(f(x)=x-1\). Which of the following are true?

- A. \(\displaystyle\int_0^3f(x)\,dx=\frac52\).
- B. \(\displaystyle\int_3^0f(x)\,dx=-\frac32\).
- C. \(\displaystyle\left|\int_0^3f(x)\,dx\right|=\int_0^3|f(x)|\,dx\).
- D. The area of the region between the graph of \(f\) and the \(x\)-axis on \([0,3]\) is \(\dfrac52\).

#### ____ M5.

Which of the following functions satisfy the sufficient conditions for integrability stated in Section 4.2 on the interval \([-1,1]\)?

- A. \(f(x)=|x|\).
    
- B. \(\displaystyle f(x)= \begin{cases} \dfrac1{x^2},&x\neq0,\\ 0,&x=0. \end{cases}\)
    
- C. \(\displaystyle f(x)= \begin{cases} \sin(1/x),&x\neq0,\\ 0,&x=0. \end{cases}\)
    
- D. \(\displaystyle f(x)= \begin{cases} -1,&x<0,\\ 1,&x\geq0. \end{cases}\)
    

---

# §4.3 The Fundamental Theorem of Calculus ★★★

### 是非題

____ **T21.** If \(f'\) is continuous on \([1,3]\), then \(\displaystyle\int_1^3f'(v)\,dv=f(3)-f(1)\).

____ **T22.** If \(f\) is continuous on \([a,b]\), then

\[ \frac{d}{dx}\left(\int_a^b f(x)\,dx\right)=f(x) \]

____ **T23.** All continuous functions have antiderivatives.

____ **T24.**

\[ \int_{-2}^1\frac1{x^4}\,dx=-\frac38 \]

____ **T25.** If \(f\) is continuous on \([a,b]\) and \(g(x)=\displaystyle\int_a^x f(t)\,dt\), then \(g\) is continuous on \([a,b]\) and differentiable on \((a,b)\), and \(g'(x)=f(x)\) for \(a<x<b\).

____ **T26.** If \(f\) is continuous on \(\mathbb R\), then

\[ \frac{d}{dx}\left(\int_0^{x^2}f(t)\,dt\right) =f(x^2). \]

____ **T27.**

\[ \int_{-2}^{-1}\frac1{x^4}\,dx=\frac7{24}. \]

____ **T28.** If \(f\) is continuous on \([-1,1]\) except for a jump discontinuity at \(0\), then the function

\[ g(x)=\int_{-1}^x f(t)\,dt \]

is differentiable at \(x=0\).

### 選擇題

#### ____ M6.

Which of the following choices of \(f\) and \(F\) satisfy all the hypotheses of Part 2 of the Fundamental Theorem of Calculus on \([-1,1]\), where \(F\) is to be an antiderivative of \(f\)?

- A. \(f(x)=\dfrac1{x^2}\), \(F(x)=-\dfrac1x\).
    
- B. \(f(x)=|x|\), \(F(x)=\dfrac{x^2}{2}\).
    
- C. \(f(x)=x\), \(F(x)=\dfrac{x^2}{2}+5\).
    
- D. \(f(x)=2x\), \(\displaystyle F(x)= \begin{cases} x^2,&x\neq0,\\ 1,&x=0. \end{cases}\)
    

#### ____ M7.

Let

\[ g(x)=\int_0^x f(t)\,dt, \]

where \(f(t)=t(t-2)^2(t-3)\) for all \(t\in\mathbb R\).

Which of the following are true?

- A. \(g\) has a local maximum at \(x=0\).
- B. \(g\) has a local minimum at \(x=2\).
- C. \(g\) has a local minimum at \(x=3\).
- D. \(g(3)>0\).

#### ____ M8.

Suppose that

\[ g(x)=\int_{x^2}^{2x}\sqrt{1+t^2}\,dt. \]

Which of the following are true?

- A. \(g(2)=0\).
- B. \(g'(x)=2\sqrt{1+4x^2}-2x\sqrt{1+x^4}\).
- C. \(g'(1)=\sqrt5-\sqrt2\).
- D. \(g'(0)=2\).

#### ____ M9.

Suppose that \(f\) is continuous on \(\mathbb R\), \(F\) is an antiderivative of \(f\), \(F(1)=-2\), and \(F(3)=5\). Let

\[ g(x)=\int_1^x f(t)\,dt. \]

Which of the following must be true?

- A. \(g(x)=F(x)\) for all \(x\).
- B. \(g(x)=F(x)+2\) for all \(x\).
- C. \(g(3)=7\).
- D. \(g'(3)=5\).

---

# §4.4 Indefinite Integrals and the Net Change Theorem ★★

### 是非題

____ **T29.** If \(v(t)\) is the velocity at time \(t\) of a particle moving along a line, then \(\displaystyle\int_a^b v(t)\,dt\) is the distance traveled during the time period \(a\leq t\leq b\).

____ **T30.** If \(v(t)\) is the continuous velocity of a particle moving along a straight line and \(v(t)\geq0\) for \(a\leq t\leq b\), then the distance traveled during this time period is \(\displaystyle\int_a^b v(t)\,dt\).

____ **T31.** On the interval \(\left(-\dfrac\pi2,\dfrac\pi2\right)\), the indefinite integral \(\displaystyle\int\sec^2x\,dx\) represents the family of functions \(\tan x+C\), where \(C\) is an arbitrary constant.

____ **T32.** If \(v'\) is continuous on \([0,2]\), then

\[ \int_0^2v'(t)\,dt=v(2). \]

### 選擇題

#### ____ M10.

A particle moves along a straight line with velocity

\[ v(t)=t^2-t-6 \]

measured in meters per second. Which of the following are true for the time interval \(1\leq t\leq4\)?

- A. The displacement of the particle is \(-\dfrac92\) m.
- B. The total distance traveled is \(\dfrac92\) m.
- C. The particle changes direction at \(t=3\).
- D. The total distance traveled is \(\dfrac{61}{6}\) m.

#### ____ M11.

Which of the following functions are antiderivatives of

\[ f(x)=\frac{\cos x}{\sin^2x} \]

on the interval \((0,\pi)\)?

- A. \(F(x)=\cot x\).
- B. \(F(x)=-\csc x\).
- C. \(F(x)=\csc x\).
- D. \(F(x)=\dfrac{\sin x-1}{\sin x}\).

---

# §4.5 The Substitution Rule ★★★

### 是非題

____ **T33.**

\[ \int_a^b f'(x)[f(x)]^4\,dx =\frac15[f(x)]^5+C \]

____ **T34.**

\[ \int_{-5}^5(ax^2+bx+c)\,dx =2\int_0^5(ax^2+c)\,dx \]

____ **T35.** If \(f'\) is continuous on \([a,b]\), then

\[ \int_a^b f'(x)[f(x)]^4\,dx =\frac15\left([f(b)]^5-[f(a)]^5\right). \]

____ **T36.** If \(f\) is an odd function defined on \([-1,1]\), then

\[ \int_{-1}^1f(x)\,dx=0. \]

____ **T37.** For all real numbers \(a\), \(b\), and \(c\),

\[ \int_{-5}^5(ax^2+bx+c)\,dx =2\int_0^5(ax^2+bx+c)\,dx. \]

____ **T38.** If \(f\) is continuous on \([0,1]\), then

\[ \int_{-1}^1 2x f(x^2)\,dx=0. \]

### 選擇題

#### ____ M12.

Consider the definite integral

\[ I=\int_0^{\sqrt3}2x\sqrt{1+x^2}\,dx. \]

Which of the following are true?

- A. \(\displaystyle I=\int_0^{\sqrt3}\sqrt u\,du\).
- B. \(\displaystyle I=\int_1^4\sqrt u\,du\).
- C. \(\displaystyle I=\int_0^3\sqrt{1+u}\,du\).
- D. \(\displaystyle I=\frac{14}{3}\).

#### ____ M13.

Suppose that \(f\) is continuous on \([-2,2]\) and

\[ \int_0^2f(x)\,dx=3,\qquad \int_{-2}^0f(x)\,dx=-1. \]

Which of the following must be true?

- A. \(\displaystyle\int_0^2f(-x)\,dx=3\).
- B. \(\displaystyle\int_{-2}^2f(x)\,dx=4\).
- C. \(\displaystyle\int_0^2[f(x)-f(-x)]\,dx=4\).
- D. \(\displaystyle\int_{-2}^2|f(x)|\,dx=4\).

#### ____ M14.

Which of the following choices of \(f\) and \(g\) satisfy all the hypotheses of the Substitution Rule for Definite Integrals on \([-1,1]\)?

\[ \int_{-1}^1 f(g(x))g'(x)\,dx =\int_{g(-1)}^{g(1)}f(u)\,du \]

- A. \(f(u)=\dfrac1{1+u}\), \(g(x)=x^2\).
- B. \(f(u)=u\), \(g(x)=|x|\).
- C. \(f(u)=\dfrac1u\), \(g(x)=1+x\).
- D. \(f(u)=|u|\), \(g(x)=x^3\).

---

# 答案與解析

## 快速對答案

### 是非題

|題號|1|2|3|4|5|
|---|---|---|---|---|---|
|T1–T5|T|F|T|F|T|
|T6–T10|T|F|T|F|T|
|T11–T15|F|T|F|T|T|
|T16–T20|F|F|T|T|T|
|T21–T25|T|F|T|F|T|
|T26–T30|F|T|F|F|T|
|T31–T35|T|F|F|T|T|
|T36–T38|F|F|T|||

### 選擇題

|題號|M1|M2|M3|M4|M5|M6|M7|
|---|---|---|---|---|---|---|---|
|答案|ABD|AC|BC|BD|AD|C|AC|
|題號|M8|M9|M10|M11|M12|M13|M14|
|答案|ABD|BC|ACD|BD|BCD|C|AD|

---

# §4.1 答案與解析

### T1

**T**

# 由面積的上下和定義，因為 \(f\) 遞增，每個子區間的最小值在左端點，最大值在右端點。

\[ f(x_{i-1})\leq f(x)\leq f(x_i) \]

# 因此 \(L_n\leq A\leq R_n\)。

〔出處：§4.1 Example 1、Note，p.307｜手法：M3〕

### T2

**F**

# 反例取 \(f(x)=1-(x-1)^2\)，定義於 \([0,2]\)，取 \(n=2\)。

\[ L_2=0+1=1,\qquad R_2=1+0=1. \]

# 但實際面積為

\[ A=\int_0^2[1-(x-1)^2]\,dx=\frac43. \]

# 左右端點近似值相等，仍可能同時低估面積。

〔出處：§4.1 Exercise 25 觀念改寫｜手法：M4〕

### T3

**T**

# 由右端點近似公式，\(\Delta x=\dfrac14\)。

\[ \begin{aligned} R_4 &=\frac14\left[ \left(\frac14\right)^2+ \left(\frac24\right)^2+ \left(\frac34\right)^2+1 \right]\\ &=\frac{30}{64}=\frac{15}{32}. \end{aligned} \]

〔出處：§4.1 Example 1｜手法：M6〕

### T4

**F**

# 反例取 \(f(x)=1-x\)，定義於 \([0,1]\)，取 \(n=1\)。

\[ L_1=1,\qquad A=\frac12. \]

# 此時左端點是最大值，因此左端點近似為上和。

〔出處：§4.1 Note，p.307｜手法：M5〕

### T5

**T**

# 由連續非負函數的面積定義，當子區間等寬且 \(n\to\infty\) 時，

\[ A=\lim_{n\to\infty} \sum_{i=1}^nf(x_i^*)\Delta x. \]

# 因為 \(f\) 在閉區間上連續，極限與取樣點的選擇無關。

〔出處：§4.1 Definition、Equation (4)，p.307｜手法：M3〕

### M1

**A、B、D**

# **A ✓**　\(\Delta x=\dfrac2n\)，\(x_i=1+\dfrac{2i}{n}\)，直接符合原式。

# **B ✓**　\(\Delta x=\dfrac1n\)，\(x_i=\dfrac in\)，因此

\[ f(x_i)\Delta x =2\left(1+\frac{2i}{n}\right)^2\frac1n. \]

# **C ✗**　此選項的右端點為 \(\dfrac{2i}{n}\)，缺少平移量 \(1\)。

\[ \int_0^2x^2\,dx=\frac83\neq\frac{26}{3}. \]

# **D ✓**　\(\Delta x=\dfrac2n\)，\(x_i=\dfrac{2i}{n}\)，所以 \(f(x_i)=\left(1+\dfrac{2i}{n}\right)^2\)。

〔出處：§4.1 面積定義、§4.2 Example 2 觀念自擬｜手法：C3、D1〕

### M2

**A、C**

# **A ✓**　\(L_4=2(3+5+8+9)=50\)。

# **B ✗**　\(R_4=2(5+8+9+11)=66\)。漏乘 \(\Delta t=2\)。

# **C ✓**　兩個子區間寬度為 \(4\)，中點為 \(2,6\)。

\[ M_2=4(5+9)=56. \]

# **D ✗**　\(\dfrac{50+66}{2}=58\) 只是梯形近似值，資料無法保證車速在各測量點之間呈線性變化。

# 例如第一段取 \(v(t)=3+\dfrac{t^2}{2}\)，其餘各段以直線連接表格資料，仍符合題設，但總距離為 \(\dfrac{172}{3}\) m。

〔出處：§4.1 Example 4 觀念改寫｜手法：C1、D1、D4〕

---

# §4.2 答案與解析

### T6

**T**

# 由定積分的和法則，\(f,g\) 均連續，因此均可積。

\[ \int_a^b(f+g)=\int_a^bf+\int_a^bg. \]

〔出處：Ch. 4 Review T/F #1 原題｜手法：M1〕

### T7

**F**

# 反例取 \(f(x)=g(x)=1\)，定義於 \([0,2]\)。

\[ \int_0^2fg\,dx=2 \]\[ \left(\int_0^2f\,dx\right) \left(\int_0^2g\,dx\right)=2\cdot2=4. \]

# 定積分沒有這種乘法性質。

〔出處：Ch. 4 Review T/F #2 原題｜手法：M1〕

### T8

**T**

# 由定積分的常數倍法則，\(f\) 連續可積，且 \(5\) 為常數。

\[ \int_a^b5f(x)\,dx=5\int_a^bf(x)\,dx. \]

〔出處：Ch. 4 Review T/F #3 原題｜手法：M1〕

### T9

**F**

# 反例取 \(f(x)=1\)，定義於 \([0,1]\)。

\[ \int_0^1x\,dx=\frac12, \qquad x\int_0^11\,dx=x. \]

# 右式仍含自由變數 \(x\)，例如取 \(x=1\)，得到 \(\frac12\neq1\)。

# 積分變數不能當成常數提出積分號。

〔出處：Ch. 4 Review T/F #4 原題｜手法：M1〕

### T10

**T**

# 設 \(f(x)=k\)。由定積分的常數倍法則，

\[ \int_0^1fg\,dx=k\int_0^1g\,dx. \]

# 又因為積分區間長度為 \(1\)，

\[ \int_0^1f(x)\,dx=k. \]

# 故等式成立。

〔出處：Ch. 4 Review T/F #2 改寫｜手法：M3〕

### T11

**F**

# 反例取 \(f(x)=1\)，定義於 \([0,4]\)。

\[ \int_0^4\sqrt1\,dx=4, \qquad \sqrt{\int_0^41\,dx}=2. \]

# 開根號不能直接與積分運算交換。

〔出處：Ch. 4 Review T/F #5 原題｜手法：M1〕

### T12

**T**

# 由定積分的定義，積分變數是虛變數（dummy variable）。

# 在積分存在的前提下，將 \(x\) 改名為 \(z\) 並不改變黎曼和或其極限。

〔出處：Ch. 4 Review T/F #6 原題｜手法：M1〕

### T13

**F**

# 反例取 \(f(x)=2x-1\)。

\[ \int_0^1(2x-1)\,dx =[x^2-x]_0^1=0. \]

# 但 \(f(0)=-1\neq0\)。

# 正負面積可能互相抵消。

〔出處：Ch. 4 Review T/F #16 原題｜手法：M1〕

### T14

**T**

# 由定積分比較性質，\(f,g\) 連續且 \(f-g\geq0\)，故

\[ \int_a^b(f-g)\,dx\geq0. \]

# 移項即得題目結論。

〔出處：Ch. 4 Review T/F #11 原題｜手法：M1〕

### T15

**T**

# 由定積分的區間可加性及上下限交換性質，

\[ \int_a^cf+\int_c^bf=\int_a^bf. \]

# \(\dfrac{\sin x}{x}\) 在 \([\pi,3\pi]\) 上連續，且 \(c=3\pi\) 即使位於原積分區間外，等式仍成立。

〔出處：Ch. 4 Review T/F #15 原題｜手法：M1〕

### T16

**F**

# \(x-x^3=x(1-x)(1+x)\) 在 \((1,2)\) 上為負。

\[ \int_0^2(x-x^3)\,dx =\left[\frac{x^2}{2}-\frac{x^4}{4}\right]_0^2 =-2. \]

# 幾何面積不可能為負。實際面積為 \(\dfrac52\)。

〔出處：Ch. 4 Review T/F #18 原題｜手法：M1〕

### T17

**F**

# 反例取

\[ f(x)= \begin{cases} 0,&x<0,\\ 1,&x\geq0. \end{cases} \]

# \(f\) 在 \(0\) 有跳躍不連續，但只有一個跳躍不連續點，仍然可積。

\[ \int_{-1}^1 f(x)\,dx=1. \]

〔出處：Ch. 4 Review T/F #20 原題｜手法：M1〕

### T18

**T**

# 由定積分的幾何意義，\(x-x^3\) 在 \([0,1]\) 非負，在 \([1,2]\) 非正。

\[ A=\int_0^1(x-x^3)\,dx-\int_1^2(x-x^3)\,dx \]\[ =\frac14-\left(-\frac94\right)=\frac52. \]

〔出處：Ch. 4 Review T/F #18 改寫｜手法：M3〕

### T19

**T**

# 由連續性與定積分比較性質，假設存在 \(c\in[0,1]\) 使 \(f(c)>0\)。

# 則存在一段正長度的子區間 \([u,v]\subseteq[0,1]\)，使得

\[ f(x)\geq\frac{f(c)}2>0. \]

# 因為其他地方也滿足 \(f(x)\geq0\)，

\[ \int_0^1f(x)\,dx \geq\frac{f(c)}2(v-u)>0, \]

# 與題設矛盾，因此 \(f\equiv0\)。

〔出處：Ch. 4 Review T/F #16 改寫｜手法：M3〕

### T20

**T**

# 由可積性定理（Integrability Theorem），在閉區間上連續，或只有有限個跳躍不連續點的函數，均可積。

# 題設只有一個跳躍不連續點，符合第二種情形。

〔出處：Ch. 4 Review T/F #20 改寫、§4.2 p.316｜手法：M3〕

---

### M3

**B、C**

由定積分比較性質，

\[ m(b-a)\leq\int_a^bf(x)\,dx\leq M(b-a). \]

因此

\[ -3\leq\int_{-1}^2f(x)\,dx\leq9. \]

# **A ✗**　取 \(f(x)=3\)，則 \(\left|\int_{-1}^2f\right|=9>3\)。漏乘區間長度。

# **B ✓**　上界為 \(3(2-(-1))=9\)。

# **C ✓**　下界為 \((-1)(2-(-1))=-3\)。

# **D ✗**　取 \(f(x)=3\)，則

\[ \int_{-1}^2[f(x)]^2\,dx=9\cdot3=27>9. \]

# 把函數值的平方上界當成定積分的上界。

〔出處：§4.2 Comparison Properties、Example 9 改寫｜手法：C1、D1、D4〕

### M4

**B、D**

\[ \int_0^3(x-1)\,dx =\left[\frac{x^2}{2}-x\right]_0^3 =\frac32. \]

# **A ✗**　\(\dfrac52\) 是幾何面積，定積分為 \(\dfrac32\)。混淆淨面積與幾何面積。

# **B ✓**　交換積分上下限，積分值變號。

\[ \int_3^0f(x)\,dx=-\frac32. \]

# **C ✗**　兩者分別為 \(\dfrac32\) 和 \(\dfrac52\)。絕對值不能任意移進積分號。

# **D ✓**　兩個三角形的面積相加。

\[ A=\frac12(1)(1)+\frac12(2)(2)=\frac52. \]

〔出處：§4.2 Example 5(b)，p.320｜手法：C1、D1、D6〕

### M5

**A、D**

課本第 316 頁的可積性定理提供以下兩種充分條件。

- \(f\) 在 \([a,b]\) 上連續。
- \(f\) 除了有限個跳躍不連續點以外皆連續。

# **A ✓**　\(|x|\) 在整個閉區間上連續。\(0\) 處不可微不影響可積性。

# **B ✗**　\(0\) 處為無窮不連續，函數在附近無界。只補上 \(f(0)=0\) 無法消除問題。

# **C ✗**　\(\sin(1/x)\) 在 \(0\) 附近不斷振盪，左右極限不存在，並非跳躍不連續。

# **D ✓**　僅在 \(0\) 處有一個跳躍不連續點，符合第二種條件。

**特別注意：** C 沒有滿足這條定理列出的充分條件，但該函數實際上仍然黎曼可積。不能因為定理不適用，就直接推得結論為假。

〔出處：§4.2 Integrability Theorem，p.316，自擬｜手法：C2、D5、D6〕

---

# §4.3 答案與解析

### T21

**T**

# 由微積分基本定理第二部分（FTC Part 2），\(f'\) 在 \([1,3]\) 上連續，且 \(f\) 是 \(f'\) 的反導函數。

\[ \int_1^3f'(v)\,dv=[f(v)]_1^3=f(3)-f(1). \]

〔出處：Ch. 4 Review T/F #7 原題｜手法：M1〕

### T22

**F**

# 反例取 \(f(x)=1\)、\(a=0\)、\(b=1\)。

\[ \frac{d}{dx}\left(\int_0^11\,dx\right) =\frac{d}{dx}(1)=0\neq1. \]

# 上下限均為常數，整個定積分是一個常數。

〔出處：Ch. 4 Review T/F #17 原題｜手法：M1〕

### T23

**T**

# 由微積分基本定理第一部分（FTC Part 1），對連續函數 \(f\)，在其連續區間內固定一點 \(a\)，令

\[ F(x)=\int_a^xf(t)\,dt. \]

# 則 \(F'(x)=f(x)\)，因此 \(F\) 為 \(f\) 的反導函數。

〔出處：Ch. 4 Review T/F #14 原題｜手法：M1〕

### T24

**F**

# 被積函數 \(\dfrac1{x^4}\) 在 \(x=0\) 沒有定義，且在附近無界。

# 若直接計算，

\[ \left[-\frac1{3x^3}\right]_{-2}^1 =-\frac13-\frac1{24} =-\frac38, \]

# 但此計算違反 FTC Part 2 的連續性條件。

# 此函數在 \(0\) 以外皆為正，且在 \(0\) 附近無界，普通定積分不存在。

〔出處：Ch. 4 Review T/F #19 原題、§4.3 Example 8｜手法：M1、M5〕

### T25

**T**

# 這正是微積分基本定理第一部分的完整敘述。

# 假設 \(f\) 在 \([a,b]\) 上連續，則

\[ g(x)=\int_a^xf(t)\,dt \]

# 在 \([a,b]\) 上連續、在 \((a,b)\) 上可微，且 \(g'(x)=f(x)\)。

〔出處：§4.3 FTC Part 1，p.330、Ch. 4 Review T/F #17 改寫｜手法：M3〕

### T26

**F**

# 反例取 \(f(t)=1\)。

\[ \frac{d}{dx}\int_0^{x^2}1\,dt =\frac{d}{dx}(x^2)=2x. \]

# 但 \(f(x^2)=1\)，例如 \(x=1\) 時，\(2\neq1\)。

# 由 FTC Part 1 與連鎖律，正確公式為

\[ \boxed{ \frac{d}{dx}\int_0^{x^2}f(t)\,dt =2xf(x^2)} \]

〔出處：§4.3 Example 4 改寫，p.332｜手法：M5〕

### T27

**T**

# \(\dfrac1{x^4}\) 在 \([-2,-1]\) 上連續，符合 FTC Part 2。

\[ \begin{aligned} \int_{-2}^{-1}\frac1{x^4}\,dx &=\left[-\frac1{3x^3}\right]_{-2}^{-1}\\ &=\frac13-\frac1{24}\\ &=\frac7{24}. \end{aligned} \]

〔出處：Ch. 4 Review T/F #19 改寫｜手法：M2、M6〕

### T28

**F**

# 反例取

\[ f(t)= \begin{cases} 0,&t<0,\\ 1,&t\geq0. \end{cases} \]

# 則

\[ g(x)=\int_{-1}^xf(t)\,dt = \begin{cases} 0,&x<0,\\ x,&x\geq0. \end{cases} \]

# 因此

\[ g'_-(0)=0,\qquad g'_+(0)=1. \]

# 左右導數不相等，故 \(g'(0)\) 不存在。

〔出處：§4.3 FTC Part 1，自擬｜手法：M3〕

---

### M6

**C**

FTC Part 2 必須檢查兩個核心條件。

1. \(f\) 在整個 \([a,b]\) 上連續。
2. \(F\) 確實是 \(f\) 在該區間上的反導函數。

# **A ✗**　\(f\) 在 \(0\) 沒有定義。雖然 \(F'(x)=f(x)\) 對 \(x\neq0\) 成立，仍不能跨過 \(0\) 使用定理。

# **B ✗**　\(F'(x)=x\)。當 \(x<0\) 時，\(x\neq|x|\)，故反導函數不正確。

# **C ✓**　\(f(x)=x\) 在閉區間上連續，且 \(F'(x)=x\)。常數 \(5\) 不影響導函數。

# **D ✗**　\(f\) 連續，但 \(\lim_{x\to0}F(x)=0\neq F(0)\)，因此 \(F'(0)\) 不存在。

〔出處：§4.3 FTC Part 2、Example 8 觀念自擬｜手法：C2、D5〕

### M7

**A、C**

由 FTC Part 1，

\[ g'(x)=x(x-2)^2(x-3). \]

|\(x\)|\((-\infty,0)\)|\(0\)|\((0,2)\)|\(2\)|\((2,3)\)|\(3\)|\((3,\infty)\)|
|---|---|---|---|---|---|---|---|
|\(g'(x)\)|\(+\)|\(0\)|\(-\)|\(0\)|\(-\)|\(0\)|\(+\)|
|\(g\)|遞增|極大|遞減|水平切線|遞減|極小|遞增|

# **A ✓**　\(g'\) 在 \(0\) 由正變負，故 \(g\) 有局部極大值。

# **B ✗**　\(g'(2)=0\)，但左右皆為負。重根不一定造成極值。

# **C ✓**　\(g'\) 在 \(3\) 由負變正，故 \(g\) 有局部極小值。

# **D ✗**　\(f(t)\leq0\) 於 \([0,3]\)，且並非恆為零，因此

\[ g(3)=\int_0^3f(t)\,dt=-\frac{63}{20}<0. \]

〔出處：§4.3 Example 1 觀念改寫｜手法：C1、D3、D6〕

### M8

**A、B、D**

由 FTC Part 1 與連鎖律，

\[ \frac{d}{dx}\int_{u(x)}^{v(x)}f(t)\,dt =f(v(x))v'(x)-f(u(x))u'(x). \]

# **A ✓**　\(g(2)=\displaystyle\int_4^4\sqrt{1+t^2}\,dt=0\)。

# **B ✓**　上下限分別微分，得到

\[ g'(x)=2\sqrt{1+4x^2}-2x\sqrt{1+x^4}. \]

# **C ✗**　代入 \(x=1\)，

\[ g'(1)=2\sqrt5-2\sqrt2. \]

# 漏乘上下限的導函數。

# **D ✓**　\(g'(0)=2(1)-0=2\)。

〔出處：§4.3 Exercise 76 改寫，p.338｜手法：C1、D1、D7〕

### M9

**B、C**

由 FTC Part 2，

\[ g(x)=F(x)-F(1)=F(x)+2. \]

# **A ✗**　\(g(1)=0\)，但 \(F(1)=-2\)。漏掉固定下限的函數值。

# **B ✓**　\(g(x)=F(x)-(-2)=F(x)+2\)。

# **C ✓**　\(g(3)=F(3)-F(1)=5-(-2)=7\)。

# **D ✗**　由 FTC Part 1，\(g'(3)=f(3)=F'(3)\)，題目只給 \(F(3)=5\)。

# 例如 \(F(x)=\dfrac{7x-11}{2}\) 滿足所有條件，但 \(g'(3)=\dfrac72\)。混淆函數值與導數值。

〔出處：§4.3 FTC Part 1、Part 2，自擬｜手法：C4、D4、D7〕

---

# §4.4 答案與解析

### T29

**F**

# 反例取 \(v(t)=-1\)，\(0\leq t\leq1\)。

\[ \int_0^1v(t)\,dt=-1. \]

# 但總路程為

\[ \int_0^1|v(t)|\,dt=1. \]

# 速度的定積分得到位移（displacement）。

〔出處：Ch. 4 Review T/F #8 原題｜手法：M1〕

### T30

**T**

# 由淨變化定理及總路程公式，因為 \(v(t)\geq0\)，

\[ \text{Distance} =\int_a^b|v(t)|\,dt =\int_a^bv(t)\,dt. \]

# 速度全程非負，因此位移等於總路程。

〔出處：Ch. 4 Review T/F #8 改寫｜手法：M3〕

### T31

**T**

# 由不定積分的定義及反導函數一般形式定理，

\[ \frac{d}{dx}\tan x=\sec^2x. \]

# 在指定區間內 \(\tan x\) 處處有定義，故

\[ \int\sec^2x\,dx=\tan x+C. \]

〔出處：§4.4 Definition、Table 1，pp.339–340｜手法：M5〕

### T32

**F**

# 反例取 \(v(t)=2t+1\)，則 \(v'(t)=2\) 連續。

\[ \int_0^2v'(t)\,dt=4,\qquad v(2)=5. \]

# 由淨變化定理，正確公式為

\[ \int_0^2v'(t)\,dt=v(2)-v(0). \]

# 題目缺少 \(v(0)=0\) 的條件。

〔出處：§4.4 Net Change Theorem，p.342，改寫｜手法：M3〕

---

### M10

**A、C、D**

\[ v(t)=t^2-t-6=(t-3)(t+2). \]

在指定區間內，\(t=3\) 為速度變號的位置。

\[ \int_1^3v(t)\,dt=-\frac{22}{3}, \qquad \int_3^4v(t)\,dt=\frac{17}{6}. \]

# **A ✓**　位移為

\[ -\frac{22}{3}+\frac{17}{6}=-\frac92. \]

# **B ✗**　\(\dfrac92\) 是位移的絕對值，未考慮折返的路程。

# **C ✓**　\(v(t)\) 在 \(t=3\) 由負轉正，故粒子改變運動方向。

# **D ✓**　總路程為

\[ \frac{22}{3}+\frac{17}{6} =\frac{61}{6}. \]

〔出處：§4.4 Example 6，pp.343–344｜手法：C1、D1、D6〕

### M11

**B、D**

先將被積函數改寫為

\[ \frac{\cos x}{\sin^2x}=\csc x\cot x. \]

# **A ✗**　\((\cot x)'=-\csc^2x\)。混淆三角函數的導數公式。

# **B ✓**　\((-\csc x)'=\csc x\cot x\)。

# **C ✗**　\((\csc x)'=-\csc x\cot x\)，符號相反。

# **D ✓**　化簡可得

\[ \frac{\sin x-1}{\sin x}=1-\csc x. \]

# 與 B 僅相差常數 \(1\)，因此導函數相同。

〔出處：§4.4 Example 2，pp.340–341｜手法：C3、D1〕

---

# §4.5 答案與解析

### T33

**F**

# 反例取 \(f(x)=x\)、\(a=0\)、\(b=1\)。

\[ \int_0^1x^4\,dx=\frac15. \]

# 右式 \(\dfrac{x^5}{5}+C\) 隨 \(x\) 改變，無法恆等於固定數值 \(\dfrac15\)。

# 題目混淆定積分與不定積分。

〔出處：Ch. 4 Review T/F #9 原題｜手法：M1〕

### T34

**T**

# 因為 \(ax^2+c\) 是連續偶函數，\(bx\) 是連續奇函數，利用對稱區間積分性質，

\[ \int_{-5}^5bx\,dx=0. \]\[ \int_{-5}^5(ax^2+c)\,dx =2\int_0^5(ax^2+c)\,dx. \]

# 故原等式成立。

〔出處：Ch. 4 Review T/F #12 原題｜手法：M1〕

### T35

**T**

# 由定積分代換法則，\(f'\) 連續，且 \(u^4\) 在所有實數上連續。

# 令 \(u=f(x)\)，\(du=f'(x)\,dx\)。

\[ \begin{aligned} \int_a^bf'(x)[f(x)]^4\,dx &=\int_{f(a)}^{f(b)}u^4\,du\\ &=\frac{[f(b)]^5-[f(a)]^5}{5}. \end{aligned} \]

〔出處：Ch. 4 Review T/F #9 改寫｜手法：M3〕

### T36

**F**

# 反例取

\[ f(x)= \begin{cases} \dfrac1x,&x\neq0,\\ 0,&x=0. \end{cases} \]

# 此函數確實滿足 \(f(-x)=-f(x)\)，且定義於整個 \([-1,1]\)。

# 但在 \(0\) 附近無界，因此普通黎曼定積分不存在。

# 單靠奇函數性質無法保證積分存在。課本的對稱積分定理另有連續性條件。

〔出處：§4.5 Symmetry 觀念自擬，由代換定理核對｜手法：M3〕

### T37

**F**

# 反例取 \(a=c=0\)、\(b=1\)。

\[ \int_{-5}^5x\,dx=0, \]\[ 2\int_0^5x\,dx=25. \]

# 只有偶函數部分才能直接使用左右對稱加倍。

〔出處：Ch. 4 Review T/F #12 改寫｜手法：M2〕

### T38

**T**

# 由定積分代換法則，令 \(u=x^2\)，\(du=2x\,dx\)。

# \(g'(x)=2x\) 在 \([-1,1]\) 上連續，且 \(f\) 在 \(g\) 的值域 \([0,1]\) 上連續。

\[ \int_{-1}^12xf(x^2)\,dx =\int_1^1f(u)\,du=0. \]

# 代換函數 \(g(x)=x^2\) 在此區間上不具一對一性，仍符合本課本的代換定理。

〔出處：§4.5 Substitution Rule for Definite Integrals，p.353，自擬｜手法：M3、M6〕

---

### M12

**B、C、D**

# **A ✗**　令 \(u=1+x^2\) 後，必須一併更換上下限。此選項保留了原來的 \(x\) 上下限。

# **B ✓**　令 \(u=1+x^2\)，則

\[ x=0\Rightarrow u=1,\qquad x=\sqrt3\Rightarrow u=4. \]

# 故 \(I=\displaystyle\int_1^4\sqrt u\,du\)。

# **C ✓**　也可以令 \(u=x^2\)，則

\[ I=\int_0^3\sqrt{1+u}\,du. \]

# **D ✓**　利用 B 的結果，

\[ I=\left[\frac23u^{3/2}\right]_1^4 =\frac23(8-1)=\frac{14}{3}. \]

〔出處：§4.5 Example 6 觀念改寫，p.353｜手法：C3、D1〕

### M13

**C**

# **A ✗**　令 \(u=-x\)，則

\[ \int_0^2f(-x)\,dx =-\int_0^{-2}f(u)\,du =\int_{-2}^0f(u)\,du=-1. \]

# 誤將一般函數當成偶函數。

# **B ✗**　由區間可加性，

\[ \int_{-2}^2f(x)\,dx=-1+3=2. \]

# 誤將負的定積分值取絕對值。

# **C ✓**　由線性性質及 A 的計算，

\[ \int_0^2[f(x)-f(-x)]\,dx =3-(-1)=4. \]

# **D ✗**　反例取 \(f(x)=x+\dfrac12\)，符合題目給定的兩個積分值，但

\[ \int_{-2}^2\left|x+\frac12\right|dx =\frac{17}{4}\neq4. \]

# 只知道各段的淨面積，無法確定各段內部是否再次變號。

〔出處：§4.5 Exercise 61 觀念改寫｜手法：C1、D4、D6〕

### M14

**A、D**

依照 Stewart 第 353 頁的定積分代換定理，必須確認

1. \(g'\) 在 \([a,b]\) 上連續。
2. \(f\) 在 \(u=g(x)\) 的值域上連續。

# **A ✓**　\(g'(x)=2x\) 連續，\(g([-1,1])=[0,1]\)，而 \(\dfrac1{1+u}\) 在 \([0,1]\) 上連續。

# **B ✗**　\(g(x)=|x|\) 在 \(0\) 不可微，因此 \(g'\) 無法在整個閉區間上連續。

# **C ✗**　\(g([-1,1])=[0,2]\)，但 \(f(u)=\dfrac1u\) 在 \(u=0\) 沒有定義。漏檢值域端點。

# **D ✓**　\(g'(x)=3x^2\) 連續，且 \(f(u)=|u|\) 在 \([-1,1]\) 上連續。定理沒有要求 \(f\) 可微。

〔出處：§4.5 Substitution Rule for Definite Integrals，p.353，自擬｜手法：C2、D5〕

---

# Chapter 4 考前重點整理

## 一、最重要的定理條件比較

這張表建議直接記熟，尤其是老師很可能沿用第二次期中考 Rolle's Theorem 的選擇題形式。

|定理|必須檢查的條件|可以得到的結論|
|---|---|---|
|Integrability Theorem|\(f\) 在 \([a,b]\) 連續，或僅有有限個跳躍不連續點|定積分存在|
|Comparison Properties|\(f,g\) 可積且 \(f\geq g\)|\(\int f\geq\int g\)|
|FTC Part 1|\(f\) 在 \([a,b]\) 連續|\(\displaystyle\frac d{dx}\int_a^xf(t)\,dt=f(x)\)，\(a<x<b\)|
|FTC Part 2|\(f\) 在 \([a,b]\) 連續，\(F'=f\)|\(\displaystyle\int_a^bf(x)\,dx=F(b)-F(a)\)|
|Net Change Theorem|\(F'\) 在 \([a,b]\) 連續|\(\displaystyle\int_a^bF'(x)\,dx=F(b)-F(a)\)|
|Substitution Rule|\(g'\) 連續，\(f\) 在 \(g\) 的值域上連續|可以代換變數與上下限|

注意，表中的充分條件沒有成立時，只代表無法直接引用該定理。結論仍可能透過其他方法成立。

## 二、FTC Part 1 與 Part 2 到底差在哪？

### FTC Part 1

**將累積量微分，得到當下的變化率。**

\[ \boxed{\frac d{dx}\int_a^xf(t)\,dt=f(x)} \]

例如

\[ \frac d{dx}\int_2^x(t^2+1)\,dt=x^2+1. \]

### FTC Part 2

**利用反導函數計算定積分。**

\[ \boxed{\int_a^bf(x)\,dx=F(b)-F(a)} \]

例如

\[ \int_0^2(x^2+1)\,dx =\left[\frac{x^3}{3}+x\right]_0^2 =\frac{14}{3}. \]

### 老師最容易拿來混合出題的五種形式

假設函數與積分上下限均符合所需的連續、可微條件。

|題目|答案|
|---|---|
|\(\displaystyle\frac d{dx}\int_a^bf(t)\,dt\)|\(0\)|
|\(\displaystyle\frac d{dx}\int_a^xf(t)\,dt\)|\(f(x)\)|
|\(\displaystyle\frac d{dx}\int_x^bf(t)\,dt\)|\(-f(x)\)|
|\(\displaystyle\frac d{dx}\int_a^{x^2}f(t)\,dt\)|\(2xf(x^2)\)|
|\(\displaystyle\frac d{dx}\int_{x^2}^{2x}f(t)\,dt\)|\(2f(2x)-2xf(x^2)\)|

## 三、依照老師前兩次期中考的出題習慣，最推薦重做的題目

|優先級|題目|原因|
|---|---|---|
|★★★★★|M6、M14|完整延續期中二 Rolle's Theorem 的條件辨識題型|
|★★★★★|T17、T20、T28、M5|同一個不連續點對不同定理造成的影響|
|★★★★★|T22、T25、T26、M8|FTC 與連鎖律的混合陷阱|
|★★★★★|M1、M12|延續期中一同一個極限有多種正確表示法的題型|
|★★★★★|M3、M13|延續期中二的 must be true 題型|
|★★★★|M7|延續期中二重根與極值判斷|
|★★★★|T24、T27、T36|區間內單一例外點造成定理失效|
|★★★★|T29、T30、M10|Review 原題與課本 Example 的直接組合|

---

**本批驗證紀錄**

- 共 38 題是非題，22T、16F，另有 14 題選擇題，共 56 個選項。
- 18 題範圍內的 Chapter 4 Review 原題均已收錄，數值、導函數、反例及相關積分已使用 SymPy 核對。
- §4.5 缺少第 354 頁，對稱性質相關題目以已附的代換定理與 Review 原題交叉確認。

下一批為 **Chapter 5 Applications of Integration**，涵蓋 §5.1、§5.2、§5.3、§5.5，包含全部 10 題範圍內的 Review 原題，並加強旋轉體的不同積分表示法、旋轉軸平移及積分均值定理的條件辨識。

輸入『繼續』產生下一部分