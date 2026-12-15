# CAL1 Final Exam｜期末考模擬題庫

**Part A — Chapter 6 Inverse Functions**

本批共 **30 題是非題＋13 題選擇題**，包含考試範圍內全部 11 題 Chapter 6 Review True-False 原題。

本章完全依照你上傳的 Stewart 第九版 **§6.2*、§6.3*** 教學順序，以定積分定義自然對數，再以自然對數的反函數定義自然指數函數。

|Section|主題|優先級|是非題|選擇題|
|---|---|---|--:|--:|
|§6.1|Inverse Functions and Their Derivatives|★★★|10|4|
|§6.2*|The Natural Logarithmic Function|★★★|12|5|
|§6.3*|The Natural Exponential Function|★★★|8|4|
|**合計**|||**30**|**13**|

建議作答時間 **45–55 分鐘**。

---

# §6.1 Inverse Functions and Their Derivatives ★★★

### 是非題

**Respond with true (T) or false (F) to each of the following statements.**

____ **T1.** If \(f\) is one-to-one, with domain \(\mathbb R\), then \(f^{-1}(f(6))=6\).

____ **T2.** If \(f\) is one-to-one and differentiable, with domain \(\mathbb R\), then \((f^{-1})'(6)=1/f'(6)\).

____ **T3.** The function \(f(x)=\cos x\), \(-\pi/2\leq x\leq\pi/2\), is one-to-one.

____ **T4.** If \(f\) is strictly increasing on an interval \(I\), then \(f\) is one-to-one on \(I\).

____ **T5.** The function \(f(x)=\cos x\), \(0\leq x\leq\pi\), is one-to-one.

____ **T6.** If \(f\) is one-to-one, with domain \(\mathbb R\), then \(f(f^{-1}(6))=6\).

____ **T7.** If \(f\) is one-to-one and differentiable on \(\mathbb R\), \(f(6)=6\), and \(f'(6)\neq0\), then

\[ (f^{-1})'(6)=\frac1{f'(6)}. \]

____ **T8.** If \(f\) is one-to-one and differentiable everywhere on \(\mathbb R\), then \(f^{-1}\) is differentiable at every point in the range of \(f\).

____ **T9.** If \(f\) is one-to-one on an interval \(I\), then \(f\) is either strictly increasing or strictly decreasing on \(I\).

____ **T10.** If \(f\) is continuous and one-to-one on an interval \(I\), then \(f\) is either strictly increasing or strictly decreasing on \(I\).

### 選擇題

**Write the letter(s) of all correct choices in the blank. A problem may have more than one correct choice; full credit requires exactly the correct set.**

#### ____ M1.

