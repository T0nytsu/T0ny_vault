# CAL1 Final Exam｜期末考模擬題庫

**Part A — Chapter 7 ＋ Part B 全範圍模擬考**

這是最後一批，包含：

- §7.1 分部積分題庫，共 8 題是非題、4 題選擇題。
- Mock Exam 1，共 5 題是非題、6 題選擇題。
- Mock Exam 2，共 5 題是非題、6 題選擇題。
- 全套題庫驗證摘要。

兩份模擬考均採用新題目，並依照你老師的期中考格式編排。建議每份限時 **20–25 分鐘**，選擇題採全對才給分。

---

# Part A 題庫

# §7.1 Integration by Parts ★★

### 是非題

**Respond with true (T) or false (F) to each of the following statements.**

____ **T1.** If \(f'\) and \(g'\) are continuous on \([a,b]\), then

\[ \int_a^bf(x)g'(x)\,dx =-\int_a^bf'(x)g(x)\,dx. \]

____ **T2.** If \(f'\) and \(g'\) are continuous on \([a,b]\) and \(f(a)g(a)=f(b)g(b)\), then

\[ \int_a^bf(x)g'(x)\,dx =-\int_a^bf'(x)g(x)\,dx. \]

____ **T3.** Using integration by parts with \(u=\sin x\) and \(dv=x\,dx\) gives

\[ \int x\sin x\,dx =\frac{x^2}{2}\sin x-\frac12\int x^2\cos x\,dx. \]

____ **T4.**

\[ \int_1^2\ln x\,dx=2\ln2-2. \]

____ **T5.**

\[ \int e^x\sin x\,dx =e^x(\sin x-\cos x)+C. \]

____ **T6.** If \(I_n=\displaystyle\int_0^{\pi/2}\sin^nx\,dx\), then

\[ I_n=\frac{n-1}{n}I_{n-2} \]

for every integer \(n\geq2\).

