# Part A 題庫

## §3.9 Antiderivatives｜反導函數 ★★

**8 題是非題＋4 題選擇題**

建議作答時間約 15 分鐘。

### 是非題

**Respond with true (T) or false (F) to each of the following statements.**

____ **T1.** If \(f'(x)=g'(x)\) for \(0<x<1\), then \(f(x)=g(x)\) for \(0<x<1\).

____ **T2.** If \(f'(x)=x\sqrt{x}\) for \(x>0\) and \(f(1)=2\), then \(f(4)=\dfrac{72}{5}\).

____ **T3.** The most general antiderivative of \(f(x)=x^{-2}\) is \(F(x)=-(1/x)+C\).

____ **T4.** If \(F\) and \(G\) are both antiderivatives of \(f\) on an interval \(I\), then \(F+G\) is also an antiderivative of \(f\) on \(I\).

____ **T5.** If \(f'(x)=g'(x)\) for \(0<x<1\) and \(f(c)=g(c)\) for some \(c\in(0,1)\), then \(f(x)=g(x)\) for \(0<x<1\).

____ **T6.** The most general antiderivative of \(f(x)=x^{-2}\) on the interval \((-\infty,0)\) is \(F(x)=-(1/x)+C\).

____ **T7.** If two particles moving along a straight line have the same acceleration for all \(t\geq 0\) and the same initial position, then they have the same position for all \(t\geq 0\).

____ **T8.** If \(f\) is an odd function defined on \(\mathbb R\) and \(F\) is an antiderivative of \(f\) on \(\mathbb R\), then \(F\) is even.

---

### 選擇題

**Write the letter(s) of all correct choices in the blank. A problem may have more than one correct choice; full credit requires exactly the correct set.**

#### ____ M1.

Suppose that \(F'(x)=\dfrac{1}{x^3}\) for all \(x\neq 0\) and \(F(1)=0\). Which of the following must be true?

- A. \(F(2)=\dfrac38\).
- B. \(F(-1)=0\).
- C. \(F(-2)-F(-1)=\dfrac38\).
- D. \(F'(-1)=1\).

#### ____ M2.

Let \(F\) be an antiderivative of \(f(x)=x^2(x-2)\) on \(\mathbb R\) such that \(F(0)=2\). Which of the following are true?

- A. \(F\) has a local maximum at \(x=0\).
- B. The tangent line to the graph of \(F\) at \(x=0\) is \(y=2\).
- C. \(F(2)>2\).
- D. \(F\) has a local minimum at \(x=2\).

#### ____ M3.

Which of the following functions \(F\) are antiderivatives of \(f(x)=2x\) on \((-2,2)\) and satisfy \(F(-1)=3\)?

- A. \(F(x)=x^2+3\).
    
- B. \(\displaystyle F(x)=\begin{cases} x^2+2,&x\neq 0,\\ 3,&x=0. \end{cases}\)
    
- C. \(F(x)=2x^2+1\).
    
- D. \(F(x)=x^2+2\).
    

#### ____ M4.

A particle moves in a straight line with acceleration \(a(t)=6t+4\). Its initial velocity is \(v(0)=-6\) and its initial position is \(s(0)=9\). Which of the following are true?

- A. \(v(t)=3t^2+4t-6\).
- B. \(s(1)=6\).
- C. \(v(1)=1\).
- D. \(s(t)=t^3+2t^2+9\).

---

# 答案與解析

### 快速對答案

|題號|T1|T2|T3|T4|T5|T6|T7|T8|
|---|---|---|---|---|---|---|---|---|
|答案|F|T|F|F|T|T|F|T|

|題號|M1|M2|M3|M4|
|---|---|---|---|---|
|答案|AC|BD|D|ABC|

---

### 是非題解析

#### T1

**F**

# 反例取 \(f(x)=x\)、\(g(x)=x+1\)。

# \(f'(x)=g'(x)=1\)，但 \(f(x)\neq g(x)\)。

# 相同導函數只能保證兩函數在同一區間上相差一個常數。

〔出處：Ch. 3 Review T/F #7 原題｜手法：M1〕

#### T2

**T**

# 由反導函數冪次公式及反導函數一般形式定理，因為 \((0,\infty)\) 是一個區間，

\[ f(x)=\frac25x^{5/2}+C. \]

# 代入 \(f(1)=2\)，得到 \(C=\dfrac85\)。

\[ f(4)=\frac25(32)+\frac85=\frac{72}{5}. \]

〔出處：§3.9 Example 3 改寫，p.287｜手法：M6〕

#### T3

**F**

# 定義域為 \((-\infty,0)\cup(0,\infty)\)，中間缺少 \(0\)。

# 反例取

\[ F(x)= \begin{cases} -\dfrac1x+1,&x<0,\\[4pt] -\dfrac1x,&x>0. \end{cases} \]

# 對所有 \(x\neq0\) 都有 \(F'(x)=x^{-2}\)，但不存在一個共同的常數 \(C\) 能表示此函數。

# 最一般形式應為

\[ \boxed{ F(x)= \begin{cases} -\dfrac1x+C_1,&x<0,\\[4pt] -\dfrac1x+C_2,&x>0. \end{cases}} \]

〔出處：Ch. 3 Review T/F #18 原題、§3.9 Example 1(c)｜手法：M1、M5〕

#### T4

**F**

# 反例取 \(f(x)=1\)、\(F(x)=x\)、\(G(x)=x+1\)，定義於 \(\mathbb R\)。

# \(F'(x)=G'(x)=1\)，但

\[ (F+G)'(x)=2\neq1. \]

# 一般而言，\(F+G\) 是 \(2f\) 的反導函數。

〔出處：§3.9 Table 2，p.287，自擬｜手法：M3〕

#### T5

**T**

# 由反導函數一般形式定理，因為 \((0,1)\) 是一個區間，且 \(f'=g'\)，

\[ f(x)-g(x)=C. \]

# 又因為 \(c\in(0,1)\) 且 \(f(c)=g(c)\)，

\[ C=f(c)-g(c)=0. \]

# 因此 \(f(x)=g(x)\)。

〔出處：Ch. 3 Review T/F #7 改寫｜手法：M3〕

#### T6

**T**

# 由反導函數一般形式定理，\((-\infty,0)\) 是一個區間，且

\[ \frac{d}{dx}\left(-\frac1x\right)=\frac1{x^2}. \]

# 因此所有反導函數皆可寫成 \(-\dfrac1x+C\)。

〔出處：Ch. 3 Review T/F #18 改寫、§3.9 Example 1(c)｜手法：M3〕

#### T7

**F**

# 反例取

\[ s_1(t)=t^2,\qquad s_2(t)=t^2+t. \]

# 兩者滿足

\[ s_1''(t)=s_2''(t)=2,\qquad s_1(0)=s_2(0)=0. \]

# 但 \(s_1(1)=1\neq2=s_2(1)\)。

# 題目缺少初速度相同的條件。

〔出處：§3.9 Example 6 改寫，p.289｜手法：M3〕

#### T8

**T**

# 令 \(G(x)=F(-x)\)。由連鎖律及奇函數的定義，

\[ G'(x)=-F'(-x)=-f(-x)=f(x)=F'(x). \]

# 因為 \(\mathbb R\) 是一個區間，依反導函數一般形式定理，

\[ G(x)-F(x)=C. \]

# 代入 \(x=0\) 得 \(C=0\)，故 \(F(-x)=F(x)\)。

〔出處：自擬｜手法：M3〕

---

### 選擇題解析

#### M1

**A、C**

由反導函數冪次公式，

\[ F(x)= \begin{cases} -\dfrac1{2x^2}+C_1,&x<0,\\[4pt] -\dfrac1{2x^2}+C_2,&x>0. \end{cases} \]

由 \(F(1)=0\) 得 \(C_2=\dfrac12\)，而 \(C_1\) 仍未知。

# **A ✓**　\(F(2)=-\dfrac18+\dfrac12=\dfrac38\)。

# **B ✗**　\(F(-1)=-\dfrac12+C_1\)。例如取 \(C_1=1\)，則 \(F(-1)=\dfrac12\)。誤將正半軸的初始條件套用至負半軸。

# **C ✓**　兩個輸入值位於同一區間，常數可以消去。

\[ F(-2)-F(-1) =\left(-\frac18+C_1\right) -\left(-\frac12+C_1\right) =\frac38. \]

# **D ✗**　\(F'(-1)=\dfrac1{(-1)^3}=-1\)。負數的奇次方仍為負數。

〔出處：§3.9 Example 1(c) 改寫，p.286｜手法：C1、D1、D4、D5〕

---

#### M2

**B、D**

由反導函數的定義，

\[ F'(x)=f(x)=x^2(x-2). \]

|\(x\)|\((-\infty,0)\)|\(0\)|\((0,2)\)|\(2\)|\((2,\infty)\)|
|---|---|---|---|---|---|
|\(F'(x)\)|\(-\)|\(0\)|\(-\)|\(0\)|\(+\)|
|\(F\)|遞減|水平切線|遞減|局部極小|遞增|

# **A ✗**　\(F'(0)=0\)，但左右兩側皆為負，沒有變號。誤將水平切線視為極值的充分條件。

# **B ✓**　\(F(0)=2\) 且 \(F'(0)=0\)，故切線為 \(y=2\)。

# **C ✗**　\(F\) 在 \((0,2)\) 上遞減，故 \(F(2)<F(0)=2\)。實際上 \(F(2)=\dfrac23\)。

# **D ✓**　\(F'\) 在 \(x=2\) 由負轉正，因此 \(F\) 在此處有局部極小值。

〔出處：§3.9 Example 5 觀念改寫，p.288｜手法：C1、D2、D3、D7〕

---

#### M3

**D**

必須同時滿足

\[ \begin{cases} F'(x)=2x & \text{for every }x\in(-2,2),\\ F(-1)=3. \end{cases} \]

# **A ✗**　\(F'(x)=2x\)，但 \(F(-1)=4\neq3\)。未滿足初始條件。

# **B ✗**　雖然 \(F(-1)=3\)，但

\[ \lim_{x\to0}F(x)=2\neq3=F(0). \]

# 因此 \(F\) 在 \(0\) 不連續，\(F'(0)\) 不存在。漏檢區間內的單一例外點。

# **C ✗**　\(F(-1)=3\)，但 \(F'(x)=4x\)，不符合指定的導函數。

# **D ✓**　對所有 \(x\in(-2,2)\)，\(F'(x)=2x\)，且 \(F(-1)=3\)。

〔出處：§3.9 Definition，p.285、Example 3 觀念自擬｜手法：C2、D1、D5〕

---

#### M4

**A、B、C**

第一次取反導函數，由加速度求速度。

\[ v(t)=3t^2+4t+C_1 \]

代入 \(v(0)=-6\)，

\[ v(t)=3t^2+4t-6. \]

第二次取反導函數，由速度求位置。

\[ s(t)=t^3+2t^2-6t+C_2 \]

代入 \(s(0)=9\)，

\[ \boxed{s(t)=t^3+2t^2-6t+9} \]

# **A ✓**　\(v'(t)=6t+4\)，且 \(v(0)=-6\)。

# **B ✓**　\(s(1)=1+2-6+9=6\)。

# **C ✓**　\(v(1)=3+4-6=1\)。

# **D ✗**　若 \(s(t)=t^3+2t^2+9\)，則 \(s'(0)=0\neq-6\)。遺漏第一次取反導函數得到的常數。

〔出處：§3.9 Example 6，p.289｜手法：C1、D1、D7〕

---

## §3.9 考前最值得記住的三件事

依照你兩次期中考的失分情況，這一節最值得反覆練習的是 **T3、T6、M1、M3**。

|看到的題目敘述|第一個要檢查的地方|
|---|---|
|The most general antiderivative|定義域是不是一個區間？|
|\(F'(x)=G'(x)\)|是否只能推出相差常數？有沒有額外條件決定常數？|
|An antiderivative on \(I\)|是否對區間內**每一個點**都成立？|
|Which must be true?|可以成立，還是必然成立？|
|Given the acceleration|有沒有使用初速度及初始位置兩個條件？|

其中 M3 的 B 選項，刻意模仿你第二次期中考 Rolle's Theorem 那題的出題方式。即使其他地方全部成立，只要區間內有一個點不符合定義，整個選項就必須排除。