Suppose that \(f\) is a one-to-one differentiable function with domain \(\mathbb R\), \(f(7)=3\), and \(f'(7)=8\).

Which of the following must be true?

- A. \(f^{-1}(3)=7\).
- B. \((f^{-1})'(3)=\dfrac18\).
- C. \(f^{-1}(7)=3\).
- D. The tangent line to the graph of \(f^{-1}\) at \(x=3\) is \(y-7=\dfrac18(x-3)\).

#### ____ M2.

Which of the following functions satisfy all the hypotheses of the theorem for differentiating inverse functions at \(a=0\)?

Each function has domain \(\mathbb R\).

- A. \(f(x)=x^3\).
- B. \(f(x)=x^2-1\).
- C. \(f(x)=2x+\sin x\).
- D. \(f(x)=\sqrt[3]{x}\).

#### ____ M3.

Let \(f(x)=x^2\), where \(-2\leq x\leq0\).

Which of the following are true?

- A. The domain of \(f^{-1}\) is \([0,4]\).
- B. \(f^{-1}(x)=\sqrt{x}\) for \(0\leq x\leq4\).
- C. The inverse function \(f^{-1}\) is continuous on \([0,4]\).
- D. \((f^{-1})'(1)=\dfrac12\).

#### ____ M4.

Let \(f(x)=2x+\cos x\) for all \(x\in\mathbb R\).

Which of the following are true?

- A. \(f^{-1}(1)=\dfrac1{f(1)}\).
- B. No horizontal line intersects the graph of \(f\) more than once.
- C. \(f^{-1}(1)=1\).
- D. \((f^{-1})'(1)=\dfrac12\).

---

# §6.2* The Natural Logarithmic Function ★★★

### 是非題

____ **T11.** If \(0<a<b\), then \(\ln a<\ln b\).

____ **T12.** If \(a>0\) and \(b>0\), then \(\ln(a+b)=\ln a+\ln b\).

____ **T13.** If \(x>0\), then \((\ln x)^6=6\ln x\).

____ **T14.**

\[ \ln\frac1{10}=-\int_1^{10}\frac{dx}{x} \]

____ **T15.**

\[ \frac{d}{dx}(\ln10)=\frac1{10} \]

____ **T16.**

\[ \int_2^{16}\frac{dx}{x}=3\ln2 \]

____ **T17.** If \(x\neq0\), then \(\ln(x^6)=6\ln|x|\).

____ **T18.** If \(0<x<1\), then

\[ \ln x=\int_x^1\frac1t\,dt. \]

____ **T19.** The most general antiderivative of \(f(x)=1/x\) on its entire domain is \(F(x)=\ln|x|+C\), where \(C\) is a single arbitrary constant.

____ **T20.**

\[ \left.\frac{d}{dx}(\ln x)\right|_{x=10} =\frac1{10}. \]

____ **T21.**

\[ \int_{-16}^{-2}\frac{dx}{x}=3\ln2. \]

____ **T22.** If \(a>0\) and \(b>0\), then

\[ \ln(a+b)=\ln a+\ln\left(1+\frac ba\right). \]

### 選擇題

#### ____ M5.

Suppose that the function \(L\) is defined by

\[ L(x)=\int_1^x\frac1t\,dt,\qquad x>0. \]

Which of the following are true?

- A. \(L\) is increasing and concave downward on \((0,\infty)\).
- B. \(L(e)=1\).
- C. The range of \(L\) is \(\mathbb R\).
- D. \(L\left(\dfrac12\right)>0\).

#### ____ M6.

Suppose that \(x<1\). Which of the following expressions are equal to

\[ \ln[(x-1)(x-3)]? \]

- A. \(\ln(x-1)+\ln(x-3)\).
- B. \(\ln(1-x)+\ln(3-x)\).
- C. \(\ln|x-1|+\ln|x-3|\).
- D. \(\ln|x^2-4x+3|\).

#### ____ M7.

Let

\[ y=x\sqrt{x^2+1}. \]

Which of the following are true?

- A. For \(x\neq0\),

\[ \ln|y|=\ln|x|+\frac12\ln(x^2+1). \]

- B. \(y'(0)\) does not exist because \(\ln|y|\) is undefined at \(x=0\).
    
- C. For all \(x\in\mathbb R\),
    

\[ y'=y\left(\frac1x+\frac{x}{x^2+1}\right). \]

- D. \(y'(0)=1\).

#### ____ M8.

Suppose that

\[ F(x)=\int_0^x\frac{2t}{1+t^2}\,dt. \]

Which of the following are true?

- A. \(F(x)=\ln(1+x^2)\) for all \(x\in\mathbb R\).
- B. \(F(x)=2\ln\sqrt{1+x^2}\) for all \(x\in\mathbb R\).
- C. \(F'(0)=0\).
- D. \(F\) is one-to-one on \(\mathbb R\).

#### ____ M9.

Let \(f(x)=\ln(4-x^2)\).

Which of the following are true?

- A. The domain of \(f\) is \([-2,2]\).
- B. The graph of \(f\) has \(x\)-intercepts at \(x=\pm\sqrt3\).
- C. The lines \(x=-2\) and \(x=2\) are vertical asymptotes of the graph of \(f\).
- D. \(f\) has a local minimum at \(x=0\).

---

# §6.3* The Natural Exponential Function ★★★

### 是非題

____ **T23.** You can always divide by \(e^x\).

____ **T24.** The inverse function of \(y=e^{3x}\) is \(y=\dfrac13\ln x\).

____ **T25.** \(e^{\ln x}=x\) for every real number \(x\).

____ **T26.** There exists exactly one positive real number \(y\) such that \(\ln y=\sqrt2\).

____ **T27.** You can always divide by \(e^x-1\).

____ **T28.** The inverse function of \(y=e^{3x}+1\) is \(y=\dfrac13\ln x\).

____ **T29.** For all \(x\in\mathbb R\), \(\ln(e^x)=x\).

____ **T30.** The graph of \(y=e^{-x}\sin x\) never crosses its horizontal asymptote \(y=0\).

### 選擇題

#### ____ M10.

Which of the following are equal to \(e^{\sqrt2}\)?

- A. \(\exp(\sqrt2)\).
- B. The positive real number \(y\) satisfying \(\displaystyle\int_y^1\frac1t\,dt=\sqrt2\).
- C. \(\dfrac{e^{1+\sqrt2}}{e}\).
- D. \(\left(e^{\sqrt2/2}\right)^2\).

#### ____ M11.

Let \(f(x)=xe^{-x}\) for all \(x\in\mathbb R\).

Which of the following are true?

- A. \(f'(x)=e^{-x}(1-x)\).
- B. The absolute maximum value of \(f\) is \(1\).
- C. The graph of \(f\) has a horizontal tangent at \(x=0\).
- D. \(f\) is decreasing on \((1,\infty)\).

#### ____ M12.

Consider the definite integral

\[ I=\int_0^1xe^{-x^2}\,dx. \]

Which of the following are true?

- A. \(\displaystyle I=\frac12\int_0^1e^{-u}\,du\).
    
- B. \(\displaystyle I=\int_0^1e^{-u}\,du\).
    
- C. \(\displaystyle I=\frac{1-e^{-1}}2\).
    
- D. \(\displaystyle I=\frac12\int_0^{-1}e^u\,du\).
    

#### ____ M13.

Let \(f(x)=\ln(e^x+1)\) for all \(x\in\mathbb R\).

Which of the following are true?

- A. The domain of \(f^{-1}\) is \(\mathbb R\).
- B. \(f^{-1}(x)=\ln(e^x-1)\) for \(x>0\).
- C. \(f^{-1}(x)=\ln(e^x)-1\) for \(x>0\).
- D. The graph of \(f^{-1}\) is obtained by reflecting the graph of \(f\) about the \(x\)-axis.

---

# 答案與解析

## 快速對答案

### 是非題

|題號|1|2|3|4|5|
|---|---|---|---|---|---|
|T1–T5|T|F|F|T|T|
|T6–T10|F|T|F|F|T|
|T11–T15|T|F|F|T|F|
|T16–T20|T|T|F|F|T|
|T21–T25|F|T|T|T|F|
|T26–T30|T|F|F|T|F|

### 選擇題

|題號|M1|M2|M3|M4|M5|M6|M7|
|---|---|---|---|---|---|---|---|
|答案|ABD|C|AC|BD|ABC|BCD|AD|
|題號|M8|M9|M10|M11|M12|M13||
|答案|ABC|BC|ACD|AD|AC|B||

---

# §6.1 答案與解析

### T1

**T**

# 由反函數的消去律（Cancellation Equations），

\[ f^{-1}(f(x))=x \]

# 對所有 \(x\in\operatorname{Dom}(f)\) 成立。

# 因為 \(\operatorname{Dom}(f)=\mathbb R\)，故 \(6\) 必然在定義域內。

〔出處：Ch. 6 Review T/F #1 原題｜手法：M1〕

### T2

**F**

# 反例取 \(f(x)=x^3-2\)，連續、可微且一對一。

\[ f(2)=6,\qquad f^{-1}(6)=2. \]

# 由反函數微分定理，

\[ (f^{-1})'(6)=\frac1{f'(2)} =\frac1{12}. \]

# 但

\[ \frac1{f'(6)}=\frac1{108}. \]

# 正確公式為

\[ \boxed{(f^{-1})'(a)=\frac1{f'(f^{-1}(a))}} \]

# 且分母必須不為零。

〔出處：Ch. 6 Review T/F #2 原題｜手法：M1〕

### T3

**F**

# 取 \(x_1=-\dfrac\pi3\)、\(x_2=\dfrac\pi3\)，兩者均在指定區間內。

\[ \cos\left(-\frac\pi3\right) =\cos\left(\frac\pi3\right) =\frac12. \]

# 不同輸入具有相同輸出，違反一對一函數的定義。

〔出處：Ch. 6 Review T/F #3 原題｜手法：M1〕

### T4

**T**

# 由嚴格遞增函數與一對一函數的定義，

\[ x_1<x_2\implies f(x_1)<f(x_2). \]

# 因此不同輸入必有不同輸出，故 \(f\) 為一對一函數。

〔出處：§6.1 Definition，p.412，觀念自擬｜手法：M3〕

### T5

**T**

# \(f(x)=\cos x\) 在 \((0,\pi)\) 上滿足

\[ f'(x)=-\sin x<0. \]

# 因此 \(f\) 在 \([0,\pi]\) 上嚴格遞減，符合一對一函數的定義。

〔出處：Ch. 6 Review T/F #3 改寫｜手法：M2〕

### T6

**F**

# 反例取

\[ f(x)=\frac{x}{\sqrt{1+x^2}}. \]

# 其定義域為 \(\mathbb R\)，且

\[ f'(x)=\frac1{(1+x^2)^{3/2}}>0. \]

# 因此 \(f\) 為一對一函數，但

\[ -1<f(x)<1. \]

# \(6\) 不在 \(f\) 的值域內，故 \(f^{-1}(6)\) 沒有定義。

〔出處：Ch. 6 Review T/F #1 改寫｜手法：M2、M3〕

### T7

**T**

# 因為 \(f\) 為一對一函數且 \(f(6)=6\)，

\[ f^{-1}(6)=6. \]

# 又因 \(f'(6)\neq0\)，符合反函數微分定理。

\[ (f^{-1})'(6) =\frac1{f'(f^{-1}(6))} =\frac1{f'(6)}. \]

〔出處：Ch. 6 Review T/F #2 改寫｜手法：M3〕

### T8

**F**

# 反例取 \(f(x)=x^3\)。

# \(f\) 在 \(\mathbb R\) 上處處可微且為一對一函數，但

\[ f^{-1}(x)=\sqrt[3]{x}. \]

# 在 \(x=0\)，由導數定義，

\[ \lim_{h\to0}\frac{\sqrt[3]h-0}{h} =\lim_{h\to0}\frac1{h^{2/3}} =+\infty. \]

# 故 \((f^{-1})'(0)\) 不存在。

# 缺少的條件為 \(f'(f^{-1}(0))\neq0\)。

〔出處：§6.1 反函數微分定理，p.416，改寫｜手法：M3、M5〕

### T9

**F**

# 反例取定義於 \([0,2]\) 的函數

\[ f(x)= \begin{cases} 1,&x=0,\\ 0,&x=1,\\ x,&x\neq0,1. \end{cases} \]

# 此函數將 \(0\) 和 \(1\) 的函數值交換，其餘保持不變，因此仍為一對一函數。

# 但

\[ f(0)=1>f(1)=0<f(2)=2. \]

# 故既非嚴格遞增，也非嚴格遞減。

〔出處：§6.1 一對一函數定義，自擬｜手法：M4〕

### T10

**T**

# 由連續一對一函數的嚴格單調性，使用介值定理即可證明。

# 若函數在區間內不具嚴格單調性，則存在 \(x_1<x_2<x_3\)，使 \(f(x_2)\) 高於或低於兩側函數值。

# 例如 \(f(x_2)>\max\{f(x_1),f(x_3)\}\)，取

\[ \max\{f(x_1),f(x_3)\}<k<f(x_2). \]

# 由介值定理，左右兩側各有一點的函數值為 \(k\)，違反一對一性。另一種情形同理。

〔出處：§6.1 一對一函數定義與介值定理，自擬｜手法：M3〕

---

### M1

**A、B、D**

# **A ✓**　由反函數定義，\(f(7)=3\iff f^{-1}(3)=7\)。

# **B ✓**　因為 \(f'(7)=8\neq0\)，由反函數微分定理，

\[ (f^{-1})'(3)=\frac1{f'(7)}=\frac18. \]

# **C ✗**　反例取 \(f(x)=8x-53\)，符合所有題設，但

\[ f^{-1}(7)=\frac{7+53}{8}=\frac{15}{2}\neq3. \]

# 混淆原函數與反函數的輸入、輸出。

# **D ✓**　反函數經過 \((3,7)\)，且該點的切線斜率為 \(\dfrac18\)。

\[ y-7=\frac18(x-3). \]

〔出處：Ch. 6 Review Exercise 3，p.517，改寫｜手法：C1、D4、D7〕

### M2

**C**

課本第 416 頁的反函數微分定理需要逐一檢查：

1. \(f\) 為一對一函數。
2. \(f\) 可微。
3. \(a\) 位於 \(f\) 的值域內。
4. \(f'(f^{-1}(a))\neq0\)。

# **A ✗**　\(f^{-1}(0)=0\)，但 \(f'(0)=0\)。反函數微分公式的分母為零。

# **B ✗**　\(f(-1)=f(1)=0\)，違反一對一性，無法在整個實數域上定義反函數。

# **C ✓**　

\[ f'(x)=2+\cos x\geq1>0. \]

# 因此 \(f\) 嚴格遞增，且 \(f(0)=0\)、\(f'(0)=3\neq0\)，全部條件成立。

# **D ✗**　\(f(x)=\sqrt[3]x\) 雖然一對一，但在 \(x=0\) 不可微，不符合定理假設。

**特別注意 D。** 其反函數 \(f^{-1}(x)=x^3\) 在 \(0\) 確實可微，但題目問的是是否符合定理的全部假設。

〔出處：§6.1 反函數微分定理，p.416，自擬｜手法：C2、D5、D6〕

### M3

**A、C**

由

\[ y=x^2,\qquad -2\leq x\leq0 \]

解得

\[ x=-\sqrt y. \]

因此

\[ f^{-1}(x)=-\sqrt x,\qquad 0\leq x\leq4. \]

# **A ✓**　原函數的值域為 \([0,4]\)，因此反函數定義域為 \([0,4]\)。

# **B ✗**　原函數的輸入被限制在非正數，應選負平方根。

# **C ✓**　原函數在區間 \([-2,0]\) 上連續且一對一，由反函數連續性定理，反函數也連續。

# **D ✗**　

\[ (f^{-1})'(1) =\frac1{f'(-1)} =-\frac12. \]

# 遺漏負平方根造成的負號。

〔出處：§6.1 Example 6 觀念改寫，p.417｜手法：C1、D1、D7〕

### M4

**B、D**

首先計算

\[ f'(x)=2-\sin x\geq1>0. \]

# **A ✗**　\(f^{-1}(1)=0\)，但

\[ \frac1{f(1)}=\frac1{2+\cos1}>0. \]

# 混淆反函數與倒數。

# **B ✓**　\(f\) 嚴格遞增，符合水平線測試（Horizontal Line Test）。

# **C ✗**　因為 \(f(0)=2(0)+\cos0=1\)，所以 \(f^{-1}(1)=0\)。

# **D ✓**　

\[ (f^{-1})'(1) =\frac1{f'(0)} =\frac1{2-\sin0} =\frac12. \]

〔出處：§6.1 Example 7，p.418｜手法：C1、D6、D7〕

---

# §6.2* 答案與解析

### T11

**T**

# 由自然對數的導函數公式，

\[ \frac d{dx}\ln x=\frac1x>0 \qquad(x>0). \]

# 因此 \(\ln x\) 在 \((0,\infty)\) 上嚴格遞增。

# 當 \(0<a<b\) 時，必有 \(\ln a<\ln b\)。

〔出處：Ch. 6 Review T/F #5 原題｜手法：M1〕

### T12

**F**

# 反例取 \(a=b=1\)。

\[ \ln(a+b)=\ln2>0, \]\[ \ln a+\ln b=0+0=0. \]

# 正確的對數乘法性質為

\[ \ln(ab)=\ln a+\ln b. \]

〔出處：Ch. 6 Review T/F #8 原題｜手法：M1〕

### T13

**F**

# 反例取 \(x=e\)。

\[ (\ln e)^6=1^6=1, \]\[ 6\ln e=6. \]

# 正確公式為

\[ \ln(x^6)=6\ln x\qquad(x>0). \]

# 次方作用於對數函數值與作用於真數，是兩種不同運算。

〔出處：Ch. 6 Review T/F #9 原題｜手法：M1〕

### T14

**T**

# 由自然對數的定義及商法則，

\[ \ln\frac1{10} =\ln1-\ln10 =-\ln10. \]

# 而

\[ \ln10=\int_1^{10}\frac{dx}{x}. \]

# 故原等式成立。

〔出處：Ch. 6 Review T/F #16 原題｜手法：M1〕

### T15

**F**

# \(\ln10\) 是常數，因此

\[ \frac d{dx}(\ln10)=0\neq\frac1{10}. \]

# 題目混淆了「常數的導數」與「函數在指定點的導數值」。

〔出處：Ch. 6 Review T/F #11 原題｜手法：M1〕

### T16

**T**

# \(1/x\) 在 \([2,16]\) 上連續，由 FTC Part 2 與自然對數性質，

\[ \begin{aligned} \int_2^{16}\frac{dx}{x} &=\ln16-\ln2\\ &=\ln8\\ &=3\ln2. \end{aligned} \]

〔出處：Ch. 6 Review T/F #17 原題｜手法：M1〕

### T17

**T**

# 當 \(x\neq0\) 時，\(|x|>0\)，且 \(x^6=|x|^6\)。

# 由自然對數的冪次法則，

\[ \ln(x^6) =\ln(|x|^6) =6\ln|x|. \]

# 絕對值使公式在 \(x<0\) 時仍有定義。

〔出處：Ch. 6 Review T/F #9 改寫｜手法：M2、M3〕

### T18

**F**

# 反例取 \(x=\dfrac12\)。

\[ \ln\frac12=-\ln2, \]

但

\[ \int_{1/2}^1\frac1t\,dt=\ln2. \]

# 由自然對數的定義，正確公式為

\[ \boxed{ \ln x=\int_1^x\frac1t\,dt =-\int_x^1\frac1t\,dt} \]

〔出處：Ch. 6 Review T/F #16 改寫、§6.2* p.451｜手法：M2、M5〕

### T19

**F**

# 反例取

\[ F(x)= \begin{cases} \ln(-x)+1,&x<0,\\ \ln x,&x>0. \end{cases} \]

# 當 \(x<0\) 時，

\[ F'(x)=\frac1{-x}(-1)=\frac1x. \]

# 當 \(x>0\) 時，\(F'(x)=1/x\)。

# 但沒有單一常數 \(C\) 能夠表示上述函數。最一般形式為

\[ \boxed{ F(x)= \begin{cases} \ln|x|+C_1,&x<0,\\ \ln|x|+C_2,&x>0. \end{cases}} \]

〔出處：§6.2* Example 10、Formula 8，pp.455–456，結合 §3.9｜手法：M5〕

### T20

**T**

# 由自然對數的導函數公式，因為 \(10>0\)，

\[ \left.\frac d{dx}\ln x\right|_{x=10} =\left.\frac1x\right|_{x=10} =\frac1{10}. \]

# 此題先求導函數，再代入 \(x=10\)。

〔出處：Ch. 6 Review T/F #11 改寫｜手法：M2〕

### T21

**F**

# \(1/x\) 在 \([-16,-2]\) 上連續，由 FTC Part 2，

\[ \begin{aligned} \int_{-16}^{-2}\frac{dx}{x} &=[\ln|x|]_{-16}^{-2}\\ &=\ln2-\ln16\\ &=-3\ln2. \end{aligned} \]

# 也可以直接觀察被積函數在整個區間皆為負，積分不可能為正。

〔出處：Ch. 6 Review T/F #17 改寫｜手法：M2、M6〕

### T22

**T**

# 因為 \(a>0\)、\(b>0\)，所以 \(1+\dfrac ba>0\)。

# 由自然對數乘法性質，

\[ \begin{aligned} \ln(a+b) &=\ln\left[a\left(1+\frac ba\right)\right]\\ &=\ln a+\ln\left(1+\frac ba\right). \end{aligned} \]

〔出處：Ch. 6 Review T/F #8 改寫｜手法：M2、M6〕

---

### M5

**A、B、C**

由課本自然對數的定義，

\[ L(x)=\ln x,\qquad x>0. \]

# **A ✓**　由 FTC Part 1，

\[ L'(x)=\frac1x>0,\qquad L''(x)=-\frac1{x^2}<0. \]

# 因此函數遞增且凹口向下。

# **B ✓**　根據課本對 \(e\) 的定義，

\[ \boxed{\ln e=1} \]

# 所以 \(\displaystyle L(e)=\int_1^e\frac1t\,dt=1\)。

# **C ✓**　自然對數連續，且

\[ \lim_{x\to0^+}\ln x=-\infty, \qquad \lim_{x\to\infty}\ln x=\infty. \]

# 由介值定理，值域為 \(\mathbb R\)。

# **D ✗**　積分上下限的順序相反，

\[ L\left(\frac12\right) =-\int_{1/2}^1\frac1t\,dt =-\ln2<0. \]

# 被積函數為正，仍須檢查積分方向。

〔出處：§6.2* Definition、Properties、Definition of \(e\)，pp.451–453｜手法：C4、D6〕

### M6

**B、C、D**

已知 \(x<1\)，因此

\[ x-1<0,\qquad x-3<0, \]

但

\[ (x-1)(x-3)>0. \]

# **A ✗**　\(\ln(x-1)\)、\(\ln(x-3)\) 在此條件下均沒有實數值。乘積為正無法保證個別因數也為正。

# **B ✓**　因為

\[ (x-1)(x-3)=(1-x)(3-x) \]

# 且兩個新因數皆為正，故可使用對數乘法性質。

# **C ✓**　

\[ \begin{aligned} \ln[(x-1)(x-3)] &=\ln|(x-1)(x-3)|\\ &=\ln|x-1|+\ln|x-3|. \end{aligned} \]

# **D ✓**　展開乘積，

\[ x^2-4x+3=(x-1)(x-3)>0. \]

# 因此加入絕對值不改變原本的數值。

〔出處：§6.2* Laws of Logarithms、Example 10 觀念自擬｜手法：C3、D5、D6〕

### M7

**A、D**

這一題必須分成 \(x\neq0\) 和 \(x=0\) 兩種情況。

**當 \(x\neq0\) 時**

取自然對數，

\[ \ln|y|=\ln|x|+\frac12\ln(x^2+1). \]

兩邊微分，

\[ \frac{y'}y=\frac1x+\frac{x}{x^2+1}. \]

整理得到

\[ \begin{aligned} y' &=x\sqrt{x^2+1} \left(\frac1x+\frac{x}{x^2+1}\right)\\ &=\frac{2x^2+1}{\sqrt{x^2+1}}. \end{aligned} \]

**當 \(x=0\) 時**

回到原函數，使用導數定義。

\[ \begin{aligned} y'(0) &=\lim_{h\to0} \frac{h\sqrt{h^2+1}-0}{h}\\ &=\lim_{h\to0}\sqrt{h^2+1}\\ &=1. \end{aligned} \]

# **A ✓**　\(x\neq0\) 時，\(y\neq0\)，可合法使用 \(\ln|y|\) 及對數性質。

# **B ✗**　對數微分在 \(0\) 無法直接使用，但原函數仍可微。混淆解題方法的適用條件與導數的存在性。

# **C ✗**　右式含有 \(1/x\)，在 \(x=0\) 沒有定義，因此不能宣稱對所有實數成立。

# **D ✓**　直接使用導數定義得到 \(y'(0)=1\)。

〔出處：§6.2* Example 14、Logarithmic Differentiation，p.457，觀念自擬｜手法：C1、D5、D6〕

### M8

**A、B、C**

# **A ✓**　令 \(u=1+t^2\)，由定積分代換法則，

\[ F(x)=\int_1^{1+x^2}\frac1u\,du =\ln(1+x^2). \]

# 因為 \(1+x^2>0\)，所以對所有實數皆成立。

# **B ✓**　由對數冪次性質，

\[ 2\ln\sqrt{1+x^2} =2\cdot\frac12\ln(1+x^2) =\ln(1+x^2). \]

# **C ✓**　由 FTC Part 1，

\[ F'(x)=\frac{2x}{1+x^2} \implies F'(0)=0. \]

# **D ✗**　\(F(1)=F(-1)=\ln2\)。不同輸入得到相同輸出，違反一對一性。

〔出處：§6.2* Example 11，p.456，結合 FTC Part 1｜手法：C3、D5〕

### M9

**B、C**

# **A ✗**　必須滿足真數嚴格大於零。

\[ 4-x^2>0\iff -2<x<2. \]

# 定義域為 \((-2,2)\)，兩個端點均不能包含。

# **B ✓**　

\[ \ln(4-x^2)=0 \iff4-x^2=1 \iff x=\pm\sqrt3. \]

# **C ✓**　

\[ \lim_{x\to-2^+}\ln(4-x^2)=-\infty, \]\[ \lim_{x\to2^-}\ln(4-x^2)=-\infty. \]

# 因此兩條直線均為垂直漸近線。

# **D ✗**　

\[ f'(x)=\frac{-2x}{4-x^2}. \]

# 導數在 \(0\) 由正變負，故 \(x=0\) 為局部極大值的位置。只看 \(f'(0)=0\) 無法判斷極值類型。

〔出處：§6.2* Example 9，p.455｜手法：C1、D2、D3〕

---

# §6.3* 答案與解析

### T23

**T**

# 由自然指數函數的定義，\(\exp\) 是 \(\ln\) 的反函數。

# \(\ln\) 的定義域為 \((0,\infty)\)，所以 \(\exp\) 的值域為 \((0,\infty)\)。

\[ e^x>0\qquad\text{for all }x\in\mathbb R. \]

# 因此 \(e^x\) 永遠不會等於零。

〔出處：Ch. 6 Review T/F #7 原題｜手法：M1〕

### T24

**T**

# 由自然指數函數與自然對數的反函數關係，

\[ y=e^{3x} \iff\ln y=3x \iff x=\frac13\ln y. \]

# 交換變數得到

\[ f^{-1}(x)=\frac13\ln x,\qquad x>0. \]

〔出處：Ch. 6 Review T/F #12 原題｜手法：M1〕

### T25

**F**

# 反例取 \(x=0\)。

# \(\ln0\) 沒有定義，因此 \(e^{\ln0}\) 也沒有定義。

# 正確的消去公式為

\[ \boxed{e^{\ln x}=x\qquad(x>0)} \]

〔出處：§6.3* Cancellation Equations，p.460，改寫｜手法：M3〕

### T26

**T**

# 自然對數是一個嚴格遞增的連續函數，且值域為 \(\mathbb R\)。

# 因為 \(\sqrt2\in\mathbb R\)，所以存在唯一 \(y>0\) 滿足

\[ \ln y=\sqrt2. \]

# 根據自然指數函數的定義，

\[ \boxed{y=\exp(\sqrt2)=e^{\sqrt2}}. \]

# 指數為無理數並不影響反函數的定義。

〔出處：§6.3* Definition of the Natural Exponential Function，p.460｜手法：M5、M6〕

### T27

**F**

# 反例取 \(x=0\)。

\[ e^0-1=1-1=0. \]

# 雖然 \(e^x\) 恆為正數，但 \(e^x-1\) 可能等於零。

〔出處：Ch. 6 Review T/F #7 改寫｜手法：M2〕

### T28

**F**

# 由

\[ y=e^{3x}+1 \]

# 得

\[ y-1=e^{3x} \iff x=\frac13\ln(y-1). \]

# 正確反函數為

\[ f^{-1}(x)=\frac13\ln(x-1),\qquad x>1. \]

# 亦可取 \(f(0)=2\)，故 \(f^{-1}(2)=0\)，但題目公式給出 \(\dfrac13\ln2\neq0\)。

〔出處：Ch. 6 Review T/F #12 改寫｜手法：M2〕

### T29

**T**

# 由反函數消去律，因為所有實數 \(x\) 都滿足 \(e^x>0\)，所以 \(\ln(e^x)\) 永遠有定義。

\[ \boxed{\ln(e^x)=x\qquad(x\in\mathbb R)} \]

〔出處：§6.3* Cancellation Equations，p.460｜手法：M3〕

### T30

**F**

# 首先，由

\[ |e^{-x}\sin x|\leq e^{-x} \]

# 且 \(\displaystyle\lim_{x\to\infty}e^{-x}=0\)，利用夾擠定理得到

\[ \lim_{x\to\infty}e^{-x}\sin x=0. \]

# 因此 \(y=0\) 確實是水平漸近線。

# 然而對每個整數 \(n\)，

\[ e^{-n\pi}\sin(n\pi)=0. \]

# 且 \(\sin x\) 在這些點會變號，故函數圖形可以無限多次穿越水平漸近線。

〔出處：§6.3* Example 5 觀念改寫，結合 Midterm 2 Part I(e)｜手法：M5、M6〕

---

### M10

**A、C、D**

# **A ✓**　由課本自然指數函數的定義，對所有實數 \(x\)，

\[ e^x=\exp(x). \]

# **B ✗**　積分上下限交換會改變符號。

\[ \int_y^1\frac1t\,dt=-\ln y=\sqrt2. \]

# 因此 \(\ln y=-\sqrt2\)，得到 \(y=e^{-\sqrt2}\)。

# **C ✓**　由自然指數函數的商法則，

\[ \frac{e^{1+\sqrt2}}e =e^{1+\sqrt2-1} =e^{\sqrt2}. \]

# **D ✓**　由自然指數函數的冪次法則，外層指數 \(2\) 是有理數，符合本節定理條件。

\[ \left(e^{\sqrt2/2}\right)^2 =e^{2(\sqrt2/2)} =e^{\sqrt2}. \]

〔出處：§6.3* Definition、Laws of Exponents，pp.460–462｜手法：C3、D1、D6〕

### M11

**A、D**

# **A ✓**　由乘法律與自然指數函數的連鎖律，

\[ f'(x)=e^{-x}-xe^{-x}=e^{-x}(1-x). \]

# **B ✗**　因為 \(e^{-x}>0\)，導數在 \(x=1\) 由正變負。

\[ \max f=f(1)=\frac1e. \]

# \(1\) 是取得最大值的位置，並非最大值本身。

# **C ✗**　

\[ f'(0)=e^0(1-0)=1\neq0. \]

# \(f(0)=0\) 只能表示函數圖形通過原點。

# **D ✓**　當 \(x>1\) 時，\(e^{-x}>0\) 且 \(1-x<0\)，因此 \(f'(x)<0\)。

〔出處：§6.3* Example 6，p.463｜手法：C1、D1、D7〕

### M12

**A、C**

# **A ✓**　令 \(u=x^2\)，則 \(du=2x\,dx\)。

\[ I=\frac12\int_0^1e^{-u}\,du. \]

# **B ✗**　漏掉 \(x\,dx=\dfrac12du\) 中的係數 \(\dfrac12\)。

# **C ✓**　

\[ \begin{aligned} I&=\frac12[-e^{-u}]_0^1\\ &=\frac{1-e^{-1}}2. \end{aligned} \]

# **D ✗**　若令 \(u=-x^2\)，則 \(du=-2x\,dx\)，故

\[ I=-\frac12\int_0^{-1}e^u\,du. \]

# 題目漏掉負號，也可以由原積分為正、選項積分為負快速排除。

〔出處：§6.3* Integration、Example 8–9 觀念改寫｜手法：C3、D1〕

### M13

**B**

由

\[ y=\ln(e^x+1) \]

得到

\[ e^y=e^x+1 \]\[ e^x=e^y-1 \]\[ x=\ln(e^y-1). \]

# **A ✗**　因為 \(e^x>0\)，所以 \(\ln(e^x+1)>0\)。且任意 \(y>0\) 均能由上式解出對應的實數 \(x\)，故反函數的定義域為 \((0,\infty)\)。

# **B ✓**　交換變數得到

\[ \boxed{f^{-1}(x)=\ln(e^x-1),\qquad x>0.} \]

# **C ✗**　\(\ln(e^x-1)\neq\ln(e^x)-1\)。例如 \(x=\ln2\) 時，正確值為 \(0\)，選項給出 \(\ln2-1\neq0\)。

# **D ✗**　反函數圖形由原函數圖形對直線 \(y=x\) 鏡射得到。對 \(x\) 軸鏡射會得到 \(y=-f(x)\)。

〔出處：§6.1 反函數求法、§6.3* 反函數定義，自擬｜手法：C1、D1、D6〕

---

# Chapter 6 考前重點整理

## 一、反函數微分最容易出錯的地方

你可以直接把反函數微分公式記成一組座標與斜率的對應關係。

假設 \(f\) 符合反函數微分定理的條件，且

\[ f(a)=b,\qquad f'(a)=m\neq0. \]

||\(f\)|\(f^{-1}\)|
|---|---|---|
|通過的點|\((a,b)\)|\((b,a)\)|
|函數值|\(f(a)=b\)|\(f^{-1}(b)=a\)|
|切線斜率|\(f'(a)=m\)|\((f^{-1})'(b)=1/m\)|

因此

\[ \boxed{(f^{-1})'(b)=\frac1{f'(a)}} \]

### 四種容易混淆的記號

|記號|意義|
|---|---|
|\(f^{-1}(x)\)|反函數|
|\([f(x)]^{-1}\)|\(\dfrac1{f(x)}\)|
|\((f^{-1})'(x)\)|反函數的導函數|
|\(\dfrac1{f'(x)}\)|原函數導數的倒數|

尤其要記得：

\[ (f^{-1})'(x) =\frac1{f'(f^{-1}(x))} \]

一般情況下，

\[ (f^{-1})'(x)\neq\frac1{f'(x)}. \]

---

## 二、什麼時候拆開 \(\ln\) 必須加絕對值？

這是你先前特別提到的弱點。

### 情況一：已知所有因數均為正

當 \(x>2\)，

\[ \ln[(x-1)(x-2)] =\ln(x-1)+\ln(x-2). \]

此時可以直接拆開。

### 情況二：只知道乘積為正

例如

\[ y=\ln[(x-1)(x-2)]. \]

先求定義域。

\[ (x-1)(x-2)>0 \]\[ \implies x<1\quad\text{or}\quad x>2. \]

若直接寫成

\[ \ln(x-1)+\ln(x-2), \]

就會失去 \(x<1\) 這整段定義域。

因此在原函數的定義域上應寫成

\[ \boxed{ \ln[(x-1)(x-2)] =\ln|x-1|+\ln|x-2|} \]

但必須保留原本的定義域限制，因為右式單獨看時還會在 \(1<x<2\) 有定義。

### 情況三：真數包含偶次方

\[ \boxed{\ln(x^2)=2\ln|x|\qquad(x\neq0)} \]

例如 \(x=-2\)，

\[ \ln((-2)^2)=\ln4=2\ln2. \]

若寫成 \(2\ln(-2)\)，就沒有實數值。

### 最值得記住的三條公式

\[ \boxed{\ln|uv|=\ln|u|+\ln|v|} \]\[ \boxed{\ln\left|\frac uv\right| =\ln|u|-\ln|v|} \]\[ \boxed{\frac d{dx}\ln|u(x)| =\frac{u'(x)}{u(x)}} \]

前兩式要求 \(u,v\neq0\)，最後一式要求 \(u\) 可微且 \(u(x)\neq0\)。

---

## 三、對數微分遇到 \(x=0\) 到底要怎麼處理？

先看三個看似相近的函數。

| 函數 | \(x=0\) 時能否直接取 \(\ln|y|\) | \(y'(0)\) |  
|---|---|---|  
| \(y=x^2\) | ❌ | \(0\) |  
| \(y=x\sqrt{1+x^2}\) | ❌ | \(1\) |  
| \(y=\sqrt[3]x\) | ❌ | 不存在 |

這三個函數在 \(x=0\) 都無法直接使用對數微分，導數卻有三種不同結果。

因此，當你使用對數微分時：

1. 先確認原函數的定義域。
2. 找出所有使 \(y=0\) 的點。
3. 在 \(y\neq0\) 的區域使用 \(\ln|y|\)。
4. 回到原函數，另外檢查先前排除的點。

還要注意，真正造成問題的是 **\(y=0\)**。即使 \(x=0\)，只要 \(y(0)\neq0\)，依然可能合法使用對數微分。

---

## 四、為什麼 \(e^x\) 可以接受無理數？

這是你這版課本 §6.2*、§6.3* 最重要的定義順序。

#chatgpt-mermaid-_r_5s4_{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;font-size:14px;fill:rgb(255, 255, 255);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_5s4_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_5s4_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_5s4_ .error-icon{fill:rgba(255, 255, 255, 0.03137254901960784);}#chatgpt-mermaid-_r_5s4_ .error-text{fill:rgb(255, 255, 255);stroke:rgb(255, 255, 255);}#chatgpt-mermaid-_r_5s4_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_5s4_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_5s4_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_5s4_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_5s4_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_5s4_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_5s4_ .marker{fill:rgba(255, 255, 255, 0.4980392156862745);stroke:rgba(255, 255, 255, 0.4980392156862745);}#chatgpt-mermaid-_r_5s4_ .marker.cross{stroke:rgba(255, 255, 255, 0.4980392156862745);}#chatgpt-mermaid-_r_5s4_ svg{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;font-size:14px;}#chatgpt-mermaid-_r_5s4_ p{margin:0;}#chatgpt-mermaid-_r_5s4_ .label{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;color:rgb(255, 255, 255);}#chatgpt-mermaid-_r_5s4_ .cluster-label text{fill:rgb(255, 255, 255);}#chatgpt-mermaid-_r_5s4_ .cluster-label span{color:rgb(255, 255, 255);}#chatgpt-mermaid-_r_5s4_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_5s4_ .label text,#chatgpt-mermaid-_r_5s4_ span{fill:rgb(255, 255, 255);color:rgb(255, 255, 255);}#chatgpt-mermaid-_r_5s4_ .node rect,#chatgpt-mermaid-_r_5s4_ .node circle,#chatgpt-mermaid-_r_5s4_ .node ellipse,#chatgpt-mermaid-_r_5s4_ .node polygon,#chatgpt-mermaid-_r_5s4_ .node path{fill:rgb(53, 39, 80);stroke:rgb(120, 73, 209);stroke-width:1px;}#chatgpt-mermaid-_r_5s4_ .rough-node .label text,#chatgpt-mermaid-_r_5s4_ .node .label text,#chatgpt-mermaid-_r_5s4_ .image-shape .label,#chatgpt-mermaid-_r_5s4_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_5s4_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_5s4_ .rough-node .label,#chatgpt-mermaid-_r_5s4_ .node .label,#chatgpt-mermaid-_r_5s4_ .image-shape .label,#chatgpt-mermaid-_r_5s4_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_5s4_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_5s4_ .root .anchor path{fill:rgba(255, 255, 255, 0.4980392156862745)!important;stroke-width:0;stroke:rgba(255, 255, 255, 0.4980392156862745);}#chatgpt-mermaid-_r_5s4_ .arrowheadPath{fill:rgba(255, 255, 255, 0.4980392156862745);}#chatgpt-mermaid-_r_5s4_ .edgePath .path{stroke:rgba(255, 255, 255, 0.4980392156862745);stroke-width:1px;}#chatgpt-mermaid-_r_5s4_ .flowchart-link{stroke:rgba(255, 255, 255, 0.4980392156862745);fill:none;}#chatgpt-mermaid-_r_5s4_ .edgeLabel{background-color:rgba(24, 24, 24, 1);text-align:center;}#chatgpt-mermaid-_r_5s4_ .edgeLabel p{background-color:rgba(24, 24, 24, 1);}#chatgpt-mermaid-_r_5s4_ .edgeLabel rect{opacity:0.5;background-color:rgba(24, 24, 24, 1);fill:rgba(24, 24, 24, 1);}#chatgpt-mermaid-_r_5s4_ .labelBkg{background-color:rgba(24, 24, 24, 0.5);}#chatgpt-mermaid-_r_5s4_ .cluster rect{fill:rgba(255, 255, 255, 0.03137254901960784);stroke:rgba(255, 255, 255, 0.082);stroke-width:1px;}#chatgpt-mermaid-_r_5s4_ .cluster text{fill:rgb(255, 255, 255);}#chatgpt-mermaid-_r_5s4_ .cluster span{color:rgb(255, 255, 255);}#chatgpt-mermaid-_r_5s4_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;font-size:12px;background:rgba(255, 255, 255, 0.03137254901960784);border:1px solid rgba(255, 255, 255, 0.082);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_5s4_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(255, 255, 255);}#chatgpt-mermaid-_r_5s4_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_5s4_ .icon-shape,#chatgpt-mermaid-_r_5s4_ .image-shape{background-color:rgba(24, 24, 24, 1);text-align:center;}#chatgpt-mermaid-_r_5s4_ .icon-shape p,#chatgpt-mermaid-_r_5s4_ .image-shape p{background-color:rgba(24, 24, 24, 1);padding:2px;}#chatgpt-mermaid-_r_5s4_ .icon-shape .label rect,#chatgpt-mermaid-_r_5s4_ .image-shape .label rect{opacity:0.5;background-color:rgba(24, 24, 24, 1);fill:rgba(24, 24, 24, 1);}#chatgpt-mermaid-_r_5s4_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_5s4_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_5s4_ .node .neo-node{stroke:rgb(120, 73, 209);}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_5s4_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_5s4_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_5s4_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_5s4_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].node .neo-line path{stroke:rgb(120, 73, 209);filter:none;}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_5s4_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_5s4_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_5s4_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_5s4_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_5s4_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(206, 176, 251);}#chatgpt-mermaid-_r_5s4_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(206, 176, 251);}#chatgpt-mermaid-_r_5s4_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_5s4_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_5s4_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(23, 12, 38);stroke:rgb(65, 47, 92);stroke-width:1px;}#chatgpt-mermaid-_r_5s4_ .node rect,#chatgpt-mermaid-_r_5s4_ .node circle,#chatgpt-mermaid-_r_5s4_ .node ellipse,#chatgpt-mermaid-_r_5s4_ .node polygon,#chatgpt-mermaid-_r_5s4_ .node path{fill:rgb(44, 24, 74);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_5s4_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_5s4_ .mermaid-decision .label-container{fill:rgb(23, 12, 38);stroke:rgb(65, 47, 92);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_5s4_ .edgePaths .flowchart-link{stroke:rgba(255, 255, 255, 0.498);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_5s4_ .marker{fill:rgba(255, 255, 255, 0.498);stroke:rgba(255, 255, 255, 0.498);}#chatgpt-mermaid-_r_5s4_ :root{--mermaid-font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;}以定積分定義自然對數證明 ln嚴格遞增且值域為所有實數定義滿足 ln e = 1 的常數 e將 ln 的反函數定義為 exp對所有實數 x 定義 eˣ = exp(x)

### Step 1｜定義自然對數

\[ \ln x:=\int_1^x\frac1t\,dt,\qquad x>0. \]

### Step 2｜證明自然對數存在反函數

由 FTC Part 1，

\[ \frac d{dx}\ln x=\frac1x>0. \]

所以 \(\ln x\) 嚴格遞增，具有一對一性。

再由其兩端極限與連續性，

\[ \operatorname{Range}(\ln)=\mathbb R. \]

### Step 3｜定義 \(e\)

課本將 \(e\) 定義為唯一滿足下列條件的正實數：

\[ \boxed{\int_1^e\frac1t\,dt=1} \]

也就是 \(\ln e=1\)。

### Step 4｜定義自然指數函數

\[ \boxed{\exp=\ln^{-1}} \]

因此

\[ \exp(x)=y\iff\ln y=x. \]

### Step 5｜將定義延伸至所有實數

對有理數 \(r\)，由已證明的自然對數性質，

\[ \ln(e^r)=r\ln e=r. \]

故 \(\exp(r)=e^r\)。

接著課本對所有實數定義

\[ \boxed{e^x:=\exp(x)}. \]

所以當你看到 \(e^{\sqrt2}\) 時，可以將它精確理解為：

> 唯一滿足下列積分等式的正實數 \(y\)。

\[ \boxed{\int_1^y\frac1t\,dt=\sqrt2} \]

因為 \(\ln\) 的值域包含所有實數，\(\sqrt2\) 當然也在其中，因此這個數必然存在且唯一。

---

## 五、定義域與值域對照表

|性質|\(\ln x\)|\(e^x\)|
|---|---|---|
|Domain|\((0,\infty)\)|\(\mathbb R\)|
|Range|\(\mathbb R\)|\((0,\infty)\)|
|導函數|\(1/x\)|\(e^x\)|
|二階導函數|\(-1/x^2\)|\(e^x\)|
|Monotonicity|Increasing|Increasing|
|Concavity|Concave downward|Concave upward|
|漸近線|\(x=0\)|\(y=0\)|
|特殊點|\((1,0)\)、\((e,1)\)|\((0,1)\)、\((1,e)\)|
|反函數|\(e^x\)|\(\ln x\)|

兩條消去公式的定義域尤其值得注意。

\[ \boxed{\ln(e^x)=x\quad\text{for all }x\in\mathbb R} \]\[ \boxed{e^{\ln x}=x\quad\text{for }x>0} \]

---

## 六、依照老師習慣，最推薦重做的題目

|優先級|題目|出題特徵|
|---|---|---|
|★★★★★|M2|完整延續期中二 Rolle's Theorem 的假設辨識題型|
|★★★★★|T2、T7、T8、M1|反函數微分公式與分母為零的陷阱|
|★★★★★|T1、T6|只交換函數合成順序，就能改變答案|
|★★★★★|M6、M7|自然對數的絕對值、定義域與零點|
|★★★★★|T26、M10|§6.3* 特有的自然指數函數定義|
|★★★★★|T30|直接針對你第二次期中考答錯的水平漸近線觀念|
|★★★★|T13、T17|對數次方的位置與絕對值|
|★★★★|T15、T20|常數導數與指定點的導數值|
|★★★★|M9、M11|課本 Example 直接拆成四個選項|
|★★★★|T19|§3.9 與 §6.2* 跨章節的反導函數常數問題|

---

**本批驗證紀錄**

- 共 30 題是非題，16T、14F，另有 13 題選擇題，共 52 個選項。
- 全部 11 題範圍內的 Review 原題均已收錄，數值、導函數、定積分與相關反例已使用 SymPy 核對。
- 已排除一般底數的無理次方、反三角函數、雙曲函數及羅必達法則。T10 的單調性結論以介值定理補充證明，標記為自擬題。

下一批為 **§7.1 Integration by Parts（分部積分）**，接著會製作兩份全範圍模擬考卷，各包含 5 題是非題、6 題單複選題，完全使用新題目，並按照你老師兩次期中考的格式與配分出題。

輸入『繼續』產生下一部分