____ **T7.** If \(f'\) is continuous on \([0,1]\), \(f(0)=-2\), and \(f(1)=2\), then

\[ \int_0^1f(x)f'(x)\,dx=0. \]

____ **T8.** The function

\[ F(x)= \begin{cases} x\ln|x|-x,&x\neq0,\\ 0,&x=0 \end{cases} \]

is differentiable at \(x=0\).

---

### 選擇題

**Write the letter(s) of all correct choices in the blank. A problem may have more than one correct choice; full credit requires exactly the correct set.**

#### ____ M1.

Consider the indefinite integral

\[ \int xe^{2x}\,dx. \]

Which of the following are true?

- A. If \(u=x\) and \(dv=e^{2x}\,dx\), then \(v=e^{2x}\).
    
- B. \(\displaystyle\int xe^{2x}\,dx=\frac12xe^{2x}-\frac12\int e^{2x}\,dx\).
    
- C. \(\displaystyle F(x)=\frac14(2x-1)e^{2x}\) is an antiderivative of \(xe^{2x}\).
    
- D. \(\displaystyle\int_0^1xe^{2x}\,dx=\frac{e^2-1}{4}\).
    

#### ____ M2.

Suppose that \(f''\) is continuous on \([1,4]\) and

\[ f(1)=2,\quad f(4)=7,\quad f'(1)=5,\quad f'(4)=3. \]

Which of the following must be true?

- A. \(\displaystyle\int_1^4f''(x)\,dx=-2\).
    
- B. \(\displaystyle\int_1^4xf''(x)\,dx=7\).
    
- C. \(\displaystyle\int_1^4xf''(x)\,dx=2\).
    
- D. \(\displaystyle\int_1^4(x-1)f''(x)\,dx=4\).
    

#### ____ M3.

Which of the following functions are antiderivatives of \(f(x)=x^2e^x\) on \(\mathbb R\)?

- A. \(F(x)=e^x(x^2-2x)\).
- B. \(F(x)=e^x(x^2-2x-2)\).
- C. \(F(x)=e^x(x^2+2x+2)\).
- D. \(F(x)=e^x(x^2-2x+2)\).

#### ____ M4.

For each nonnegative integer \(n\), let

\[ J_n=\int_1^e(\ln x)^n\,dx, \]

where \(J_0=\displaystyle\int_1^e1\,dx\).

Which of the following are true?

- A. \(J_0=e-1\).
- B. \(J_n=e-nJ_{n-1}\) for every integer \(n\geq1\).
- C. \(J_2=2-e\).
- D. \(J_3>J_2\).

---

# 答案與解析

## 快速對答案

|題號|T1|T2|T3|T4|T5|T6|T7|T8|
|---|---|---|---|---|---|---|---|---|
|答案|F|T|T|F|F|T|T|F|

|題號|M1|M2|M3|M4|
|---|---|---|---|---|
|答案|BC|ACD|D|AB|

---

### T1

**F**

# 反例取 \(f(x)=1\)、\(g(x)=x\)，定義於 \([0,1]\)，兩者的導函數均連續。

\[ \int_0^1f(x)g'(x)\,dx =\int_0^11\,dx=1. \]\[ -\int_0^1f'(x)g(x)\,dx=0. \]

# 題目漏掉分部積分的端點項。

\[ \boxed{ \int_a^bfg'\,dx=[fg]_a^b-\int_a^bf'g\,dx} \]

〔出處：§7.1 Integration by Parts for Definite Integrals，p.527，改寫｜手法：M3〕

### T2

**T**

# 由定積分的分部積分公式，\(f',g'\) 在閉區間上連續，因此

\[ \int_a^bfg'\,dx=[fg]_a^b-\int_a^bf'g\,dx. \]

# 又因

\[ [fg]_a^b=f(b)g(b)-f(a)g(a)=0, \]

# 故原等式成立。

〔出處：§7.1 定積分分部積分公式，p.527，改寫｜手法：M3〕

### T3

**T**

# 由分部積分公式，

\[ \int u\,dv=uv-\int v\,du. \]

# 取

\[ u=\sin x,\quad dv=x\,dx, \]\[ du=\cos x\,dx,\quad v=\frac{x^2}{2}. \]

# 代入即可得到題目的等式。

# 雖然這組選擇會讓剩下的積分更複雜，數學上的等式依然成立。

〔出處：§7.1 Example 1 後的 Note，p.525｜手法：M5〕

### T4

**F**

# 令 \(u=\ln x\)、\(dv=dx\)，則

\[ \int\ln x\,dx=x\ln x-x+C. \]

# 因此

\[ \begin{aligned} \int_1^2\ln x\,dx &=[x\ln x-x]_1^2\\ &=(2\ln2-2)-(0-1)\\ &=2\ln2-1. \end{aligned} \]

# 題目漏掉下限的函數值。

〔出處：§7.1 Example 2 改寫，p.525｜手法：M6〕

### T5

**F**

# 直接對右式微分檢驗。

\[ \begin{aligned} \frac d{dx}[e^x(\sin x-\cos x)] &=e^x(\sin x-\cos x)\\ &\quad+e^x(\cos x+\sin x)\\ &=2e^x\sin x. \end{aligned} \]

# 例如在 \(x=\pi/2\) 時，所得導數為 \(2e^{\pi/2}\)，與原被積函數不同。

# 正確結果為

\[ \int e^x\sin x\,dx =\frac12e^x(\sin x-\cos x)+C. \]

〔出處：§7.1 Example 4 改寫，pp.526–527｜手法：M6〕

### T6

**T**

# 由課本的降冪公式（Reduction Formula），當 \(n\geq2\) 為整數時，

\[ \int\sin^nx\,dx =-\frac1n\cos x\sin^{n-1}x +\frac{n-1}{n}\int\sin^{n-2}x\,dx. \]

# 代入上下限，因為

\[ [\cos x\sin^{n-1}x]_0^{\pi/2}=0, \]

# 所以

\[ \boxed{I_n=\frac{n-1}{n}I_{n-2}}. \]

〔出處：§7.1 Example 6、Exercise 55(a)，pp.528–529｜手法：M3〕

### T7

**T**

# 由定積分分部積分公式，令

\[ I=\int_0^1f(x)f'(x)\,dx. \]

# 則

\[ I=[f(x)^2]_0^1-I. \]

# 因此

\[ 2I=f(1)^2-f(0)^2=4-4=0. \]

# 故 \(I=0\)。

〔出處：§7.1 定積分分部積分公式，自擬｜手法：M6〕

### T8

**F**

# 由導數定義，

\[ \begin{aligned} F'(0) &=\lim_{h\to0}\frac{F(h)-F(0)}h\\ &=\lim_{h\to0}\frac{h\ln|h|-h}{h}\\ &=\lim_{h\to0}(\ln|h|-1)\\ &=-\infty. \end{aligned} \]

# 故 \(F'(0)\) 不存在。補上 \(F(0)=0\) 無法保證該點可微。

〔出處：§7.1 Example 2 結合 §6.2*，自擬｜手法：M5、M6〕

---

### M1

**B、C**

# **A ✗**　\(dv=e^{2x}\,dx\) 時，應取 \(v=\dfrac12e^{2x}\)。漏掉內函數微分產生的係數。

# **B ✓**　取 \(u=x\)、\(dv=e^{2x}\,dx\)，由分部積分公式直接得到。

# **C ✓**　

\[ \begin{aligned} \int xe^{2x}\,dx &=\frac12xe^{2x}-\frac14e^{2x}+C\\ &=\frac14(2x-1)e^{2x}+C. \end{aligned} \]

# **D ✗**　代入上下限，

\[ \int_0^1xe^{2x}\,dx =\frac{e^2}4-\left(-\frac14\right) =\frac{e^2+1}{4}. \]

# 下限的負號處理錯誤。

〔出處：§7.1 Exercise 1，p.528，改寫｜手法：C1、D1〕

### M2

**A、C、D**

# **A ✓**　由 FTC Part 2，

\[ \int_1^4f''(x)\,dx =f'(4)-f'(1)=3-5=-2. \]

# **B ✗**　\(7\) 只是端點項 \([xf'(x)]_1^4\) 的值，尚未減去剩餘積分。

# **C ✓**　取 \(u=x\)、\(dv=f''(x)\,dx\)。

\[ \begin{aligned} \int_1^4xf''(x)\,dx &=[xf'(x)]_1^4-\int_1^4f'(x)\,dx\\ &=(12-5)-(7-2)\\ &=2. \end{aligned} \]

# **D ✓**　利用定積分的線性性質，

\[ \begin{aligned} \int_1^4(x-1)f''(x)\,dx &=\int_1^4xf''(x)\,dx-\int_1^4f''(x)\,dx\\ &=2-(-2)=4. \end{aligned} \]

〔出處：§7.1 Exercise 77，p.530，改寫｜手法：C1、D1、D7〕

### M3

**D**

利用乘法律直接檢驗每個選項。

# **A ✗**　\(F'(x)=e^x(x^2-2)\)。少了第二次分部積分產生的常數項。

# **B ✗**　\(F'(x)=e^x(x^2-4)\)。最後一項的符號錯誤。

# **C ✗**　\(F'(x)=e^x(x^2+4x+4)\)。分部積分的減號處理錯誤。

# **D ✓**　

\[ \begin{aligned} F'(x) &=e^x(x^2-2x+2)+e^x(2x-2)\\ &=x^2e^x. \end{aligned} \]

〔出處：§7.1 Example 3，p.526，改寫｜手法：C1、D1〕

### M4

**A、B**

# **A ✓**　

\[ J_0=\int_1^e1\,dx=e-1. \]

# **B ✓**　取 \(u=(\ln x)^n\)、\(dv=dx\)。當 \(n\geq1\) 時，

\[ du=\frac{n(\ln x)^{n-1}}x\,dx. \]

因此

\[ \begin{aligned} J_n &=[x(\ln x)^n]_1^e -n\int_1^e(\ln x)^{n-1}\,dx\\ &=e-nJ_{n-1}. \end{aligned} \]

# **C ✗**　由遞迴公式，

\[ J_1=e-(e-1)=1, \]\[ J_2=e-2J_1=e-2. \]

# 選項將減法順序顛倒，且非負函數的積分不應為負。

# **D ✗**　因為 \(0\leq\ln x\leq1\) 於 \([1,e]\)，故

\[ (\ln x)^3\leq(\ln x)^2. \]

# 在區間內部嚴格小於，因此 \(J_3<J_2\)。

〔出處：§7.1 Exercise 57，p.529，改寫｜手法：C1、D1、D2〕

---

# Part B 模擬考卷

以下兩份模擬考將混合不同章節，不標示出題來源與考點。建議先完成整份考卷，再往下看解析。

---

# CALCULUS I — MOCK FINAL EXAM 1

**Semester 115-1**

**Name:** ____________________　**Student ID:** ____________________

**Suggested time:** 25 minutes  
**Total:** 40 points

---

## Part I. True or False (5 × 2 points)

**Respond with true (T) or false (F) to each of the following statements.**

____ **(a)** If \(F\) and \(G\) are antiderivatives of the same function \(f\) on an interval containing \(0\) and \(2\), then \(F(2)-F(0)=G(2)-G(0)\).

____ **(b)** If \(f\) is continuous on \([-1,1]\) and \(\displaystyle\int_{-1}^1f(x)\,dx=0\), then \(f\) is an odd function.

____ **(c)** If \(f\) is one-to-one with domain \(\mathbb R\), then the graphs of \(f\) and \(f^{-1}\) can intersect only on the line \(y=x\).

____ **(d)** If \(f\) is continuous on \([1,3]\), then

\[ \int_1^3f(x)\,dx=2f(2). \]

____ **(e)** The function \(f(x)=\ln(\sqrt{1+x^2}+x)\) is defined for all real numbers \(x\).

---

## Part II. Single/Multiple Choice (6 × 5 points)

**Write the letter(s) of all correct choices in the blank. A problem may have more than one correct choice; full credit requires exactly the correct set.**

#### ____ (a)

Consider the limit

\[ \lim_{n\to\infty}\sum_{i=1}^n\frac1{2n+i}. \]

Which of the following definite integrals are equal to this limit?

- A. \(\displaystyle\int_2^3\frac1x\,dx\).
    
- B. \(\displaystyle\int_0^1\frac1{2+x}\,dx\).
    
- C. \(\displaystyle\int_0^1\frac1{1+x}\,dx\).
    
- D. \(\displaystyle\int_1^{3/2}\frac1x\,dx\).
    

#### ____ (b)

Let

\[ g(x)=\int_x^2(t^2-1)\,dt. \]

Which of the following are true?

- A. \(g(2)=0\).
- B. \(g\) has a local minimum at \(x=-1\).
- C. \(g\) is increasing on \((1,\infty)\).
- D. \(g\) has a local minimum at \(x=1\).

#### ____ (c)

Which of the following functions satisfy all the hypotheses of Part 1 of the Fundamental Theorem of Calculus on \([0,2]\)?

- A. \(f(x)=\dfrac1{x-1}\).
    
- B. \(\displaystyle f(x)= \begin{cases} \dfrac{\sin x}{x},&x\neq0,\\ 0,&x=0. \end{cases}\)
    
- C. \(f(x)=\sqrt{x(2-x)}\).
    
- D. \(\displaystyle f(x)= \begin{cases} x,&0\leq x<1,\\ x+1,&1\leq x\leq2. \end{cases}\)
    

#### ____ (d)

The region bounded by the curves \(y=x^2\), \(y=0\), and \(x=1\) is revolved about the line \(y=-1\). Let \(V\) be the volume of the resulting solid.

Which of the following are true?

- A. \(\displaystyle V=\pi\int_0^1(1+x^2)^2\,dx\).
    
- B. \(\displaystyle V=2\pi\int_0^1(1+y)(1-\sqrt y)\,dy\).
    
- C. \(\displaystyle V=\pi\int_0^1(x^4+2x^2)\,dx\).
    
- D. \(\displaystyle V=\frac{\pi}{5}\).
    

#### ____ (e)

Suppose that \(f(x)=e^{x^2-2x}\) for all real numbers \(x\).

Which of the following are true?

- A. The range of \(f\) is \((0,\infty)\).
- B. \(f'(0)=-2\).
- C. \(f\) has an absolute minimum at \(x=1\).
- D. \(f(0)=f(2)\).

#### ____ (f)

Suppose that \(f'\) is continuous on \([0,1]\) and

\[ f(0)=2,\qquad f(1)=4,\qquad \int_0^1f(x)\,dx=3. \]

Which of the following must be true?

- A. \(\displaystyle\int_0^1xf'(x)\,dx=1\).
    
- B. \(\displaystyle\int_0^1f'(x)\,dx=3\).
    
- C. \(\displaystyle\int_0^1(1-x)f'(x)\,dx=1\).
    
- D. \(f'(0)=2\).
    

---

**End of Mock Final Exam 1**

---

# Mock Exam 1｜答案與解析

## 快速對答案

|Part I|(a)|(b)|(c)|(d)|(e)|
|---|---|---|---|---|---|
|答案|T|F|F|F|T|

|Part II|(a)|(b)|(c)|(d)|(e)|(f)|
|---|---|---|---|---|---|---|
|答案|ABD|AB|C|BC|BCD|AC|

---

## Part I

### (a)

**T**

# 由反導函數一般形式定理，因為 \(F\) 和 \(G\) 在同一區間上滿足 \(F'=G'=f\)，

\[ F(x)=G(x)+C. \]

# 因此

\[ F(2)-F(0)=G(2)+C-G(0)-C =G(2)-G(0). \]

〔出處：§3.9 反導函數一般形式定理，自擬｜手法：M3〕

### (b)

**F**

# 反例取 \(f(x)=x^2-\dfrac13\)。

\[ \int_{-1}^1\left(x^2-\frac13\right)dx =\frac23-\frac23=0. \]

# 但 \(f(0)=-\dfrac13\neq0\)，不可能是奇函數。

# 奇函數在對稱區間上的積分為零，其逆命題不成立。

〔出處：§4.5 Symmetry，自擬｜手法：M4〕

### (c)

**F**

# 反例取 \(f(x)=-x^3\)，此函數嚴格遞減且一對一。

\[ f(1)=-1,\qquad f(-1)=1. \]

# 因此

\[ f^{-1}(1)=-1,\qquad f^{-1}(-1)=1. \]

# 兩函數的圖形均通過 \((1,-1)\) 和 \((-1,1)\)，這兩點都不在 \(y=x\) 上。

〔出處：§6.1 反函數圖形的鏡射性質，自擬｜手法：M5〕

### (d)

**F**

# 反例取 \(f(x)=x^2\)，連續於 \([1,3]\)。

\[ \int_1^3x^2\,dx =\frac{27-1}{3}=\frac{26}{3}. \]\[ 2f(2)=8. \]

# 積分均值定理保證存在某個 \(c\)，沒有保證該點必為區間中點。

〔出處：§5.5 Mean Value Theorem for Integrals，自擬｜手法：M3〕

### (e)

**T**

# 對所有實數 \(x\)，

\[ \sqrt{1+x^2}>\sqrt{x^2}=|x|. \]

# 因此

\[ \sqrt{1+x^2}+x>|x|+x\geq0. \]

# 真數恆為正，符合自然對數的定義域條件。

〔出處：§6.2* 自然對數的定義，自擬｜手法：M6〕

---

## Part II

### (a)

**A、B、D**

先將原式整理為

\[ \sum_{i=1}^n\frac1{2n+i} =\sum_{i=1}^n\frac1{2+i/n}\frac1n. \]

# **A ✓**　取 \(\Delta x=\dfrac1n\)、\(x_i=2+\dfrac in\)，得到 \(\displaystyle\int_2^3\frac1x\,dx\)。

# **B ✓**　取 \(\Delta x=\dfrac1n\)、\(x_i=\dfrac in\)，得到 \(\displaystyle\int_0^1\frac1{2+x}\,dx\)。

# **C ✗**　此式為 \(\ln2\)，原極限為 \(\ln\dfrac32\)。錯讀分母的常數項。

# **D ✓**　取 \(\Delta x=\dfrac1{2n}\)、\(x_i=1+\dfrac{i}{2n}\)。

\[ \frac1{x_i}\Delta x =\frac1{1+i/(2n)}\frac1{2n} =\frac1{2n+i}. \]

〔出處：§4.2 定積分的黎曼和定義，自擬｜手法：C3、D1〕

### (b)

**A、B**

由 FTC Part 1，

\[ g'(x)=-(x^2-1)=1-x^2. \]

|\(x\)|\((-\infty,-1)\)|\(-1\)|\((-1,1)\)|\(1\)|\((1,\infty)\)|
|---|---|---|---|---|---|
|\(g'(x)\)|\(-\)|\(0\)|\(+\)|\(0\)|\(-\)|
|\(g\)|遞減|極小|遞增|極大|遞減|

# **A ✓**　\(g(2)=\displaystyle\int_2^2(t^2-1)\,dt=0\)。

# **B ✓**　\(g'\) 在 \(-1\) 由負變正。

# **C ✗**　\(x>1\) 時 \(g'(x)<0\)，因此遞減。容易漏掉變動下限的負號。

# **D ✗**　\(g'\) 在 \(1\) 由正變負，故為局部極大值。

〔出處：§4.3 FTC Part 1，自擬｜手法：C1、D1、D3〕

### (c)

**C**

# **A ✗**　\(x=1\) 處沒有定義，且存在無窮不連續。

# **B ✗**　左端點不符合右連續性。

\[ \lim_{x\to0^+}\frac{\sin x}{x}=1\neq f(0). \]

# **C ✓**　\(x(2-x)\geq0\) 於 \([0,2]\)，因此平方根函數在整個閉區間上連續，符合 FTC Part 1。

# **D ✗**　\(x=1\) 處的左右極限分別為 \(1\) 與 \(2\)，存在跳躍不連續。

〔出處：§4.3 FTC Part 1，自擬｜手法：C2、D5〕

### (d)

**B、C**

# **A ✗**　外半徑為 \(1+x^2\)，但內半徑為 \(1\)，漏掉中間的圓孔。

# **B ✓**　水平圓柱殼的半徑為 \(1+y\)，高度為 \(1-\sqrt y\)。

\[ V=2\pi\int_0^1(1+y)(1-\sqrt y)\,dy. \]

# **C ✓**　使用圓環法，

\[ \begin{aligned} V&=\pi\int_0^1[(1+x^2)^2-1]\,dx\\ &=\pi\int_0^1(x^4+2x^2)\,dx. \end{aligned} \]

# **D ✗**　正確體積為

\[ V=\pi\left(\frac15+\frac23\right) =\frac{13\pi}{15}. \]

# \(\dfrac{\pi}{5}\) 是將原區域繞 \(x\) 軸旋轉所得到的體積。

〔出處：§5.2、§5.3 旋轉體積公式，自擬｜手法：C3、D1、D7〕

### (e)

**B、C、D**

\[ f(x)=e^{(x-1)^2-1}. \]

# **A ✗**　因為 \((x-1)^2\geq0\)，所以最小值為 \(e^{-1}\)，值域為 \([e^{-1},\infty)\)。將 \(e^x\) 的值域直接套用於複合函數。

# **B ✓**　

\[ f'(x)=(2x-2)e^{x^2-2x} \implies f'(0)=-2. \]

# **C ✓**　指數在 \(x=1\) 取得最小值 \(-1\)，且自然指數函數嚴格遞增。

# **D ✓**　\(f(0)=e^0=f(2)=1\)。

〔出處：§6.3* 自然指數函數的性質，自擬｜手法：C1、D1、D5〕

### (f)

**A、C**

# **A ✓**　由分部積分，

\[ \int_0^1xf'(x)\,dx =[xf(x)]_0^1-\int_0^1f(x)\,dx =4-3=1. \]

# **B ✗**　由 FTC Part 2，

\[ \int_0^1f'(x)\,dx=f(1)-f(0)=2. \]

# 混淆 \(f\) 與 \(f'\) 的定積分。

# **C ✓**　

\[ \int_0^1(1-x)f'(x)\,dx=2-1=1. \]

# **D ✗**　反例取

\[ f(x)=2+2x+\sin(2\pi x). \]

# 此函數滿足所有題設，但

\[ f'(0)=2+2\pi\neq2. \]

# 端點函數值及整段積分無法唯一決定端點導數。

〔出處：§7.1 Exercise 78(a) 觀念改寫｜手法：C1、D4、D7〕

---

# CALCULUS I — MOCK FINAL EXAM 2

**Semester 115-1**

**Name:** ____________________　**Student ID:** ____________________

**Suggested time:** 25 minutes  
**Total:** 40 points

---

## Part I. True or False (5 × 2 points)

**Respond with true (T) or false (F) to each of the following statements.**

____ **(a)** If \(f\) is continuous on \([0,1]\) and the right endpoint Riemann sum is greater than the left endpoint Riemann sum for every positive integer \(n\) using \(n\) equal subintervals, then \(f\) is increasing on \([0,1]\).

____ **(b)** If \(g'\) is continuous on \([0,2]\) and \(g(0)=g(2)\), then

\[ \int_0^2e^{g(x)}g'(x)\,dx=0. \]

____ **(c)** If \(f\) is continuous on \([a,b]\), where \(a<b\), then the average value of \([f(x)]^2\) on \([a,b]\) is the square of the average value of \(f\) on \([a,b]\).

____ **(d)** If \(f\) is continuous on \(\mathbb R\), then the function

\[ g(x)=\int_{-x}^xf(t)\,dt \]

is odd.

____ **(e)** The function \(F(x)=\dfrac12\ln\left(\dfrac{1-x}{1+x}\right)\) is an antiderivative of \(f(x)=\dfrac1{x^2-1}\) on \((-1,1)\).

---

## Part II. Single/Multiple Choice (6 × 5 points)

**Write the letter(s) of all correct choices in the blank. A problem may have more than one correct choice; full credit requires exactly the correct set.**

#### ____ (a)

The graph of a continuous function \(f\) consists of the line segments joining the following points in order:

\[ (0,-2),\quad(2,2),\quad(4,0),\quad(5,-1). \]

Let

\[ g(x)=\int_0^xf(t)\,dt. \]

Which of the following are true?

- A. \(g(2)=0\).
- B. \(g\) has a local minimum at \(x=1\).
- C. \(g''(2)=0\).
- D. \(g(4)=2\).

#### ____ (b)

Which of the following choices of \(u\) and \(v\) satisfy the hypotheses of the integration by parts formula for definite integrals on \([-1,1]\), assuming that both \(u'\) and \(v'\) must be continuous on the interval?

- A. \(u(x)=|x|\), \(v(x)=x\).
    
- B. \(\displaystyle u(x)= \begin{cases} x^2\sin(1/x),&x\neq0,\\ 0,&x=0, \end{cases}\)  
    and \(v(x)=x^2\).
    
- C. \(u(x)=\ln(1+x)\), \(v(x)=e^x\).
    
- D. \(u(x)=x|x|\), \(v(x)=x^2\).
    

#### ____ (c)

Suppose that \(f\) is a one-to-one differentiable function with domain and range \(\mathbb R\). The tangent line to the graph of \(y=f^{-1}(x)\) at \(x=2\) is

\[ y=3x-5. \]

Which of the following must be true?

- A. \(f(1)=2\).
- B. \(f'(2)=\dfrac13\).
- C. \(f'(1)=\dfrac13\).
- D. The tangent line to the graph of \(f\) at \(x=1\) is \(y=\dfrac13x+\dfrac53\).

#### ____ (d)

Suppose that \(f\) is continuous on \([0,2]\), \(f(x)\geq0\) for all \(x\in[0,2]\), and

\[ \int_0^2f(x)\,dx=4. \]

Which of the following must be true?

- A. \(\displaystyle\int_0^2xf(x)\,dx=4\).
    
- B. \(\displaystyle\int_0^2xf(x)\,dx\leq8\).
    
- C. \(\displaystyle\int_0^1f(x)\,dx=2\).
    
- D. \(\displaystyle\int_0^2(x+1)f(x)\,dx\geq4\).
    

#### ____ (e)

The region bounded by the curves \(y=\sqrt{x}\) and \(y=x^2\) is revolved about the \(y\)-axis. Let \(V\) denote the volume of the resulting solid.

Which of the following are true?

- A. \(\displaystyle V=\pi\int_0^1(y-y^4)\,dy\).
    
- B. \(\displaystyle V=\pi\int_0^1(\sqrt y-y^2)^2\,dy\).
    
- C. \(\displaystyle V=2\pi\int_0^1x(\sqrt x-x^2)\,dx\).
    
- D. \(\displaystyle V=\frac{\pi}{3}\).
    

#### ____ (f)

Let

\[ F(x)=e^{\ln(x^2)}. \]

Which of the following are true?

- A. The domain of \(F\) is \(\mathbb R\).
- B. \(F(x)=x^2\) for every \(x\neq0\).
- C. \(\displaystyle\lim_{x\to0}\frac{F(x)}x=0\).
- D. \(F'(0)=0\).

---

**End of Mock Final Exam 2**

---

# Mock Exam 2｜答案與解析

## 快速對答案

|Part I|(a)|(b)|(c)|(d)|(e)|
|---|---|---|---|---|---|
|答案|F|T|F|T|T|

|Part II|(a)|(b)|(c)|(d)|(e)|(f)|
|---|---|---|---|---|---|---|
|答案|ABD|D|ACD|BD|AC|BC|

---

## Part I

### (a)

**F**

# 對任意等寬分割，

\[ R_n-L_n=\frac1n[f(1)-f(0)]. \]

# 反例取 \(f(x)=2x^2-x\)。

\[ f(1)=1,\qquad f(0)=0. \]

# 因此對所有正整數 \(n\)，

\[ R_n-L_n=\frac1n>0. \]

# 但 \(f(\frac14)=-\dfrac18<f(0)\)，所以 \(f\) 並非遞增函數。

〔出處：§4.1 Exercise 25 觀念改寫｜手法：M4〕

### (b)

**T**

# 由定積分代換法則，\(g'\) 在 \([0,2]\) 上連續，而 \(e^u\) 在所有實數上連續。

# 令 \(u=g(x)\)，

\[ \int_0^2e^{g(x)}g'(x)\,dx =\int_{g(0)}^{g(2)}e^u\,du=0. \]

# 題設 \(g(0)=g(2)\) 使代換後的上下限相同。

〔出處：§4.5 定積分代換法則結合 §6.3*，自擬｜手法：M3〕

### (c)

**F**

# 反例取 \(f(x)=x\)，定義於 \([0,1]\)。

\[ (f^2)_{\mathrm{ave}} =\int_0^1x^2\,dx=\frac13. \]\[ (f_{\mathrm{ave}})^2 =\left(\int_0^1x\,dx\right)^2 =\frac14. \]

# 平方與取平均的順序不能任意交換。

〔出處：§5.5 平均值定義，自擬｜手法：M5〕

### (d)

**T**

# 因為 \(f\) 連續，所有涉及的定積分均存在。

# 由交換積分上下限的性質，

\[ \begin{aligned} g(-x) &=\int_{-(-x)}^{-x}f(t)\,dt\\ &=\int_x^{-x}f(t)\,dt\\ &=-\int_{-x}^xf(t)\,dt\\ &=-g(x). \end{aligned} \]

# 符合奇函數的定義。

〔出處：§4.2 定積分性質，自擬｜手法：M3〕

### (e)

**T**

# 當 \(-1<x<1\) 時，\(1-x>0\)、\(1+x>0\)，可合法拆開自然對數。

\[ F(x)=\frac12[\ln(1-x)-\ln(1+x)]. \]

# 由自然對數微分公式，

\[ \begin{aligned} F'(x) &=\frac12\left(-\frac1{1-x}-\frac1{1+x}\right)\\ &=-\frac1{1-x^2}\\ &=\frac1{x^2-1}. \end{aligned} \]

# 因此符合反導函數的定義。

〔出處：§6.2* 自然對數微分公式結合 §3.9，自擬｜手法：M6〕

---

## Part II

### (a)

**A、B、D**

由題目給定的線段，可以寫出

\[ f(x)= \begin{cases} 2x-2,&0\leq x\leq2,\\ 4-x,&2<x\leq5. \end{cases} \]

# **A ✓**　\([0,1]\) 與 \([1,2]\) 的兩個三角形面積相等、符號相反。

\[ g(2)=-1+1=0. \]

# **B ✓**　由 FTC Part 1，\(g'=f\)。\(f\) 在 \(x=1\) 由負變正，因此 \(g\) 有局部極小值。

# **C ✗**　因為 \(g''(2)=f'(2)\) 必須存在才可計算，但

\[ f'_-(2)=2,\qquad f'_+(2)=-1. \]

# 故 \(g''(2)\) 不存在。折角處不能直接判為二階導數等於零。

# **D ✓**　

\[ g(4)=g(2)+\int_2^4f(t)\,dt =0+\frac12(2)(2)=2. \]

〔出處：§4.3 Example 1、Chapter 4 Review Exercise 9 觀念自擬｜手法：C5、D3、D7〕

### (b)

**D**

# **A ✗**　\(u(x)=|x|\) 在 \(0\) 不可微，因此 \(u'\) 無法在整個區間上連續。

# **B ✗**　雖然 \(u'(0)\) 存在，

\[ u'(0)=\lim_{h\to0}h\sin(1/h)=0, \]

# 但對 \(x\neq0\)，

\[ u'(x)=2x\sin(1/x)-\cos(1/x). \]

# 當 \(x\to0\) 時，第二項持續振盪，故 \(u'\) 在 \(0\) 不連續。僅有可微性尚未符合題設。

# **C ✗**　\(x=-1\) 時，\(\ln(1+x)=\ln0\) 沒有定義。漏檢閉區間端點。

# **D ✓**　

\[ u(x)= \begin{cases} -x^2,&x<0,\\ x^2,&x\geq0, \end{cases} \]

# 因此 \(u'(x)=2|x|\)，包括 \(u'(0)=0\)。又 \(v'(x)=2x\)，兩者均連續於 \([-1,1]\)。

〔出處：§7.1 定積分分部積分公式，p.527，自擬｜手法：C2、D5、D6〕

### (c)

**A、C、D**

已知反函數的切線為 \(y=3x-5\)，在 \(x=2\) 時，

\[ f^{-1}(2)=3(2)-5=1, \]\[ (f^{-1})'(2)=3. \]

# **A ✓**　由反函數定義，\(f^{-1}(2)=1\) 等價於 \(f(1)=2\)。

# **B ✗**　反例取

\[ f(x)=2+\frac{x-1}{3}+(x-1)^3. \]

# 此函數嚴格遞增且值域為 \(\mathbb R\)，符合全部題設，但

\[ f'(2)=\frac13+3=\frac{10}{3}. \]

# 誤將反函數的輸入值當成原函數的微分位置。

# **C ✓**　利用 \(f(f^{-1}(x))=x\) 及連鎖律，

\[ f'(1)\cdot3=1 \implies f'(1)=\frac13. \]

# **D ✓**　原函數的切點為 \((1,2)\)，斜率為 \(\dfrac13\)。

\[ y-2=\frac13(x-1) \implies y=\frac13x+\frac53. \]

〔出處：§6.1 反函數微分定理，自擬｜手法：C1、D4、D7〕

### (d)

**B、D**

因為 \(0\leq x\leq2\) 且 \(f(x)\geq0\)，

\[ 0\leq xf(x)\leq2f(x). \]

由定積分比較性質，

\[ 0\leq\int_0^2xf(x)\,dx\leq8. \]

# **A ✗**　反例取 \(f(x)=2x\)，則 \(\displaystyle\int_0^2f(x)\,dx=4\)，但

\[ \int_0^2xf(x)\,dx =\int_0^22x^2\,dx=\frac{16}{3}\neq4. \]

# **B ✓**　由上述比較性質，上界為 \(2(4)=8\)。

# **C ✗**　仍取 \(f(x)=2x\)，得到

\[ \int_0^1f(x)\,dx=1\neq2. \]

# 區間長度減半，定積分不一定減半。

# **D ✓**　因為 \((x+1)f(x)\geq f(x)\)，

\[ \int_0^2(x+1)f(x)\,dx \geq\int_0^2f(x)\,dx=4. \]

〔出處：§4.2 Comparison Properties，自擬｜手法：C1、D4、D5〕

### (e)

**A、C**

# **A ✓**　改以 \(y\) 積分，兩曲線為

\[ x=y^2,\qquad x=\sqrt y. \]

# 外半徑為 \(\sqrt y\)，內半徑為 \(y^2\)，因此

\[ V=\pi\int_0^1(y-y^4)\,dy. \]

# **B ✗**　使用了 \((R-r)^2\)，正確截面積為 \(\pi(R^2-r^2)\)。此式得到 \(\dfrac{9\pi}{70}\)。

# **C ✓**　使用垂直圓柱殼，半徑為 \(x\)，高度為 \(\sqrt x-x^2\)。

\[ V=2\pi\int_0^1x(\sqrt x-x^2)\,dx. \]

# **D ✗**　正確體積為

\[ V=\pi\left(\frac12-\frac15\right) =\frac{3\pi}{10}. \]

〔出處：§5.2、§5.3 體積公式，自擬｜手法：C3、D1〕

### (f)

**B、C**

# **A ✗**　原函數要求 \(x^2>0\)，因此定義域為 \(\mathbb R\setminus\{0\}\)。

# **B ✓**　當 \(x\neq0\) 時，\(x^2>0\)，由自然指數與自然對數的消去律，

\[ F(x)=e^{\ln(x^2)}=x^2. \]

# **C ✓**　極限只需要考慮 \(x\neq0\) 的情形。

\[ \lim_{x\to0}\frac{F(x)}x =\lim_{x\to0}\frac{x^2}x =\lim_{x\to0}x=0. \]

# **D ✗**　原函數 \(F(0)\) 沒有定義，故 \(F'(0)\) 不存在。

# 代數化簡不能自動補上原定義域中被排除的點。

〔出處：§6.3* 消去律結合 §6.2* 定義域，自擬｜手法：C1、D5、D6〕

---

# 全範圍考前總整理

## 一、如果時間有限，優先複習哪些章節？

綜合兩份期中考的出題方式、Review 原題分布，以及各節適合改成是非題與多選題的程度，我會按照以下順序準備 Parts I–II。

|順位|章節|最值得準備的觀念|
|--:|---|---|
|1|§4.3|FTC Part 1、Part 2、連續性、變動上下限|
|2|§4.2|定積分性質、比較性質、黎曼和、可積性|
|3|§6.1|反函數微分定理、一對一、定義域與值域|
|4|§6.2*|自然對數定義、絕對值、對數微分|
|5|§4.5|代換定理的條件、上下限、奇偶性|
|6|§6.3*|指數函數定義、反函數關係、恆正性|
|7|§5.5|積分均值定理、平均值|
|8|§3.9|同一區間上的常數、初始條件|
|9|§5.2、§5.3|圓環與圓柱殼、相同體積的不同列式|
|10|§4.4|位移與路程、不定積分|
|11|§4.1|左右端點近似、取樣點|
|12|§7.1|分部積分公式、降冪公式|
|13|§5.1|交點、面積、積分方向|

這是依照既有考卷推估的複習優先順序，並非老師公布的配題比例。

---

## 二、考前一定要能辨認的 15 個陷阱

|#|看到的敘述|必須立即想到的問題|
|--:|---|---|
|1|The most general antiderivative|定義域是不是單一區間？|
|2|\(f'=g'\)|是否可能相差一個常數？|
|3|\(\int_a^bf=0\)|正負面積是否互相抵消？|
|4|\(f\) is discontinuous|不連續的類型是否仍允許可積？|
|5|By the Fundamental Theorem of Calculus|使用第幾部分？連續性是否滿足？|
|6|\(\dfrac d{dx}\int_a^bf(x)\,dx\)|上下限是否固定？|
|7|\(\int_a^{h(x)}f(t)\,dt\)|微分時是否乘上 \(h'(x)\)？|
|8|Distance traveled|是否需要對速度取絕對值？|
|9|Odd function|反向推論成立嗎？積分存在嗎？|
|10|Washer Method|使用 \(R^2-r^2\) 還是 \((R-r)^2\)？|
|11|Mean Value Theorem for Integrals|函數是否連續？\(c\) 一定唯一嗎？|
|12|\((f^{-1})'(a)\)|微分位置是 \(f^{-1}(a)\) 嗎？分母為零嗎？|
|13|\(\ln(uv)\)|\(u,v\) 是否各自為正？需要絕對值嗎？|
|14|Logarithmic differentiation|是否遺漏 \(y=0\) 的點？|
|15|Integration by parts|是否保留 \([uv]_a^b\) 以及正確負號？|

---

## 三、特別針對你兩次期中考的失分習慣

從你提供的兩份考卷來看，最值得改善的是**定理條件與例外點的檢查**。

考試時，每一道題目都可以在心中快速跑過以下四個問題：

1. **Domain** — 這個式子在題目宣稱的所有點都有定義嗎？
2. **Hypotheses** — 我正在使用的定理，所有假設都成立嗎？
3. **Exception** — 有沒有可能只在 \(0\)、端點或某個特殊點失敗？
4. **Necessity** — 選項說的是必然成立，還是剛好有可能成立？

尤其是以下英文用字，建議看到就特別留意：

|英文|應採取的判斷方式|
|---|---|
|**always**|嘗試找一個例外|
|**never**|嘗試找一個反例|
|**for all**|逐一檢查特殊點、端點、定義域|
|**must be true**|尋找能否滿足題設卻違反結論的函數|
|**may**|只需要構造一個成立的例子|
|**there exists**|檢查存在性，不要自行加入唯一性|
|**exactly one**|存在性與唯一性都必須成立|
|**all the hypotheses**|即使結論碰巧成立，假設不完整仍須排除|

---

## 四、全套題庫完成統計

|批次|是非題|選擇題|合計|
|---|--:|--:|--:|
|§3.9|8|4|12|
|Chapter 4|38|14|52|
|Chapter 5|20|9|29|
|Chapter 6|30|13|43|
|§7.1|8|4|12|
|**Part A 題庫**|**104**|**44**|**148**|
|Mock Exam 1|5|6|11|
|Mock Exam 2|5|6|11|
|**全部合計**|**114**|**56**|**170**|

重新統計後，前面 Chapter 4、5、6 的驗證摘要應分別為 **21T／17F、10T／10F、15T／15F**。先前各多計了一題 T，個別題目的答案維持不變。

### 驗證摘要

- **題數**　共 170 題，包含 114 題是非題（59T／55F）、56 題選擇題、224 個選項，以及全部 41 題範圍內 Review 原題。
- **檢查**　已核對定理假設、反例、定義域、各選項正確性與考試範圍，並使用 SymPy 檢驗相關數值、導函數及積分。
- **⚠ 附件限制**　§4.5 缺少第 354 頁，相關性質由代換定理交叉驗證。未提供 Chapter 7 Review，因此 §7.1 使用已附課本內容出題，未虛構原題編號。