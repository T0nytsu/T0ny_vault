---
course: [PROG1]
semester: "115-1"
tags: [programming, lecture, list-array-set]
source:
  - "Python_List_Array_Set_完整重建教_V2.pdf（W11–W13 List・Array・Set 投影片，106 頁）"
  - "CS231n Python Numpy Tutorial（https://cs231n.github.io/python-numpy-tutorial/）：Containers 與 Numpy 兩節"
created: 2026-12-12
up: "[[PROG1 Index]]"
format: "global 1.0"
---
> [!info] Coverage
> W11–W13：List・Array・Set 投影片 106 頁（封面「List · Array · Set：從保存資料、巢狀走訪到分組與驗證」），依投影片的單元 0–4 排列；每個單元把語法與觀念頁、淺藍觀念統整頁、四頁一組的填空・追蹤・除錯，以及淺黃情境應用頁放在一起。第 5 章是 CS231n 教學的 NumPy 延伸，**選讀**。
>
> 標示方式：`[!tip] Claude 補充` 是 Claude 加的解釋，`[!warning] Claude 提醒` 是考試陷阱，標題有「Claude」的 `[!solution]` 是 Claude 跑程式得到的結果或解答（投影片的填空頁不附答案，答案都是 Claude 執行後寫的）。標題以 `cs231n` 開頭的 callout 是 CS231n Python Numpy Tutorial 裡與本章同範圍的主題（List、Dictionary、Set、Tuple、NumPy）：說明是中文改寫，範例程式是 Claude 依該主題改用本章的資料（Campus、Station、分鐘）寫的，不是原文照抄。其餘內容都來自投影片。輸出一律收在 `[!solution]-` 裡：先預測，再展開。所有程式都用 Python 3.13（NumPy 2.5）跑過。
>
> 頁碼：「對應投影片」寫的是 PDF 頁碼。投影片右下角印的頁碼從第 31 頁起比 PDF 少，中間插入的示意圖頁（42–44、56、58–59、63、65、90）沒有印頁碼。
> 上一個：[[PROG1 Week 10 整理]]

## W11–13：List・Array・Set

對應投影片：W11–13｜1–2。

> [!abstract] 這一章要學什麼？
> 這些資料容器看似只是語法，但真正要選擇的是「**哪些資訊必須保留**」。從數字串列開始，最後完成包含多筆紀錄的小型程式；每個新概念都建立在已學會的 loop、if 和 function 之上。
>
> **先決定問題與資料需求，再選資料結構。**

本單元的學習成果：

| 01 Understand | 02 Reason | 03 Build |
| --- | --- | --- |
| 看懂 List、二維 List 與 Set 的語法及用途。 | 能手算執行過程、預測輸出、指出錯誤。 | 能用 Function 篩選、分組並驗證多筆資料。 |

本章學習地圖（投影片的四個單元，加上一個選讀）：

| 1 List | 2 Array | 3 Set | 4 整合 | 5 選讀 |
| --- | --- | --- | --- | --- |
| 保存一串資料：索引、輸入、走訪、推導式、切片 | Nested List：列與元素、巢狀迴圈、共享參照、Dict | 唯一性：membership、交集、聯集、差集 | 可驗證的紀錄管理：保留、篩選、分組、測試 | cs231n 的 NumPy ndarray |

本章的四種頁面：

| 頁面 | 怎麼讀 |
| --- | --- |
| 語法與觀念 | 左邊是程式與預期輸出；右欄依序是學習目的、程式如何運作、容易誤解、本頁核心。 |
| 觀念統整（淺藍） | 把前面幾頁的程式歸納成規則，再決定下一個操作。 |
| 填空・追蹤・除錯 | 四頁一組：1/4 學生填空 → 2/4 執行追蹤 → 3/4 常見錯誤 → 4/4 參考解答。先寫預測輸出，再寫填空答案；不要先按 Run。 |
| 情境應用與驗證（淺黃） | 以小型程式證明新的資料需求：新增需求、設計決策、驗證焦點、觀察。 |

> [!tip] Claude 補充：這份投影片接在 W10 後面
> 貫穿案例還是 Deck 4–5 與 [[PROG1 Week 10 整理]] 的行程紀錄（`Campus,12.5,45`）。W10 一次只處理一筆紀錄，再把總和存在變數裡；這份投影片要回答下一個問題：**要保留每一筆紀錄時，該用什麼容器？** 第 4 章的 `parse_trip()` 是 [[PROG1 Week 10 整理#W10 整合實作：行程紀錄程式|W10 整合實作]] 那個版本的簡化版（沒有驗證）。
>
> T0ny 把這份投影片標為 W11–W13；[[PROG1 Index]] 的課程進度表寫的是 W12 List・Arrays・Set（講課）、W13 List・Array・Set 講解＋小考（Homework #5），W11 是 Class & Object 講解＋小考。

> [!tip] Claude 補充：CS231n 的哪些部分算同一個範圍
> CS231n Python Numpy Tutorial 的 Python 部分有 Basic data types、Containers（Lists、Dictionaries、Sets、Tuples）、Functions、Classes。和這份投影片重疊的是 **Containers**，補充的內容放在對應的小節裡：
>
> | cs231n 主題 | 放在哪裡 |
> | --- | --- |
> | `pop`、負數切片、`enumerate`、帶 `if` 的推導式 | [[#1.3 加入資料：append、輸入、串接與初始化\|1.3]]、[[#1.4 走訪 List：for、Iterable 與 enumerate\|1.4]]、[[#1.8 推導式的更多用法\|1.8]]、[[#1.9 Slice：切出一段\|1.9]] |
> | Dictionary：`get`、`del`、`KeyError`、`items()`、dict comprehension | [[#2.7 Dictionary 與 Tuple：具名欄位\|2.7]] |
> | Tuple：不可修改、可以當 dict 的 key 與 set 的元素 | [[#2.7 Dictionary 與 Tuple：具名欄位\|2.7]]、[[#3.1 Set 是什麼\|3.1]] |
> | Set：`remove`、重複加入、走訪順序、set comprehension | [[#3.2 建立、走訪 Set 與 membership\|3.2]] |
> | NumPy：arrays、indexing、datatypes、array math、broadcasting | [[#5 選讀：從 Nested List 到 NumPy ndarray（cs231n）\|第 5 章]] |
>
> 投影片第 39 頁明說「本單元的 Array 是 nested lists，不等於 NumPy ndarray 或 array.array」，所以第 5 章是延伸閱讀；考試以第 1–4 章為準。CS231n 寫的是 Python 3.7，這份筆記的程式都在 Python 3.13 跑過，結果相同。

## 0 課程概覽：為什麼不能只保存總和？

對應投影片：W11–13｜3。

**驅動問題：為什麼不能只保存總和？** 三組資料有相同總和，但滿足條件的紀錄數不同：

| 輸入紀錄（分鐘） | 總分鐘 | ≥ 20 分鐘的筆數 |
| --- | --- | --- |
| 10, 20 | 30 | 1 |
| 15, 15 | 30 | 0 |
| 5, 25 | 30 | 1 |

對每筆資料逐一判斷，比只儲存總和有更多可查詢能力。下一步學 List，才能一次保留多個數值。**統計摘要無法還原已丟棄的原始資料。**

> [!tip] Claude 補充：W10 的累加器做不到這件事
> [[PROG1 Week 10 整理#W10 整合實作：行程紀錄程式|W10 的 main()]] 只保存 `count`、`total_km`、`total_min` 三個數字。程式結束時想問「有幾筆 ≥ 20 分鐘？」，原始分鐘已經丟掉了，只能重跑一次輸入。要能事後查詢，就得把每一筆存下來。

## 1 List：保存一串資料

對應投影片：W11–13｜4–38。

從單一數值 → 元素索引 → 資料輸入 → 走訪與推導式 → 切片與常用操作。

### 1.1 建立 List 與正負索引

對應投影片：W11–13｜5–6。

**單一變數與多個元素：一個變數保存一串資料（而非只保留總和）。** 之前用 max 只保留最大值，但排序與逐筆查詢需要完整資料。以 `[]` 建立有順序、可重複的元素集合，每個位置都有索引：

| 元素 | 1809 | 1854 | 1860 | 1891 | 1925 |
| --- | --- | --- | --- | --- | --- |
| 索引 | `[0]` | `[1]` | `[2]` | `[3]` | `[4]` |

```python
a = [1809, 1854, 1860, 1891, 1925]
```

容易誤解：List 是有序序列，並不是只保留一個統計結果。**要能追問單筆資料，就必須保存每筆資料。**

**建立 List 與正負索引。** 索引可以直接指定要取出的元素。第一個索引是 0；-1 表示最後一個元素。

> [!example] 範例：建立 List 與正負索引
> ```python
> primes = [2, 3, 5, 7, 11, 13]
> rainbow = ['Red', 'Orange', 'Yellow',
>            'Green', 'Blue', 'Indigo', 'Violet']
> print(primes[0])
> print(primes[2])
> print(primes[-1])
> print(rainbow[3])
> print(rainbow[-1])
> ```

> [!solution]- 輸出
> ```text
> 2
> 5
> 13
> Green
> Violet
> ```
> 容易誤解：索引越界，例如 `primes[6]`，會發生 `IndexError`（Claude 執行：`IndexError: list index out of range`）。**List 索引從 0 開始；負索引從最後往前數。**

> [!tip] Claude 補充：長度 n 的 List，合法索引只有 2n 個
> `primes` 有 6 個元素：正索引 0–5，負索引 −1 到 −6，所以 `primes[-6]` 是 2、`primes[-1]` 和 `primes[5]`、`primes[len(primes) - 1]` 都是 13。`primes[6]` 與 `primes[-7]` 都是 `IndexError`（Claude 執行確認）。這和 [[PROG1 Deck 5 整理#D5-Q2 如何取出文字的一部分|D5-Q2]] 字串的索引規則完全一樣。

### 1.2 長度與可變性

對應投影片：W11–13｜7–8。

**List 長度與可變性（Mutable）。** 讀取元素和改變元素是不同的能力。`len(list)` 算元素數量；`list[i] = value` 會修改原串列。

> [!example] 範例：List 長度與可變性（Mutable）
> ```python
> primes = [2, 3, 5, 7, 11, 13]
> rainbow = ['Red', 'Orange', 'Yellow']
> print(len(primes))
> print(rainbow[0])
> rainbow[0] = 'red'
> print(rainbow[0])
> # 字串不同：不能直接指定單一字元
> # word = 'Red'
> # word[0] = 'r'   # TypeError
> ```

> [!solution]- 輸出
> ```text
> 6
> Red
> red
> ```
> 容易誤解：String immutable；List mutable。不可將兩者混為一談。Claude 把最後兩行的註解拿掉執行，得到 `TypeError: 'str' object does not support item assignment`；字串要改，只能建立新字串再重新指派，例如 `word = 'r' + word[1:]`（[[PROG1 Deck 5 整理#D5-Q3 如何檢查與修改文字而不破壞意義|D5-Q3]]）。**List 可以原地修改，字串的單一字元不可以。**

> [!note] 觀念統整：索引、長度、修改：一個連續操作
> 01 建立 `[]` → 02 使用 `[i]` 取值 → 03 以 `len()` 計數 → 04 以 `[i] =` 修改。
>
> | 寫法 | 意思 |
> | --- | --- |
> | `primes[0]` | 取第 1 個元素，不是第 0 個實際資料。 |
> | `primes[-1]` | 負索引從右側往回數。 |
> | `len(primes)` | 得到元素個數，而非最後一個索引。 |
> | `primes[0] = 99` | 原始串列內的值改變。 |
>
> 整合結論：**一個 List = 有序位置 + 可存重複資料 + 可以修改。**

### 練習 1：索引與修改

對應投影片：W11–13｜9–12。

> [!question] 學生填空 1｜索引與修改
> 填入兩格，讓輸出為 25。接著預測原串列的最後內容。先寫預測輸出，再寫填空答案；不要先按 Run。
> ```python
> values = [5, 10, 20]
> values[____] = 25
> print(values[____])
> print(values)
> ```

> [!solution]- 參考解答 1｜索引 2 是第 3 個元素
> 填空答案：第一格 `2`；第二格 `-1`（投影片的解答用 `-1`；寫 `2` 也印出 25）。
> ```python
> values = [5, 10, 20]
> values[2] = 25
> print(values[-1])
> print(values)
> ```
> ```text
> 25
> [5, 10, 25]
> ```
> 執行追蹤（每執行一行，只更新本行真的改變的變數）：
>
> | 步驟 | 目前值／條件 | 下一個狀態 |
> | --- | --- | --- |
> | 1 | `values = [5, 10, 20]` | 3 個元素 |
> | 2 | 索引 2 寫入 25 | `[5, 10, 25]` |
> | 3 | 讀 `values[-1]` | 25 |
>
> 不要跳到最後一行；要能解釋中間每一個狀態。

> [!failure] 常見錯誤：用索引 3 寫入
> 這段程式有刻意設計的錯誤，先判斷其錯誤結果及成因。請說出：(1) 預期得到什麼？(2) 實際會得到什麼？(3) 違反了哪一條資料規則？
> ```python
> values = [5, 10, 20]
> values[3] = 25 # 故意錯誤：越界
> print(values[-1])
> ```

> [!solution]- 預期輸出與分析
> ```text
> IndexError: list assignment index out of range
> ```
> （Claude 執行；traceback 前幾行省略。）(1) 寫的人預期最後一個元素變成 25。(2) 實際上第二行就停下來，`print` 不會執行。(3) 索引 2 指第 3 個元素；**索引 3 不存在，不能靠指定自動擴充**。要在尾端加一個元素，用下一節的 `append`。可以用極小的反例（0、1、2 筆資料）檢查：空 List 連 `values[0]` 都不存在。

### 1.3 加入資料：append、輸入、串接與初始化

對應投影片：W11–13｜13–18。

**把一筆新資料加入 List：append()。** 資料筆數不一定在程式撰寫時固定。`append(value)` 會在串列尾端增加一個元素。

> [!example] 範例：把一筆新資料加入 List：append()
> ```python
> primes = [2, 3, 5, 7, 11, 13]
> print(len(primes))
> primes.append(17)
> print(primes)
> print(len(primes))
> ```

> [!solution]- 輸出
> ```text
> 6
> [2, 3, 5, 7, 11, 13, 17]
> 7
> ```
> 容易誤解：append 不是回傳新的 List；它原地修改，回傳 None。**append 作用在既有 List，而不是創造回傳的新 List。**

> [!warning] Claude 提醒：`a = a.append(x)` 會把 List 弄丟
> Claude 執行 `primes = [2, 3, 5]`、`primes = primes.append(7)`、`print(primes)`，印出 `None`：append 確實把 7 加進去了，但它回傳的 `None` 又被指派回 `primes`，原本的 List 再也找不到。和 [[PROG1 Week 10 整理#W10-01 Function 的基本觀念|W10-01]] 的 `x = print(3)` 是同一個陷阱：**有些操作只產生效果，回傳 None**。

> [!tip] cs231n 補充：pop() 從尾端拿走一個元素
> cs231n 的 List 小節除了 `append`，也示範 `pop()`：移除最後一個元素，並把它**回傳**（和 append 不同，pop 有回傳值）。
> ```python
> minutes = [45, 30, 15]
> last = minutes.pop()
> print(last)
> print(minutes)
> minutes.append(60)
> print(minutes)
> ```
> ```text
> 15
> [45, 30]
> [45, 30, 60]
> ```
> （Claude 執行）空 List 呼叫 `pop()` 會得到 `IndexError: pop from empty list`。append 和 pop 都只動尾端，之後 W15 的 Stack 就是用這一對操作。

**逐行輸入：資料筆數先給。** 把未知筆數的輸入逐筆保存，之後才能排序或統計。第一行讀 n，接下來恰好重複 n 次，每次轉 int 並 append。

> [!example] 範例：逐行輸入：資料筆數先給（輸入 5／1809／1854／1860／1891／1925，各佔一行）
> ```python
> # 範例輸入（共 6 行）
> # 5
> # 1809
> # 1854
> # 1860
> # 1891
> # 1925
> a = []
> n = int(input())
> for i in range(n):
>     value = int(input())
>     a.append(value)
> print(a)
> ```

> [!solution]- 輸出
> ```text
> [1809, 1854, 1860, 1891, 1925]
> ```
> 容易誤解：輸入若少於 n 筆會等待或遇 EOF；`int()` 需要合法整數字串（Claude 只給 3、1809、1854 三行時，得到 `EOFError: EOF when reading a line`）。**先讀數量，再執行「讀取 → 轉型 → append」。**

**縮寫輸入程式，先維持意義。** 同一個演算法可縮短，但學生仍應看懂每一步。range 的參數會先讀第一行；迴圈每次讀一筆。

> [!example] 範例：縮寫輸入程式（輸入同上）
> ```python
> a = []
> for i in range(int(input())):
>     a.append(int(input()))
> print(a)
> ```

> [!solution]- 輸出
> ```text
> [1809, 1854, 1860, 1891, 1925]
> ```
> 容易誤解：少了 n 變數只是縮寫，不代表不需要知道輸入筆數。**先理解展開寫法，再使用簡潔寫法。**

**List 串接與重複運算。** 快速產生新 List，不一定要每次都用 append。「+」將兩個 List 串起；「*」重複同一段元素。

> [!example] 範例：List 串接與重複運算
> ```python
> a = [1, 2, 3]
> b = [4, 5]
> c = a + b
> d = b * 3
> print(c)
> print(d)
> print([0, 1] * 3)
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 3, 4, 5]
> [4, 5, 4, 5, 4, 5]
> [0, 1, 0, 1, 0, 1]
> ```
> 容易誤解：`a + b` 會建立新 List，和 `a.append(...)` 的作用不同。**「+」串接序列，「*」重複序列。**

> [!tip] Claude 補充：`a + b`、`a.append(b)` 差在哪
> Claude 接著執行：`c = a + b` 之後 `a` 仍是 `[1, 2, 3]`；`a.append(b)` 之後 `a` 變成 `[1, 2, 3, [4, 5]]`，多了**一個**元素（整個 List b），不是多兩個數字。`+` 和 `*` 對字串也一樣：`"3" * 5` 是 `"33333"`（[[PROG1 Midterm 考古題#A2 print 裡的 print（5 分）|考古題 A2]]）。

**已知長度的初始化：先配置再指定。** 已知筆數時，可以先建立固定長度的 List，再逐格寫值。`[0] * n` 建立 n 個零；迴圈根據索引寫回 `a[i]`。

> [!example] 範例：已知長度的初始化：先配置再指定
> ```python
> n = 5
> a = [0] * n
> for i in range(len(a)):
>     a[i] = i * i
> print(a)
> ```

> [!solution]- 輸出
> ```text
> [0, 1, 4, 9, 16]
> ```
> 容易誤解：原教材把此法說成一定比 append 快，不能一概而論；重點是資料長度與寫入方式。**已知位置用索引指定；逐筆累加用 append。**

> [!note] 觀念統整：成長型與固定長度 List 怎麼選？
> 01 未知筆數 → 02 空 List → 03 append 新元素 → 04 完成輸入。
>
> | 寫法 | 什麼時候用 |
> | --- | --- |
> | `a = []` | 新資料從迴圈進來時，使用 append。 |
> | `a = [0] * n` | 已知道 n 且會用索引一格格填寫。 |
> | `a + b` | 串接後得到一個新 List。 |
> | `a.append(x)` | 作用在原串列；回傳值是 None。 |
>
> 整合結論：**選擇依照「資料何時來、是否已知道位置」，不是只看哪一行短。**

### 1.4 走訪 List：for、Iterable 與 enumerate

對應投影片：W11–13｜19–20。

**印出整個 List，或逐筆走訪。** 除了保存資料，還要能逐筆操作每個元素。用索引 `for i in range(len(a))` 或直接 `for elem in a`。

> [!example] 範例：印出整個 List，或逐筆走訪
> ```python
> a = [1, 2, 3, 4, 5]
> print(a)
> for i in range(len(a)):
>     print(a[i], end=' ')
> print()
> for elem in a:
>     print(elem, end=' ')
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 3, 4, 5]
> 1 2 3 4 5 
> 1 2 3 4 5 
> ```
> 容易誤解：i 是位置，而 elem 直接是數值；兩者不必相同。**要修改指定位置時用索引；只讀每個值時可直接走訪。**

> [!warning] Claude 提醒：改 elem 不會改到 List
> ```python
> a = [1, 2, 3]
> for elem in a:
>     elem = elem * 10
> print(a)
> ```
> ```text
> [1, 2, 3]
> ```
> （Claude 執行）`elem = elem * 10` 只是把名稱 elem 改綁到新的整數，List 裡的元素沒有動（[[PROG1 Deck 2 整理#D2-Q3 變數名稱如何指向資料|D2-Q3]]：Rebinding one name does not update another）。這就是投影片說「要修改指定位置時用索引」的原因：要寫 `a[i] = a[i] * 10`。

**Iterable：for 後面的資料來源。** for 能走訪字串、List 和 range，不只一種容器。Iterable 提供一個一個可走訪的元素。

> [!example] 範例：Iterable：for 後面的資料來源
> ```python
> for ch in 'ab3':
>     print(ch)
> for value in [2, 4, 6]:
>     print(value)
> for i in range(3):
>     print(i)
> ```

> [!solution]- 輸出
> ```text
> a
> b
> 3
> 2
> 4
> 6
> 0
> 1
> 2
> ```
> 容易誤解：`range(3)` 在 Python 3 是 range 物件，不直接等同於 List（Claude 執行 `print(range(3))` 得到 `range(0, 3)`，`list(range(3))` 才是 `[0, 1, 2]`）。**「for x in ...」的右側需要 iterable。** Iterable 的定義見 [[PROG1 Deck 4 整理#D4-Q2 for 如何逐項處理資料|D4-Q2]]。

> [!tip] cs231n 補充：enumerate 同時拿到位置與值
> 投影片的兩種走訪各缺一半：`for i in range(len(a))` 只有位置，`for elem in a` 只有值。cs231n 的 Loops 小節用內建函式 `enumerate`，一次拿到兩個：每一輪給出一個 `(索引, 元素)`，在 for 那一行直接拆成兩個名稱（和 [[PROG1 Week 10 整理#W10-07 Global State、Return 與資料傳遞|W10-07]] 的 `n, m = f(100)` 是同一種 unpack）。
> ```python
> routes = ['Campus', 'Station', 'Campus']
> for i, route in enumerate(routes):
>     print(i, route)
> ```
> ```text
> 0 Campus
> 1 Station
> 2 Campus
> ```
> （Claude 執行）要從 1 開始編號就寫 `enumerate(routes, start=1)`。需要「依位置修改」時，`for i, elem in enumerate(a): a[i] = elem * 10` 把 `[1, 2, 3, 4, 5]` 改成 `[10, 20, 30, 40, 50]`。

### 1.5 從字串到整數 List：擷取、split()、int()

對應投影片：W11–13｜21–23。

**迴圈擷取字串中的每個數字。** 把字串中的感興趣符號挑出，再轉成數值串列。逐字走訪 → 判斷是否為 0~9 → `int()` → append。

> [!example] 範例：迴圈擷取字串中的每個數字
> ```python
> s = 'ab12c59p7dq'
> digits = []
> for symbol in s:
>     if symbol in '0123456789':
>         digits.append(int(symbol))
> print(digits)
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 5, 9, 7]
> ```
> 容易誤解：每個字元獨立轉型，`"12"` 被拆為 1 與 2，不是整數 12。**先逐一過濾字元，再轉型並儲存。**

**split()：一行拆成多個字串。** 資料輸入常出現在同一行，不一定一行一筆。`split()` 預設依空白分割；`split(".")` 依小數點字元分割。

> [!example] 範例：split()：一行拆成多個字串
> ```python
> s = '1 2 3'
> a = s.split()
> print(a)
> print(type(a[0]).__name__)
>
> address = '192.168.0.1'
> print(address.split('.'))
> ```

> [!solution]- 輸出
> ```text
> ['1', '2', '3']
> str
> ['192', '168', '0', '1']
> ```
> 容易誤解：split 產生的是字串 List，不會自動變成整數。**分割與數值轉型是兩件不同的事。**

> [!tip] Claude 補充：`split()` 和 `split(' ')` 不一樣
> Claude 執行：`'a  b\tc\n'.split()` → `['a', 'b', 'c']`（不帶參數時，連續的空白、tab、換行都當成一個分隔）；`'a  b'.split(' ')` → `['a', '', 'b']`（指定一個空白時，兩個空白之間會切出空字串）。行程紀錄用逗號分隔，所以 [[PROG1 Deck 5 整理#D5-Q4 如何把一行文字解析成有效欄位|D5-Q4]] 寫的是 `split(",")`：`'Campus,12.5,45'.split(',')` → `['Campus', '12.5', '45']`。

**逐個 int()：把分割結果轉為整數。** 要做加總、大小比較，就需要真正的數字。先得到字串 List，再逐個轉型並改回原位置。

> [!example] 範例：逐個 int()：把分割結果轉為整數
> ```python
> a = '1 2 3'.split()
> for i in range(len(a)):
>     a[i] = int(a[i])
> print(a)
> print(type(a[0]).__name__)
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 3]
> int
> ```
> 容易誤解：`"1" + "2"` 是字串串接；`1 + 2` 才是整數相加（Claude 執行：`12` 與 `3`）。**input 和 split 讀到的數值字樣仍然是 str。**

### 1.6 List comprehension

對應投影片：W11–13｜24。

**List comprehension：用一行建立新 List。** 遇到「對每個元素做轉換」時，可以寫得更清楚簡短。`[expression for variable in iterable]`：走訪一次就建立一個新 List。

> [!example] 範例：List comprehension：用一行建立新 List
> ```python
> # 原寫法
> a = '1 2 3'.split()
> for i in range(len(a)):
>     a[i] = int(a[i])
>
> # 推導式寫法
> b = [int(s) for s in '1 2 3'.split()]
> print(b)
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 3]
> ```
> 容易誤解：這是 list comprehension，不是 generator expression（差別見 [[#1.7 join() 與 Generator Expression|1.7]]）。**有方括號的 `[expr for ...]` 建立的是 List。**

> [!tip] Claude 補充：把推導式讀成「對每個…，算出…」
> `[int(s) for s in '1 2 3'.split()]` 從 `for` 開始讀：「對 `'1 2 3'.split()` 的每個 s，算出 `int(s)`，依序放進新 List」。它和原寫法有一個差別：原寫法把轉好的整數**寫回同一個 List a**；推導式**建立另一個 List b**，`'1 2 3'.split()` 的結果沒有被改。

### 練習 2：split 與整數轉型

對應投影片：W11–13｜25–28。

> [!question] 學生填空 2｜split 與整數轉型
> 字串 4 5 6 要得到 `[4, 5, 6]`。請填出語法，並預測 `sum(values)`。先寫預測輸出，再寫填空答案；不要先按 Run。
> ```python
> raw = '4 5 6'
> values = [____(s) for s in raw.____()]
> print(values)
> print(sum(values))
> ```

> [!solution]- 參考解答 2｜先 split，再逐項 int
> 填空答案：第一格 `int`；第二格 `split`。
> ```python
> raw = '4 5 6'
> values = [int(s) for s in raw.split()]
> print(values)
> print(sum(values))
> ```
> ```text
> [4, 5, 6]
> 15
> ```
> 執行追蹤：
>
> | 步驟 | 目前值／條件 | 下一個狀態 |
> | --- | --- | --- |
> | 1 | `raw.split()` | `['4', '5', '6']` |
> | 2 | `int(s)` 逐項轉型 | `[4, 5, 6]` |
> | 3 | `sum(values)` | 15 |
>
> 為什麼要這樣改：split 回傳字串 List；sum 需要數值。List comprehension 產生真正的整數 List。

> [!failure] 常見錯誤：直接把字串 List 拿去加總
> 請說出：(1) 預期得到什麼？(2) 實際會得到什麼？(3) 違反了哪一條資料規則？
> ```python
> values = '4 5 6'.split()
> print(sum(values)) # 故意錯誤
> ```

> [!solution]- 預期輸出與分析
> ```text
> TypeError: unsupported operand type(s) for +: 'int' and 'str'
> ```
> （Claude 執行）(1) 預期 15。(2) 實際是 `TypeError`。(3) `sum` 從整數 0 開始一個一個加，第一步就是 `0 + '4'`，整數不能和字串相加：**split 的結果仍是 str**。

### 1.7 join() 與 Generator Expression

對應投影片：W11–13｜29–30。

**join()：把字串串列組合起來。** 與 split 相反，join 用分隔符把多個字串接起來。`separator.join(iterable_of_str)` 讀取字串後串接。

> [!example] 範例：join()：把字串串列組合起來
> ```python
> a = ['red', 'green', 'blue']
> print(' '.join(a))
> print(''.join(a))
> print('***'.join(a))
> numbers = [1, 2, 3]
> print(' '.join(str(i) for i in numbers))
> ```

> [!solution]- 輸出
> ```text
> red green blue
> redgreenblue
> red***green***blue
> 1 2 3
> ```
> 容易誤解：`join([1,2,3])` 會 TypeError；先把數字變成字串（Claude 執行：`TypeError: sequence item 0: expected str instance, int found`）。**split 把字串拆開；join 將字串元素合起來。**

**Generator Expression（生成器運算式）。** 上一個範例的 `str(i) for i in numbers` 沒有方括號。Python 中許多函數都可以搭配 Generator Expression，因為這些函數可以接收 Iterable（可迭代物件）。投影片第 30 頁的對照表（`numbers` 是 `[1, 2, 3, 4]`，投影片沒寫出這一行，由執行結果推得）：

| 程式                                     | 執行結果            | 功能       |
| -------------------------------------- | --------------- | -------- |
| `list(i**2 for i in numbers)`          | `[1, 4, 9, 16]` | 建立 List  |
| `tuple(i**2 for i in numbers)`         | `(1, 4, 9, 16)` | 建立 Tuple |
| `set(i**2 for i in numbers)`           | `{1, 4, 9, 16}` | 建立 Set   |
| `sum(i**2 for i in numbers)`           | `30`            | 加總       |
| `max(i**2 for i in numbers)`           | `16`            | 最大值      |
| `min(i**2 for i in numbers)`           | `1`             | 最小值      |
| `sorted(i**2 for i in numbers)`        | `[1, 4, 9, 16]` | 排序       |
| `'-'.join(str(i**2) for i in numbers)` | `'1-4-9-16'`    | 連接字串     |

> [!tip] Claude 補充：Generator 只能走訪一次
> Claude 用 `numbers = [1, 2, 3, 4]` 執行整張表，結果都相同，只有 `set(...)` 印出 `{16, 1, 4, 9}`：Set 沒有順序，印出來的順序不保證（[[#3.2 建立、走訪 Set 與 membership|3.2]]），內容和 `{1, 4, 9, 16}` 是同一個集合。
> 括號版 `(i**2 for i in numbers)` 的型態是 `generator`：它不先算出整個 List，而是被走訪時才一個一個產生。所以只能用一次：
> ```python
> numbers = [1, 2, 3, 4]
> g = (i**2 for i in numbers)
> print(type(g).__name__)
> print(sum(g))
> print(sum(g))
> ```
> ```text
> generator
> 30
> 0
> ```
> 第二次 `sum(g)` 是 0：元素已經被第一次用完了。只要加總、找最大值一次，generator 就夠；要重複使用結果，就用方括號建一個 List。

### 1.8 推導式的更多用法

對應投影片：W11–13｜31–32。

**推導式：零、平方與隨機數。** 用不同 expression 產生每個元素，可視為數列定義。每個 i 都計算一次 expression，結果依序放進 List。

> [!example] 範例：推導式：零、平方與隨機數
> ```python
> from random import randrange
> n = 5
> a = [0] * n
> b = [0 for i in range(n)]
> squares = [i ** 2 for i in range(n)]
> random_values = [randrange(1, 10)
>                  for i in range(n)]
> print(a)
> print(b)
> print(squares)
> ```

> [!solution]- 輸出
> ```text
> [0, 0, 0, 0, 0]
> [0, 0, 0, 0, 0]
> [0, 1, 4, 9, 16]
> ```
> 容易誤解：`randrange(1,10)` 只可能產生 1~9；隨機結果不固定（程式沒有印出 `random_values`；Claude 另外抽 10000 次，只出現 1–9）。**推導式很適合描述「對每個 i 計算一個值」。**

**List 推導式也可以直接讀輸入。** 用已學的推導式保存依序輸入的紀錄。`range(n)` 執行 n 次 `input()`，每次得到一個字串。

> [!example] 範例：List 推導式也可以直接讀輸入（輸入 3／Alice／Bob／Alice，每個／代表換行）
> ```python
> # 第一行是資料筆數，後面每行一筆
> # 輸入：3 / Alice / Bob / Alice
> n = int(input())
> names = [input() for i in range(n)]
> print(names)
> ```

> [!solution]- 輸出
> ```text
> ['Alice', 'Bob', 'Alice']
> ```
> 容易誤解：相同的 Alice 會保留兩次；List 不會去重。**每次讀入就是一筆觀測，不應無故刪除重複資料。**

> [!tip] cs231n 補充：推導式可以加 if 條件
> cs231n 的 List comprehensions 小節示範在最後加上 `if`：只有條件成立的元素才會被計算、放進新 List。
> ```python
> minutes = [45, 30, 15, 60]
> long_trips = [m for m in minutes if m >= 30]
> print(long_trips)
> even_squares = [x ** 2 for x in range(10) if x % 2 == 0]
> print(even_squares)
> ```
> ```text
> [45, 30, 60]
> [0, 4, 16, 36, 64]
> ```
> （Claude 執行）讀法：「對每個 m，**如果** `m >= 30`，放進 m」。[[#1.5 從字串到整數 List：擷取、split()、int()|1.5]] 的擷取數字也能寫成一行：`[int(ch) for ch in 'ab12c59p7dq' if ch in '0123456789']` → `[1, 2, 5, 9, 7]`。第 4 章的 `filter_duration` 正是「篩選」，[[#4.4 第 3 步：filter_duration|4.4]] 有它的推導式版本。

### 1.9 Slice：切出一段

對應投影片：W11–13｜33–34。

**Slice：擷取 `[start:stop:step]`。** 一次取出連續區段或間隔元素。start 包含，stop 不包含；step 決定每次移動多少。

> [!example] 範例：Slice：擷取 [start:stop:step]
> ```python
> A = [1, 2, 3, 4, 5, 6, 7]
> print(A[1:4])
> print(A[:3])
> print(A[::2])
> print(A[::-1])
> print(A[::-2])
> ```

> [!solution]- 輸出
> ```text
> [2, 3, 4]
> [1, 2, 3]
> [1, 3, 5, 7]
> [7, 6, 5, 4, 3, 2, 1]
> [7, 5, 3, 1]
> ```
> 容易誤解：step 為負時方向反過來，start/stop 必須配合方向（Claude 執行：`A[4:1]` 是 `[]`，`A[4:1:-1]` 才是 `[5, 4, 3]`）。**左閉右開的索引範圍；`A[::-1]` 代表反向走訪。**

> [!tip] cs231n 補充：省略端點與負數切片
> cs231n 的 Slicing 示範了省略 start 或 stop，以及用負數當端點：
> ```python
> A = [1, 2, 3, 4, 5, 6, 7]
> print(A[2:])
> print(A[:-1])
> print(A[-3:])
> print(A[:])
> B = A[:]
> B[0] = 99
> print(A[0], B[0])
> ```
> ```text
> [3, 4, 5, 6, 7]
> [1, 2, 3, 4, 5, 6]
> [5, 6, 7]
> [1, 2, 3, 4, 5, 6, 7]
> 1 99
> ```
> （Claude 執行）`A[:-1]` 是「除了最後一個」，`A[-3:]` 是「最後三個」。切片**超出範圍不會報錯**：`A[1:100]` 是 `[2, 3, 4, 5, 6, 7]`、`A[100:]` 是 `[]`，和 `A[100]` 的 `IndexError` 不同。最後兩行：切片會建立一個**新的 List**，改 B 不影響 A；這一點到 [[#2.6 Alias 與淺複製|2.6]] 會很重要。

**Slice 指定：允許替換一段元素。** List 可變，所以切片範圍可以寫回新值。一般連續切片可替換不同筆數；帶 step 的擴展切片需長度相同。

> [!example] 範例：Slice 指定：允許替換一段元素
> ```python
> A = [1, 2, 3, 4, 5]
> A[2:4] = [7, 8, 9]
> print(A)
>
> B = [1, 2, 3, 4, 5, 6, 7]
> B[::-2] = [10, 20, 30, 40]
> print(B)
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 7, 8, 9, 5]
> [40, 2, 30, 4, 20, 6, 10]
> ```
> 容易誤解：`B[::-2]` 對應索引 6,4,2,0；四個替換值數量必須相同（Claude 改成三個值，得到 `ValueError: attempt to assign sequence of size 3 to extended slice of size 4`）。第一段 `A[2:4]` 原本是 `[3, 4]` 兩格，換成三個值，List 變長一格。**有 step != 1 的切片指定，右側元素數必須對應。**

### 1.10 常用查詢：in、min、max、index、count

對應投影片：W11–13｜35–36。

**常見 List 運算：in / min / max / index / count。** 經常要檢查資料存在與否、極值和重複次數。in 回傳布林值；index 查第一個出現位置；count 計次數。

> [!example] 範例：常見 List 運算：in / min / max / index / count
> ```python
> A = [4, 2, 4, 7]
> print(4 in A)
> print(3 not in A)
> print(min(A), max(A))
> print(A.index(4))
> print(A.count(4))
> ```

> [!solution]- 輸出
> ```text
> True
> True
> 2 7
> 0
> 2
> ```
> 容易誤解：`A.index(9)` 不存在時會拋 ValueError；不能當安全的測試（Claude 執行：`ValueError: 9 is not in list`）。要安全地查位置，先用 `if 9 in A:` 再 index。**存在性用 in；位置用 index；筆數用 count。**

> [!note] 觀念統整：List 的六種核心操作
> 01 建立 → 02 索引／切片 → 03 逐筆讀取 → 04 修改／追加 → 05 轉型／推導式 → 06 統計查詢。
>
> | 主題 | 規則 |
> | --- | --- |
> | 保留紀錄 | List 的核心特色是有序且允許重複。 |
> | 字串和 List | 都能索引／切片，但只有 List 可原地修改。 |
> | split / join | 前者拆成 List；後者把字串元素合回來。 |
> | index / count | 位置與次數不是同一個數量。 |
>
> 整合結論：**能說明資料長度、順序與重複值，才算掌握 List。**

> [!question] 想一想
> `A = [4, 2, 4, 7]`。`A.index(4)` 和 `A.count(4)` 各是多少？`len(A)` 和最後一個索引各是多少？

> [!solution]- 答案（Claude）
> `A.index(4)` 是 0（第一次出現在索引 0），`A.count(4)` 是 2（出現兩次）。`len(A)` 是 4，最後一個索引是 3：長度永遠比最後一個索引大 1。

### 1.11 情境：從數字 List 到多筆觀測

對應投影片：W11–13｜37–38。

**從數字 List 到「多筆觀測」。** 路線紀錄包含：

```text
Campus / 12.5 km / 45 min
Station / 3.5 km / 30 min
Campus / 0 km / 15 min
```

同一路線名稱可能出現很多筆。新增需求：如果只保留總分鐘，就不能找回每一筆 Campus 紀錄。設計決策：先用 List 保留每一次觀測；名稱相同不表示是同一筆紀錄。驗證焦點：資料筆數 = 3；路線標籤有 2 種。**觀察：保留 3 筆觀測，不要因為 Campus 重複就刪除。**

**為什麼不是「每個路線只保留一個數值」？** 相同標籤不是同一筆資料；「路線」與「分鐘」現在暫存在兩份 List。

> [!example] 範例：兩份 List 的相同索引代表同一筆紀錄
> ```python
> routes = ['Campus', 'Station', 'Campus']
> minutes = [45, 30, 15]
> print(len(routes))
> print(routes.count('Campus'))
> print(sum(minutes))
> ```

> [!solution]- 輸出
> ```text
> 3
> 2
> 90
> ```
> 3 筆紀錄；Campus 2 筆；總分鐘 90。設計決策：兩個 List 的相同索引代表同一筆紀錄，但若意外插入一邊便會失去對位。驗證焦點：想一想，當資料多一個欄位，兩份 List 還方便嗎？（答案在 [[#2.7 Dictionary 與 Tuple：具名欄位|2.7]]：把同一筆的欄位綁在一起。）

## 2 Array：Nested List 與多維走訪

對應投影片：W11–13｜39–69。

先從二維列表理解「列與元素」，再學巢狀迴圈、建立矩陣、變數共享及欄位命名。

### 2.1 List 裡面還有 List

對應投影片：W11–13｜40–41。

**Array 的課堂表示法：List 裡面還有 List。** 單一 List 不足以直接表達一個表格的列與欄。第 1 次索引選「列」；第 2 次索引選「元素」：`a[0]` 取第 1 列；`a[0][2]` 再取第 1 列的第 3 個元素。

| | 第 0 欄 | 第 1 欄 | 第 2 欄 |
| --- | --- | --- | --- |
| `a[0]` | 1 | 2 | **3** |
| `a[1]` | 4 | 5 | 6 |

`a[0][2]` → 3。容易誤解：本單元的 Array 是 nested lists，不等於 NumPy ndarray 或 array.array（ndarray 見[[#5 選讀：從 Nested List 到 NumPy ndarray（cs231n）|第 5 章]]）。**兩層索引對應兩次存取，不是一次神秘運算。**

**巢狀 List：讀取與修改的關聯。** 多維資料中，同一個子 List 可能被兩個變數同時引用。`b = a[0]` 取得的是列物件參照，修改 b 同時改 a 的第 1 列。

> [!example] 範例：巢狀 List：讀取與修改的關聯
> ```python
> a = [[1, 2, 3], [4, 5, 6]]
> print(a[0])
> print(a[0][2])
> b = a[0]
> a[0][1] = 7
> print(b)
> b[2] = 9
> print(a[0])
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 3]
> 3
> [1, 7, 3]
> [1, 7, 9]
> ```
> 投影片的示意圖（List：可變物件 Mutable）：外層 List 的 `[0]`、`[1]` 各指向一個內層 List，b 也指向 `[0]` 那一列（指向同一個 List）：
> ```text
> a ──> 外層 List ─┬─ [0] ──> [1, 7, 9] <── b
>                  └─ [1] ──> [4, 5, 6]
> ```
> 容易誤解：`b = a[0]` 並不建立新 List（Claude 執行 `print(b is a[0])` 得到 `True`，最後 `print(a)` 是 `[[1, 7, 9], [4, 5, 6]]`）。**對可變物件賦值可能只是多一個名稱。**

### 2.2 名稱指向物件：Mutable 與 Immutable

對應投影片：W11–13｜42–44。

投影片在這裡插入三頁示意圖，對照「List：可變物件（Mutable）」與「Integer：不可變物件（Immutable）」。三段程式都是 `b = a` 開頭，差在下一行**改物件**還是**改名稱**。

> [!example] 範例：1. List：可變物件（Mutable）
> ```python
> a = [7, 8, 9]
> b = a
>
> b[0] = 99
>
> print(a)  # [99, 8, 9]
> print(b)  # [99, 8, 9]
> ```

> [!solution]- 輸出與示意
> ```text
> [99, 8, 9]
> [99, 8, 9]
> ```
> ```text
> a ──┐
>     ├──> [99, 8, 9]      共用同一個 List：直接修改物件內容
> b ──┘
> ```
> `b[0] = 99` 修改的是 a、b 共用的那個 List，所以從 a 也看得到。

> [!example] 範例：2. Integer：不可變物件（Immutable）
> ```python
> a = 7
> b = a
>
> b = 99
>
> print(a)  # 7
> print(b)  # 99
> ```

> [!solution]- 輸出與示意
> ```text
> 7
> 99
> ```
> ```text
> b = a 之後：  a ──┐
>                   ├──> 7      共用物件
>               b ──┘
>
> b = 99 之後： a ────> 7
>               b ────> 99     重新指定 b 的指向
> ```
> 投影片另一頁用 `b = 9` 示範同一件事：此時 a 和 b 都指向整數物件 7；b 改為指向整數物件 9，原本的 7 並沒有被修改。整數沒有「改內容」的操作，`b = ...` 只能讓 b 指向別的物件。

> [!example] 範例：1. List：可變物件（Mutable）→ Alias
> ```python
> a = [7, 8, 9]
> b = a
>
> b = [99, 8, 9]
>
> print(a)  # [7, 8, 9]
> print(b)  # [99, 8, 9]
> ```

> [!solution]- 輸出與示意
> ```text
> [7, 8, 9]
> [99, 8, 9]
> ```
> ```text
> b = a 之後：            a ──┐
>                             ├──> [7, 8, 9]    共用同一個 List
>                         b ──┘
>
> b = [99, 8, 9] 之後：   a ────> [7, 8, 9]
>                         b ────> [99, 8, 9]    另一個 List 物件
> ```
> 即使是 List，`b = [99, 8, 9]` 也只是讓 b 改指向**另一個 List 物件**，a 不受影響。

> [!tip] Claude 補充：判斷的關鍵是「這一行改物件，還是改名稱」
> | 這一行 | 做了什麼 | 其他名稱看得到嗎 |
> | --- | --- | --- |
> | `b[0] = 99`、`b.append(15)`、`b[0][1] = 7` | 修改 b 指向的物件（mutation） | 看得到：共用同一物件的名稱都會變 |
> | `b = 99`、`b = [99, 8, 9]` | 名稱 b 改指向別的物件（rebinding） | 看不到：其他名稱還指向舊物件 |
>
> `is` 問「是不是同一個物件」，`==` 問「內容是否相等」。Claude 執行：`a = [7, 8, 9]`、`b = a` 時 `a is b` 是 `True`；`b = [99, 8, 9]` 之後是 `False`；另建 `c = [7, 8, 9]`，`a == c` 是 `True` 但 `a is c` 是 `False`。整數的部分就是 [[PROG1 Deck 2 整理#D2-Q3 變數名稱如何指向資料|D2-Q3]] 的「Rebinding one name does not update another」；字串也是 immutable（[[PROG1 Deck 5 整理#D5-Q3 如何檢查與修改文字而不破壞意義|D5-Q3]]）。

### 2.3 走訪二維資料

對應投影片：W11–13｜45–47。

**用兩層索引走訪不等長二維資料。** 逐個讀取矩陣或不規則 nested list 中的元素。外層 i 決定列；內層 j 依該列實際長度走訪。

> [!example] 範例：用兩層索引走訪不等長二維資料
> ```python
> a = [[1, 2, 3, 4], [5, 6], [7, 8, 9]]
> for i in range(len(a)):
>     for j in range(len(a[i])):
>         print(a[i][j], end=' ')
>     print()
> ```

> [!solution]- 輸出
> ```text
> 1 2 3 4 
> 5 6 
> 7 8 9 
> ```
> 容易誤解：每列長度可以不同；不能永遠用 `len(a[0])`。**內層索引的範圍應由 `a[i]` 這一列決定。**

> [!failure] Claude 示範：內層寫成 `len(a[0])`
> ```python
> a = [[1, 2, 3, 4], [5, 6], [7, 8, 9]]
> for i in range(len(a)):
>     for j in range(len(a[0])):
>         print(a[i][j], end=' ')
>     print()
> ```

> [!solution]- 輸出與分析（Claude 執行）
> ```text
> 1 2 3 4 
> 5 6 IndexError: list index out of range
> ```
> 第 0 列有 4 個元素，所以 j 每一列都跑 0–3；第 1 列只有 2 個元素，印完 5 6 之後 `a[1][2]` 不存在，程式停下來。

**直接走訪每個 row 與 element。** 僅需讀每一個值時，不必為了取值建立索引。先取出 row 這個 List，再對它逐一取 elem。

> [!example] 範例：直接走訪每個 row 與 element
> ```python
> a = [[1, 2, 3, 4], [5, 6], [7, 8, 9]]
> for row in a:
>     for elem in row:
>         print(elem, end=' ')
>     print()
> ```

> [!solution]- 輸出
> ```text
> 1 2 3 4 
> 5 6 
> 7 8 9 
> ```
> 容易誤解：這裡的 row 本身也是 List，而不是單個數值。**讀取不需要索引時，直接 `for row` / `for elem` 更直觀。**

**巢狀迴圈的數學應用：累加所有元素。** 把二維資料中的每個數字都納入累加。s 從 0 開始，每讀一筆就加一次。

> [!example] 範例：巢狀迴圈的數學應用：累加所有元素
> ```python
> a = [[1, 2, 3, 4], [5, 6], [7, 8, 9]]
> s = 0
> for row in a:
>     for elem in row:
>         s += elem
> print(s)
> ```

> [!solution]- 輸出
> ```text
> 45
> ```
> 容易誤解：不要只加每列的第一筆或最後一筆。**外層找列，內層找元素，累加器跨越所有列。**（累加器見 [[PROG1 Deck 4 整理#D4-Q3 如何記住前面處理過的資料|D4-Q3]]。）

> [!tip] Claude 補充：用推導式與 sum 寫同一件事
> `[sum(row) for row in a]` 是每一列的和 `[10, 11, 24]`；`sum(sum(row) for row in a)` 再把各列的和加起來，得到 45（Claude 執行）。內層 `sum(row)` 取代了內層迴圈，外層的 generator expression 取代了外層迴圈。

### 2.4 建立與讀入矩陣

對應投影片：W11–13｜48–50。

**建立 n × m 的零矩陣。** 矩陣常需要先建立每一列，再逐個寫值。推導式每次建立一個新的 row，總共產生 n 列。

> [!example] 範例：建立 n × m 的零矩陣
> ```python
> n, m = 3, 4
> a = [[0] * m for i in range(n)]
> a[0][1] = 9
> print(a)
> ```

> [!solution]- 輸出
> ```text
> [[0, 9, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]
> ```
> 容易誤解：`[[0] * m] * n` 會讓所有列參照同一個子 List（Claude 執行：同樣 `a[0][1] = 9` 之後印出 `[[0, 9, 0, 0], [0, 9, 0, 0], [0, 9, 0, 0]]`，原因在[[#練習 3：二維 List 的共享參照|練習 3]]）。**需要相互獨立的列時，內層 List 應每次重新建立。**

**逐行輸入不等長矩陣。** 資料可能每列包含不同數目的值。每次 `input().split()` 得一列，再轉型並 append 至外層。

> [!example] 範例：逐行輸入不等長矩陣（輸入 3／1 2 3 4／5 6／7 8 9，每個／代表換行）
> ```python
> # 輸入：3（列數）
> # 1 2 3 4
> # 5 6
> # 7 8 9
> n = int(input())
> a = []
> for i in range(n):
>     row = [int(j) for j in input().split()]
>     a.append(row)
> print(a)
> ```

> [!solution]- 輸出
> ```text
> [[1, 2, 3, 4], [5, 6], [7, 8, 9]]
> ```
> 容易誤解：本例不要求所有列一樣長，故稱不規則的 nested list。**一行對應一個 row，先建立內層再放入外層。**

**同一段輸入的 Nested List comprehension。** 熟悉逐行讀法之後，才能理解雙層推導式的語意。外層執行 n 次讀入；每一次內層建立當列的整數 List。

> [!example] 範例：同一段輸入的 Nested List comprehension（輸入同上）
> ```python
> # 輸入：3（列數）
> # 1 2 3 4
> # 5 6
> # 7 8 9
>
> n = int(input())
> a = [[int(j) for j in input().split()]
>      for i in range(n)]
> print(a)
> ```

> [!solution]- 輸出
> ```text
> [[1, 2, 3, 4], [5, 6], [7, 8, 9]]
> ```
> 容易誤解：不要誤以為 `int(j)` 是對所有行一次執行。**外層控制列數，內層決定每列的數值。**

### 2.5 用 i、j 決定每一格

對應投影片：W11–13｜51–54。

**巢狀推導式建立乘法表。** 二維陣列是函數 $f(i, j) = i \times j$ 的表格化表示。固定 i 時跑完所有 j；再換下一個 i。

> [!example] 範例：巢狀推導式建立乘法表
> ```python
> n, m = 5, 6
> table = [[i * j for j in range(m)]
>          for i in range(n)]
> for row in table:
>     print(' '.join(str(x) for x in row))
> ```

> [!solution]- 輸出
> ```text
> 0 0 0 0 0 0
> 0 1 2 3 4 5
> 0 2 4 6 8 10
> 0 3 6 9 12 15
> 0 4 8 12 16 20
> ```
> 投影片的圖標出 i = 0–4 是列、j = 0–5 是欄，最後一列（i = 4）是「目前正在建立第 5 列」。容易誤解：不要把每一列都寫成同一個物件。**每一層推導式對應一個維度。**

**用索引決定三角形圖樣。** 把數學條件 $i < j$、$i = j$、$i > j$ 直接翻成程式規則。每個 (i, j) 依相對大小選擇 0、1、2。

> [!example] 範例：用索引決定三角形圖樣
> ```python
> n = 4
> a = [[0] * n for i in range(n)]
> for i in range(n):
>     for j in range(n):
>         if i > j:
>             a[i][j] = 2
>         elif i == j:
>             a[i][j] = 1
> for row in a:
>     print(''.join(str(x) for x in row))
> ```

> [!solution]- 輸出
> ```text
> 1000
> 2100
> 2210
> 2221
> ```
> i 是列索引、j 是欄索引：對角線 $i = j$ 是 1，左下 $i > j$ 是 2，右上 $i < j$ 保留初始的 0。容易誤解：同一對索引不能同時落在兩種情況。**將平面位置的分段條件轉成 if / elif。**

**同一圖樣：用 List 串接建立每列。** 理解 i 與 j 的條件後，可以直接構造每一列。第 i 列由 i 個 2、一個 1、其餘 0 組成。

> [!example] 範例：同一圖樣：用 List 串接建立每列
> ```python
> n = 4
> a = []
> for i in range(n):
>     row = [2] * i + [1] + [0] * (n-i-1)
>     a.append(row)
> for row in a:
>     print(''.join(str(x) for x in row))
> ```

> [!solution]- 輸出
> ```text
> 1000
> 2100
> 2210
> 2221
> ```
> 投影片拆解 i = 3 那一列：`row = [2] * 3 + [1] + [0] * 0` → 3 個 2 `[2, 2, 2]` + 1 個 1 `[1]` + 0 個 0 `[]` → List 串接得 `row = [2, 2, 2, 1]`（新增的 `a[3]`）。容易誤解：`n-i-1` 是右側零個數，不是 `n-i`（Claude 執行：i = 1 時寫成 `[0] * (n-i)` 會得到 `[2, 1, 0, 0, 0]`，多一格）。**先推得每列的數學結構，再縮寫程式。**

> [!note] 觀念統整：Nested List：外層代表列、內層代表值
> 01 outer list → 02 取出 row → 03 走訪 elem → 04 用 i, j 建立數值。
>
> | 寫法 | 意思 |
> | --- | --- |
> | `a[i][j]` | 先取第 i 列，再取那一列第 j 個元素。 |
> | `for row in a` | 處理所有列，不假設每列長度相同。 |
> | `[[0]*m for ...]` | 每次建立新的列。 |
> | `f(i, j) = i*j` | 可以直接轉成巢狀推導式。 |
>
> 整合結論：**二維結構的關鍵是「哪一層建立物件，哪一層讀取數值」。**

### 2.6 Alias 與淺複製

對應投影片：W11–13｜55–59。

**參照（alias）：賦值不是複製。** 舊例的 `b = a[0]` 會共享一整列，不是語法例外。變數名稱指向物件；修改物件會讓其他名稱看到改動。兩個名稱可能指向同一個可變物件：

> [!example] 範例：Alias：賦值不是複製
> ```python
> a = [45, 30]
> b = a
>
> b.append(15)
>
> print(a)
> print(b)
> ```

> [!solution]- 輸出與示意
> ```text
> [45, 30, 15]
> [45, 30, 15]
> ```
> ```text
> a ──┐
>     ├──> [45, 30, 15]     共用同一個 List；15 是新增元素
> b ──┘
> ```
> `b.append(15)` 會改變 a 可見的同一個 list：a 和 b 都會看到修改結果。容易誤解：`b = a` 與 `b = a.copy()` 的作用不同（Claude 執行：改成 `b = a.copy()` 再 `b.append(15)`，a 仍是 `[45, 30]`）。**Mutation 改物件；rebinding 只改其中一個名稱。**

**淺複製 list：外層與內層的區別。** 保存多筆紀錄時，更容易發生「以為已經複製」的錯誤。`a.copy()` 只複製外層容器；兩邊的第 0 個 dict 仍相同。

> [!example] 範例：淺複製 list：外層與內層的區別
> ```python
> a = [{'route': 'Campus', 'minutes': 45}]
> b = a.copy()
> b[0]['minutes'] = 99
> print(a[0]['minutes'])
> print(a is b)
> print(a[0] is b[0])
> ```

> [!solution]- 輸出與示意
> ```text
> 99
> False
> True
> ```
> 投影片的示意圖分三步：
>
> | 這一行之後 | 外層 List | 內層 Dictionary |
> | --- | --- | --- |
> | `a = [{...}]` | a → List A | List A 的 `[0]` → `{route: 'Campus', minutes: 45}` |
> | `b = a.copy()` | a → List A；b → List B（新的外層 List） | List A 和 List B 的 `[0]` 指向**同一個** dict（共用物件） |
> | `b[0]['minutes'] = 99` | 不變 | 共用的 dict 變成 `minutes: 99`（修改共用的 Dictionary） |
>
> 外層不同，內層相同。容易誤解：修改 `b[0]["minutes"]` 會影響 `a[0]`。**淺複製外層，不等於複製內層每個可變物件。**

投影片把 `b = a` 和 `b = a.copy()` 放在一起比較（方法一：Alias；方法二：Shallow Copy）：

| 程式 | `b = a` | `b = a.copy()` |
| --- | --- | --- |
| `print(a[0]['minutes'])` | 99 | 99 |
| `print(a is b)` | True | False |
| `print(a[0] is b[0])` | True | True |
| 外層 List | 共用 | 獨立 |
| 內層 Dictionary | 共用 | 共用 |
| 物件數 | 1 個 List + 1 個 Dictionary（外層與內層物件全部共用） | 2 個 List + 1 個 Dictionary（外層物件獨立，內層物件共用） |

> [!tip] Claude 補充：那 copy() 到底有什麼用？
> 淺複製保護的是**外層結構**：Claude 執行 `b = a.copy()` 之後 `b.append({...})`，`len(a)` 仍是 1、`len(b)` 是 2。只是一旦伸手改到內層的 dict，兩邊就一起變。`a[:]`、`list(a)` 也都是淺複製（Claude 執行：三種寫法都 `b is a` 為 `False`、`b[0] is a[0]` 為 `True`）。
> 要連內層一起複製，可以用標準函式庫的 `copy.deepcopy(a)`（Claude 執行：改 `b[0]['minutes']` 後 a 仍是 45，`a[0] is b[0]` 為 `False`）。投影片沒有教 deepcopy；第 4 章的做法是在建立結果時，對每一筆平面 dict 各呼叫一次 `record.copy()`。

### 練習 3：二維 List 的共享參照

對應投影片：W11–13｜60–65。

> [!question] 學生填空 3｜二維 List 的共享參照
> 為何要用每列獨立建立的寫法？補上新列的建立式。先寫預測輸出，再寫填空答案；不要先按 Run。
> ```python
> n, m = 2, 3
> a = [[0] * m for ____ in range(n)]
> a[0][1] = 9
> print(a)
> ```

> [!solution]- 參考解答 3｜每次 comprehension 都建立新 row
> 填空答案：`i`（任何沒用過的變數名稱都可以）。
> ```python
> n, m = 2, 3
> a = [[0] * m for i in range(n)]
> a[0][1] = 9
> print(a)
> ```
> ```text
> [[0, 9, 0], [0, 0, 0]]
> ```
> 執行追蹤：
>
> | 步驟 | 目前值／條件 | 下一個狀態 |
> | --- | --- | --- |
> | 1 | 建立第 0 列 | `[0, 0, 0]` |
> | 2 | 建立第 1 列 | `[0, 0, 0]` |
> | 3 | 只修改 `a[0][1]` | 第 0 列變 9 |
>
> ```text
> a = [[0] * 3 for i in range(2)]
> a[0] ──> [0, 9, 0]   獨立 List 1
> a[1] ──> [0, 0, 0]   獨立 List 2
> ```
> 為什麼要這樣改：每次 comprehension 都建立新 row；重複外層 List 會讓兩列參照同一子 List。

> [!failure] 常見錯誤：用 `*` 重複外層 List
> 請說出：(1) 預期得到什麼？(2) 實際會得到什麼？(3) 違反了哪一條資料規則？
> ```python
> n, m = 2, 3
> a = [[0] * m] * n        # 故意錯誤的設計
> a[0][1] = 9
> print(a)
> ```

> [!solution]- 預期輸出與分析
> ```text
> [[0, 9, 0], [0, 9, 0]]
> ```
> （Claude 執行，與投影片的答案相同。）(1) 預期只有第 0 列變成 `[0, 9, 0]`。(2) 實際兩列都變了。(3) 違反「各列必須是獨立物件」：
> ```text
> a = [[0] * 3] * 2
> 外層 List：a[0] ──┐
>                   ├──> [0, 9, 0]   共用同一個 List
>            a[1] ──┘
> ```
> `[[0] * 3]` 只建立**一個**內層 List，`* 2` 把「指向它的參照」複製兩份。Claude 執行 `a[0] is a[1]` 得到 `True`；推導式版本是 `False`。

> [!warning] Claude 提醒：那 `[0] * 3` 為什麼沒問題？
> `[0] * 3` 也是把同一個 0 重複三次，但整數是 immutable：`a[1] = 9` 是讓 `a[1]` 這一格**改指向** 9，不會改到 0 本身，所以得到 `[0, 9, 0]`（Claude 執行）。問題只出在「重複的元素本身是可變物件」，例如 List。口訣：**一維 `[0] * n` 可以；二維要用推導式。**

### 2.7 Dictionary 與 Tuple：具名欄位

對應投影片：W11–13｜66–67。

**若資料有欄位名稱，何必記數值的位置？** 從 Nested List 到 Dict：三個數值如果意義不同（文字、公里、分鐘），只靠 0/1/2 會降低可讀性。設計決策：同一筆資料用 Dictionary 命名欄位；多筆資料仍由 List 保存。

> [!example] 範例：只靠位置 vs. 欄位命名
> ```python
> # 只靠位置，必須記得順序
> trip = ('Campus', 12.5, 45)
> print(trip[2])
> # 欄位命名：直接表達意義
> record = {'route': 'Campus',
>           'km': 12.5, 'minutes': 45}
> print(record['minutes'])
> ```

> [!solution]- 輸出
> ```text
> 45
> 45
> ```
> 驗證焦點：`tuple[2]` 與 `record["minutes"]` 都是 45。**觀察：一個 record 是 dict；很多 records 組成 list。**

**Dictionary：一筆紀錄的具名欄位。** 程式可以透過名稱讀取欄位，而非記住某個固定位置。key → value；`record["minutes"]` 對應分鐘欄位。

> [!example] 範例：Dictionary：一筆紀錄的具名欄位
> ```python
> record = {'route': 'Campus',
>           'km': 12.5,
>           'minutes': 45}
> print(record['route'])
> record['minutes'] = 50
> print(record['minutes'])
> print('km' in record)
> print('Campus' in record)
> ```

> [!solution]- 輸出
> ```text
> Campus
> 50
> True
> False
> ```
> 容易誤解：在 dict 上，in 測試 key 而不是 value（要問 value 得寫 `'Campus' in record.values()`，Claude 執行得 `True`）。**List 用數值索引；Dict 用欄位 key。**

> [!example] cs231n 範例：Dictionary 的新增、刪除與安全查詢
> cs231n 的 Dictionaries 小節示範：用 `d[key] = value` 新增或修改、`del d[key]` 刪除、查不存在的 key 會 `KeyError`，`get(key, 預設值)` 則在 key 不存在時回傳預設值。
> ```python
> record = {'route': 'Campus', 'km': 12.5, 'minutes': 45}
> record['note'] = 'rain'
> print(record)
> del record['note']
> print(record)
> print(record.get('minutes', 0))
> print(record.get('speed', 'N/A'))
> print(record.get('speed'))
> print(record['speed'])
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> {'route': 'Campus', 'km': 12.5, 'minutes': 45, 'note': 'rain'}
> {'route': 'Campus', 'km': 12.5, 'minutes': 45}
> 45
> N/A
> None
> KeyError: 'speed'
> ```
> 對 key 指定值：key 已存在就**覆寫**，不存在就**新增**（第 4 章的失敗示範就是踩到「覆寫」）。`get` 沒給預設值時回傳 `None`。第 4 章 [[#4.5 第 4 步：group_by_route|4.5]] 的 `groups.get('Campus', [])` 就是這個用法。

> [!example] cs231n 範例：走訪 Dictionary 與 dict comprehension
> cs231n 示範兩種走訪：直接 `for key in d` 拿到 key；`for key, value in d.items()` 同時拿到 key 與 value。還有和 list comprehension 同樣形狀的 **dict comprehension**：`{key: value for ...}`。
> ```python
> record = {'route': 'Campus', 'km': 12.5, 'minutes': 45}
> for key in record:
>     print(key, record[key])
> for key, value in record.items():
>     print(f'{key} = {value}')
> minutes = [45, 30, 15]
> hours = {m: m / 60 for m in minutes}
> print(hours)
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> route Campus
> km 12.5
> minutes 45
> route = Campus
> km = 12.5
> minutes = 45
> {45: 0.75, 30: 0.5, 15: 0.25}
> ```
> 走訪順序是**插入的順序**（Python 3.7 起的保證）：Claude 依序放入 Station、Campus、Library，`list(d)` 就是 `['Station', 'Campus', 'Library']`。dict 有順序、set 沒有順序，別搞混。

> [!tip] Claude 補充：用 dict 計數
> `counts[route] = counts.get(route, 0) + 1` 是常見寫法：第一次遇到 route 時 `get` 給 0，之後在舊值上加 1。Claude 對 `['Campus', 'Station', 'Campus']` 執行得到 `{'Campus': 2, 'Station': 1}`，和 `routes.count('Campus')` 一致，但一次就算完所有路線。

> [!example] cs231n 範例：Tuple：不能修改的固定欄位
> 上面的 `trip = ('Campus', 12.5, 45)` 是 **tuple**：用小括號、有順序、可以索引，但和 List 不同，**建立之後不能修改**（immutable）。cs231n 的 Tuples 小節強調：正因為不能改，tuple 可以當 dict 的 key、可以放進 set，List 不行。
> ```python
> trip = ('Campus', 12.5, 45)
> print(type(trip).__name__, len(trip), trip[0])
> route, km, minutes = trip
> print(route, km, minutes)
> distance = {('Campus', 'Station'): 3.5,
>             ('Station', 'Campus'): 3.5}
> print(distance[('Campus', 'Station')])
> trip[2] = 50
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> tuple 3 Campus
> Campus 12.5 45
> 3.5
> TypeError: 'tuple' object does not support item assignment
> ```
> `route, km, minutes = trip` 就是拆開 tuple：第 4 章 `parse_trip()` 的 `return route, float(km), int(mins)` 回傳的也是一個 tuple，[[PROG1 Week 10 整理#實作單元 07：多函式整合與測試|W10 實作單元 07]] 的 `trip_fields()` 也一樣。只有一個元素的 tuple 要寫逗號：`(45,)` 是 tuple，`(45)` 只是整數 45。把 List 當 key 會得到 `TypeError: unhashable type: 'list'`，原因在 [[#3.1 Set 是什麼|3.1]]。

### 2.8 List of Dicts：一串具名紀錄

對應投影片：W11–13｜68–69。

**List of Dicts：一串具名紀錄。** 多個欄位一起移動，不容易讓路線與時間資料錯位。`records[1]` 先選一筆 dict，再由 `["route"]` 選欄位。

> [!example] 範例：List of Dicts：一串具名紀錄
> ```python
> records = [
>     {'route': 'Campus', 'km': 12.5,
>      'minutes': 45},
>     {'route': 'Station', 'km': 3.5,
>      'minutes': 30}
> ]
> print(records[1]['route'])
> for record in records:
>     print(record['route'], record['minutes'])
> ```

> [!solution]- 輸出與示意
> ```text
> Station
> Campus 45
> Station 30
> ```
> 投影片的圖：外層 List 用 index 索引（`records[0]` 第 1 筆、`records[1]` 第 2 筆），每一格指向一個內層 Dictionary，用 key 欄位名稱取值：
>
> | 外層 List | route | km | minutes |
> | --- | --- | --- | --- |
> | `records[0]` | `'Campus'` | 12.5 | 45 |
> | `records[1]` | `'Station'` | 3.5 | 30 |
>
> 容易誤解：`records[1]` 是 dict，`records[1]["route"]` 才是字串（Claude 執行 `type(...)`：`dict`、`str`）。**外層 List 管筆數與順序，內層 Dict 管欄位名稱。**

> [!note] 觀念統整：List、Nested List、Dict 的資料語意
> 01 多個數值 → 02 一列多個欄位 → 03 多列紀錄 → 04 具名欄位查詢。
>
> | 容器 | 用途 |
> | --- | --- |
> | List | 按索引保存有順序、可重複的元素。 |
> | Nested List | 把資料組成列；仍依位置取值。 |
> | Dictionary | 把欄位名稱映射到數值。 |
> | List of Dicts | 同時保留每筆紀錄、順序、重複與欄位名稱。 |
>
> 整合結論：**不是容器越複雜越好；重點是讓資料意義不被意外改掉。**

> [!question] 想一想
> [[#1.11 情境：從數字 List 到多筆觀測|1.11]] 用兩份 List `routes`、`minutes` 存紀錄。要多存一個 km 欄位、或刪掉第 2 筆時，兩種表示法各要改幾個地方？

> [!solution]- 答案（Claude）
> 兩份 List：多一個欄位就多一份 List（`kms`），刪一筆要在每份 List 都刪同一個索引，漏一份就錯位。List of Dicts：多一個欄位只是每個 dict 多一個 key；刪一筆是 `del records[1]` 一個動作，同一筆的欄位一起移動。

## 3 Set：唯一性與集合運算

對應投影片：W11–13｜70–88。

先從集合定義、無序與重複值理解 Set，再使用交集、聯集與差集。

### 3.1 Set 是什麼

對應投影片：W11–13｜71。

**Set 是什麼？** 有時要知道的是「不同種類」而不是資料列數。把多個可雜湊元素放進一個集合，重複的元素只保留一次。

> [!definition] 定義：Set
> 01 Set 與數學的集合概念相似，元素不重複。
> 02 元素沒有可依賴的索引順序。
> 03 可查詢 membership（in）、聯集、交集與差集。
> 04 用來回答「有幾種不同值」，而非「幾筆觀測」。

容易誤解：不能把 Set 當成可用 `[0]` 讀第 1 個元素的 List（Claude 執行 `{2, 3, 5}[0]`：`TypeError: 'set' object is not subscriptable`）。**Set 適合去重與成員查詢，不能保存重複次數。**

> [!tip] cs231n 補充：「可雜湊」是什麼意思？
> 投影片說 Set 裝的是「可雜湊（hashable）元素」。粗略地說，就是**不能被修改**的值：int、float、str、tuple 可以；List、dict、set 本身可以被修改，所以不行。Set 靠元素的雜湊值決定它放在哪一格，如果元素之後還能改，Set 就找不到它了。cs231n 的 Tuples 小節正是用這一點區分 tuple 與 list：
> ```python
> s = {('Campus', 'Station'), ('Station', 'Campus')}
> print(len(s))
> t = {[1, 2], [3]}
> ```
> ```text
> 2
> TypeError: unhashable type: 'list'
> ```
> （Claude 執行）兩個 tuple 順序不同，是兩個不同的元素；放 List 進 Set 則直接報錯。dict 的 key 也有同樣的要求（[[#2.7 Dictionary 與 Tuple：具名欄位|2.7]]）。

### 3.2 建立、走訪 Set 與 membership

對應投影片：W11–13｜72–73。

**建立 Set：順序不重要。** 集合相等看元素是否一樣，不看書寫或走訪順序。B 的 3 重複出現，但最後只剩一個 3。

> [!example] 範例：建立 Set：順序不重要
> ```python
> A = {1, 2, 3}
> B = {3, 2, 3, 1}
> print(A == B)
>
> L1 = [1, 2, 3]
> L2 = [3, 2, 1]
> print(L1 == L2)
> print(len(B))
> ```

> [!solution]- 輸出
> ```text
> True
> False
> 3
> ```
> 容易誤解：`{}` 是空 Dict；空 Set 要寫 `set()`（Claude 執行：`type({})` 是 `dict`、`type(set())` 是 `set`，空集合印出來是 `set()`）。**List 的順序有意義；Set 的相等比較不看順序。**

**建立、走訪 Set 與 membership。** 快速回答某個數值是否存在，以及增加新的不同元素。in 檢查是否在集合中；add 增加一個元素。

> [!example] 範例：建立、走訪 Set 與 membership
> ```python
> primes = {2, 3, 5, 7, 11}
> print(5 in primes)
> print(4 not in primes)
> primes.add(13)
> print(13 in primes)
> for num in primes:
>     print(num) # 列印次序不保證
> ```

> [!solution]- 輸出（後 6 行的次序不保證）
> ```text
> True
> True
> True
> 2
> 3
> 5
> 7
> 11
> 13
> ```
> 容易誤解：Set 迴圈的輸出順序不應拿來當作排序依據。**Set 是無索引順序的唯一元素集合。**

> [!warning] Claude 提醒：小整數「剛好」看起來有排序
> 上面印出來剛好由小到大，是 CPython 對小整數的實作巧合，不是規則。換成字串就看得出來：Claude 用四個不同的 hash seed 執行 `for r in {'Campus', 'Station', 'Library'}: print(r, end=' ')`，得到三種不同順序（`Station Library Campus`、`Library Station Campus`、`Campus Station Library`）。[[#1.7 join() 與 Generator Expression|1.7]] 的 `set(i**2 ...)` 在 Python 3.13 印出 `{16, 1, 4, 9}` 也是同一回事。考試寫 Set 的輸出時，若程式沒有 `sorted()`，要註明「順序不保證」或依題目說明；需要固定順序就用 `sorted(s)`。

> [!example] cs231n 範例：add 重複元素、remove 與 set comprehension
> cs231n 的 Sets 小節示範：加入已經存在的元素沒有效果；`remove` 移除元素；還有和 list comprehension 同形狀的 **set comprehension** `{expr for ...}`。
> ```python
> routes = {'Campus', 'Station'}
> print('Campus' in routes, 'Library' in routes)
> routes.add('Library')
> print(len(routes))
> routes.add('Campus')
> print(len(routes))
> routes.remove('Station')
> print(sorted(routes))
> minutes = [45, 30, 15, 45, 30]
> tens = {m // 10 for m in minutes}
> print(sorted(tens))
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> True False
> 3
> 3
> ['Campus', 'Library']
> [1, 3, 4]
> ```
> 第二次 `add('Campus')` 之後長度還是 3。`remove` 一個不存在的元素會 `KeyError: 'Library'`；`discard` 則什麼都不做、不報錯（cs231n 沒教 discard，Claude 補充）。`{m // 10 for m in minutes}` 是「這些分鐘落在哪幾個十位數」：45、45 → 4，30、30 → 3，15 → 1，重複的自動合併。cs231n 也用 `enumerate` 走訪 Set，但順序一樣不保證；要穩定的編號，先 `sorted()` 再 enumerate。

### 3.3 聯集、交集、差集與對稱差集

對應投影片：W11–13｜74–75。

**聯集、交集、差集與對稱差集。** 數學集合運算可直接用 Python 運算子表示。`A | B` 聯集；`A & B` 交集；`A - B` 差集；`A ^ B` 對稱差集。投影片的 Venn 圖：`A = {1, 2, 3}`、`B = {3, 4}`，只在 A 的是 1, 2，兩邊都有的是 3，只在 B 的是 4。

| 運算       | 數學                        | 意思          | `A = {1, 2, 3}`、`B = {3, 4}` |
| -------- | ------------------------- | ----------- | ---------------------------- |
| `A \| B` | $A \cup B$                | 聯集：至少在一邊    | `{1, 2, 3, 4}`               |
| `A & B`  | $A \cap B$                | 交集：兩邊都有     | `{3}`                        |
| `A - B`  | $A \setminus B$           | 差集：只在左側     | `{1, 2}`                     |
| `A ^ B`  | $A \mathbin{\triangle} B$ | 對稱差集：只在其中一邊 | `{1, 2, 4}`                  |

容易誤解：`A - B` 與 `B - A` 不相同；`A ^ B` 不含共同的元素。**交集＝兩邊都有；差集＝只在左側；對稱差集＝只在其中一邊。**

**Set 運算的可執行例子。** 用 `sorted(...)` 得到可預測的輸出，方便驗證集合內容。集合運算回傳 Set；sorted 把元素按順序呈現為 List。

> [!example] 範例：Set 運算的可執行例子
> ```python
> A = {1, 2, 3}
> B = {3, 4}
> print(sorted(A | B))
> print(sorted(A & B))
> print(sorted(A - B))
> print(sorted(A ^ B))
> print({1, 2} <= A)
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 3, 4]
> [3]
> [1, 2]
> [1, 2, 4]
> True
> ```
> 容易誤解：sorted 是為了展示穩定輸出，不代表原 Set 本身有序（不加 sorted，Claude 執行得到 `{1, 2, 3, 4} {3} {1, 2} {4} {1, 2, 4}`，這是 Set 的寫法；`sorted()` 的結果是 `list`）。`{1, 2} <= A` 問「{1, 2} 是不是 A 的子集合」。**比較集合內容時，用集合語意；要求輸出順序時再排序。**

> [!warning] Claude 提醒：`^` 在整數和集合上意思不同
> 集合的 `A ^ B` 是對稱差集；整數的 `1 ^ 10` 是位元 XOR（[[PROG1 Midterm 考古題#A3 位元運算（8 分）|考古題 A3]]），兩者都不是次方（次方是 `**`）。`|`、`&` 也一樣：用在 int 是位元運算，用在 set 是聯集、交集。

### 3.4 原地更新與子集合

對應投影片：W11–13｜76–78。

**Set 的原地更新與子集合。** 有時要讓原集合保留運算結果，而不是先建立新集合。update 原地聯集；intersection_update 原地交集；issubset 判斷包含關係。

> [!example] 範例：Set 的原地更新與子集合
> ```python
> A = {1, 2, 3}
> B = {3, 4}
> A.update(B)          # A |= B
> print(sorted(A))
> A.intersection_update({2, 3, 9})
> print(sorted(A))
> print(A.issubset({1, 2, 3, 4}))
> ```

> [!solution]- 輸出
> ```text
> [1, 2, 3, 4]
> [2, 3]
> True
> ```
> 容易誤解：`A | B` 建立新 Set，`A |= B` 改變 A。**帶 _update 的版本會修改原集合；無 _update 的通常回傳新集合。**

> [!tip] Claude 補充：_update 版本回傳 None
> 和 [[#1.3 加入資料：append、輸入、串接與初始化|1.3]] 的 append 一樣：Claude 執行 `r = A.update(B)`，`r` 是 `None`、A 變成 `{1, 2, 3, 4}`；`C = A | B` 則 A 不變、C 是新集合。所以 `A = A.update(B)` 會把 A 弄成 None。

**Set 的其他建構方式與操作規則。** 透過字串建立不重複的字元集合；並比較真子集與超集合。`set(iterable)` 擷取唯一元素；空 Set 應用 `set()` 建立。

> [!example] 範例：Set 的其他建構方式與操作規則
> ```python
> letters = set('qwerty')
> empty = set()
> print(len(letters))
> print(len(empty))
> A = {1, 2, 3}
> B = {3, 4}
> print(A.issuperset({1, 2}))
> print(A > {1, 2})
> ```

> [!solution]- 輸出
> ```text
> 6
> 0
> True
> True
> ```
> 容易誤解：`{}` 表示空 Dictionary；`A > B` 表示真超集合而非單純大小比較。**集合的 < / > 比較的是元素包含關係，不是元素個數。**

> [!tip] Claude 補充：`<` 和 `<=` 差一個「相等」
> Claude 執行：`A > A` 是 `False`、`A >= A` 是 `True`（真超集合不能相等）；`{5} < A` 和 `{5} > A` 都是 `False`，雖然 `{5}` 的元素比較少：兩個集合沒有包含關係時，兩個方向都不成立。`set('hello')` 只有 4 個元素（`e h l o`），重複的 l 只留一個。

> [!note] 觀念統整：Set 運算速查：新集合 vs. 原地更新
> 同一個數學集合運算，在 Python 有「回傳新集合」與「修改 A」兩種版本。`A op B` 回傳結果；`A op= B` 或 update 會改變 A 本身。
>
> | 操作目的 | 回傳新 Set | 修改原 Set |
> | --- | --- | --- |
> | 聯集 | `A \| B`、`union(B)` | `A \|= B`、`update(B)` |
> | 交集 | `A & B`、`intersection(B)` | `A &= B`、`intersection_update(B)` |
> | 差集 | `A - B`、`difference(B)` | `A -= B`、`difference_update(B)` |
> | 對稱差集 | `A ^ B`、`symmetric_difference(B)` | `A ^= B`、`symmetric_difference_update(B)` |
>
> 容易誤解：差集 A-B 有方向性；set 的比較符號不是大小排序。**是否修改 A，應由資料合約決定，不能忽略。**（Claude 把八個方法都對 `A = {1, 2, 3}`、`B = {3, 4}` 執行過一次：左欄回傳新 Set、A 不變；右欄回傳 None、A 被改成結果。）

### 練習 4：集合交集與差集

對應投影片：W11–13｜79–82。

> [!question] 學生填空 4｜集合交集與差集
> A 與 B 都有的值是什麼？只存在 A 的值是什麼？填入兩個集合符號。先寫預測輸出，再寫填空答案；不要先按 Run。
> ```python
> A = {1, 2, 3}
> B = {3, 4}
> print(sorted(A ____ B))
> print(sorted(A ____ B))
> ```
> 投影片旁註：加入 `sorted()` 只是為了讓輸出順序固定，方便閱讀及比較答案，**並不是集合運算本身所必須的語法**。以 `print(sorted(A - B))` 為例：`A - B` 先執行集合差集運算 → `{1, 2}`（Set）→ `sorted()` → `[1, 2]`（List）。

> [!solution]- 參考解答 4｜交集用 &，差集用 -
> 填空答案：第一格 `&`；第二格 `-`。
> ```python
> A = {1, 2, 3}
> B = {3, 4}
> print(sorted(A & B))
> print(sorted(A - B))
> ```
> ```text
> [3]
> [1, 2]
> ```
> 執行追蹤：
>
> | 步驟 | 目前值／條件 | 下一個狀態 |
> | --- | --- | --- |
> | 1 | `A={1,2,3}, B={3,4}` | 共同元素是 3 |
> | 2 | `A&B` | `{3}` |
> | 3 | `A-B` | `{1, 2}` |
>
> 為什麼要這樣改：交集 `A&B` 具有交換性；差集 `A-B` 不具有交換性，`B-A` 等於 `{4}`。

> [!failure] 常見錯誤：以為差集可交換
> 請說出：(1) 預期得到什麼？(2) 實際會得到什麼？(3) 違反了哪一條資料規則？
> ```python
> A = {1, 2, 3}
> B = {3, 4}
> # 故意錯誤的推論：差集可交換?!
> print((A - B) == (B - A))
> ```

> [!solution]- 預期輸出與分析
> ```text
> False
> ```
> （Claude 執行）(1) 以為差集和交集一樣可以交換，預期 `True`。(2) 實際 `False`。(3) 投影片的兩張 Venn 圖：`A - B` 塗的是左邊只屬於 A 的 {1, 2}；`B - A` 塗的是右邊只屬於 B 的 {4}。Claude 另外確認 `A & B`、`A | B`、`A ^ B` 三種都可交換（`==` 結果都是 `True`），只有差集不行。

### 3.5 Set 與 List：何時應該去重

對應投影片：W11–13｜83。

> [!note] 觀念統整：Set 與 List：何時應該去重？
> 01 先保存觀測 → 02 問總筆數？ → 03 問不同標籤？ → 04 用適合的容器。
>
> | 寫法 | 回答什麼 |
> | --- | --- |
> | `len(records)` | 所有觀測筆數，重複記錄也算。 |
> | `len(set(labels))` | 不同標籤種類數。 |
> | `set(list_data)` | 刻意丟掉重複元素；也不保留序列索引順序。 |
> | `A\|B` / `A&B` | 回答集合運算，不回答發生頻率。 |
>
> 整合結論：**Set 是從資料導出的「唯一性視圖」，不該無故取代原始 List。**

### 練習 5：筆數與不同值的數量

對應投影片：W11–13｜84–87。

> [!question] 學生填空 5｜筆數與不同值的數量
> 有 3 次出勤但只有 2 種路線。請填出計數式。先寫預測輸出，再寫填空答案；不要先按 Run。
> ```python
> routes = ['Campus', 'Station', 'Campus']
> print(____(routes))
> print(len(____(routes)))
> ```

> [!solution]- 參考解答 5｜len(list) 是筆數，len(set(list)) 是種類數
> 填空答案：第一格 `len`；第二格 `set`。
> ```python
> routes = ['Campus', 'Station', 'Campus']
> print(len(routes))
> print(len(set(routes)))
> ```
> ```text
> 3
> 2
> ```
> 執行追蹤：
>
> | 步驟 | 目前值／條件 | 下一個狀態 |
> | --- | --- | --- |
> | 1 | routes 中有 3 個元素 | 長度 3 |
> | 2 | `set(routes)` 去重 | Campus / Station |
> | 3 | `len(set(routes))` | 2 |
>
> 投影片的圖：`routes` 的三格 Campus、Station、Campus 往下對到 `set(routes)` 的兩格 Campus、Station，兩個 Campus 合成一個（去除重複的元素）。為什麼要這樣改：`len(list)` 是筆數；`len(set(list))` 是不同值數量。不能為了便捷把 3 筆觀測縮成 2 筆。

> [!failure] 常見錯誤：拿 Set 來存觀測
> 請說出：(1) 預期得到什麼？(2) 實際會得到什麼？(3) 違反了哪一條資料規則？
> ```python
> routes = ['Campus', 'Station', 'Campus']
> records = set(routes) # 故意錯誤：拿來存觀測
> print('筆數=', len(records))
> ```

> [!solution]- 預期輸出與分析
> ```text
> 筆數= 2
> ```
> （Claude 執行）(1) 預期筆數是 3。(2) 實際印出 2，而且程式沒有任何錯誤訊息，是 logic error。(3) 違反「每次讀入就是一筆觀測，不應無故刪除重複資料」：Set 把兩次 Campus 出勤合成一個元素，第 2 次出勤從此消失。

### 3.6 情境：重複值不是錯誤

對應投影片：W11–13｜88。

**重複值不是錯誤：Set 用在獨立問題上。** 同份資料，兩種問題：教師想問資料量（3 筆）與不同路線種類（2 種），不能把兩個問題混在一起。

> [!example] 範例：重複值不是錯誤：Set 用在獨立問題上
> ```python
> records = [
>  {'route':'Campus','minutes':45},
>  {'route':'Station','minutes':30},
>  {'route':'Campus','minutes':15}
> ]
> labels = [r['route'] for r in records]
> unique_labels = set(labels)
> print(len(records), len(unique_labels))
> ```

> [!solution]- 輸出
> ```text
> 3 2
> ```
> 並且原來的 records 沒有被改變（Claude 執行：`records[2]` 仍是 `{'route': 'Campus', 'minutes': 15}`）。投影片的圖：`records`（原始資料，List of Dicts）分成兩條路，左邊「保留觀測紀錄」用 List 做統計筆數、平均值；右邊「擷取不重複的值」用 Set 做統計種類、集合運算。設計決策：保留 List of Dicts 作主資料；需要唯一值時另行建立 Set。驗證焦點：確認 Campus 的兩次紀錄仍存在。

> [!tip] cs231n 補充：set comprehension 一行做完
> `labels` 和 `unique_labels` 兩步可以用 set comprehension 合成一步：`{r['route'] for r in records}`，Claude 執行 `sorted(...)` 得到 `['Campus', 'Station']`。[[#4.6 測試、AI 協作與課堂小專案|4.6]] 的 `unique_routes()` 可以就這樣寫。

## 4 整合：可驗證的紀錄管理

對應投影片：W11–13｜89–106。

將 List／Nested List／Dict／Set 組合成一個小型任務：保留紀錄、篩選、分組、儲存與測試。

### 4.1 白板示意圖：先訂規格

對應投影片：W11–13｜90–91。

投影片第 90 頁是整章的白板示意圖「可驗證的紀錄管理：從需求規格到查詢、分組與驗證」，右上角的便條寫著三個目標：☑ `List[Dict]`、☑ 分組（`Dict[str, List]`）、☑ 不改壞原始資料（copy）。白板的八格就是這一章的順序：

| 格   | 標題                                     | 重點                                                                        |
| --- | -------------------------------------- | ------------------------------------------------------------------------- |
| 0   | 先訂規格，不急著選容器                            | 每筆紀錄有 route、km、minutes；路線名稱**可重複**；資料必須**維持輸入順序**；查詢結果**不應改壞**原始 records。 |
| 1   | 從輸入文字建立單筆紀錄                            | 用函式 `parse_trip(line)` 將一行文字轉成一筆 dict。                                    |
| 2   | 保留每一筆紀錄的順序與重複                          | 將多行輸入轉成 records（`List[Dict]`）；重複 route **不能刪除**，`append()` 依輸入順序加入。       |
| 3   | 失敗示範：以 route 為 key 會丟資料                | 後面的紀錄會覆蓋前面的紀錄：這是**邏輯設計錯誤**（資料被覆蓋），不是 Python 執行錯誤。                         |
| 4   | 設計 `filter_duration(records, minimum)` | 回傳新的 List，並使用 `record.copy()` 避免共用同一個物件。                                  |
| 5   | 逐步驗證：篩選條件與結果                           | 修改篩選結果不會影響原始資料（避免共用參考的**副作用**）。                                           |
| 6   | `group_by_route` 保留同 key 多筆            | `groups[route]` 是一個 List：`route → [record1, record2, ...]`。               |
| 7   | 分組完成後的巢狀存取                             | 用串列推導式一次取出該路線的所有 minutes。                                                 |

白板底部的核心資料結構：**原始資料用 `List[Dict]`；篩選回傳新 `List`；分組用 `Dict[str, List[Dict]]`；需要唯一值時才另外建立 `Set`。**

> [!tip] Claude 補充：`List[Dict]` 這種寫法
> `List[Dict]` 讀作「裡面裝 dict 的 List」，`Dict[str, List[Dict]]` 讀作「key 是字串、value 是『裝 dict 的 List』的 dict」。這是描述資料形狀的寫法（Python 的 type hint 也長這樣），不是要你在程式裡打出來。

**先訂規格，不急著選容器。** 流程：原始輸入 → 驗證解析 → 保留紀錄 → 條件篩選 → 分組／集合 → 測試與儲存，整條路上**同一份 records 不被查詢任意改變**。

- Input → Requirement：一筆紀錄有 route、km、minutes；路線名稱可重複，資料必須維持輸入順序。
- 設計決策：查詢功能不應改變原始 records。相同 route 的兩筆資料不可覆寫。
- 驗證焦點：正常、重複、空資料與編輯查詢結果都要測。
- 觀察：**使用 `List[Dict]` 保留資料，再產生查詢結果。**

### 4.2 第 1–2 步：建立並保留每一筆紀錄

對應投影片：W11–13｜92–93。

**第 1 步：從輸入文字建立單筆紀錄。** 輸入 → 欄位：原本一行字串有三個欄位，先拆分、轉型、再賦予名稱。設計決策：parse_trip 負責解析；record 讓其他函式使用有意義的欄位名稱。完整檔案版會再加上輸入驗證。

> [!example] 範例：第 1 步：從輸入文字建立單筆紀錄
> ```python
> def parse_trip(line):
>     route, km, mins = line.split(',')
>     return route, float(km), int(mins)
>
> route, km, minutes = parse_trip('Campus,12.5,45')
> record = {'route': route,
>           'km': km, 'minutes': minutes}
> print(record)
> ```

> [!solution]- 輸出
> ```text
> {'route': 'Campus', 'km': 12.5, 'minutes': 45}
> ```
> 驗證焦點：三個欄位的型態是否正確？（Claude 執行 `type()`：`str`、`float`、`int`。）`parse_trip` 回傳一個 tuple `('Campus', 12.5, 45)`，再拆成三個名稱、裝進 dict。完整驗證版就是 [[PROG1 Week 10 整理#W10 整合實作：行程紀錄程式|W10 整合實作]] 的 `parse_trip()`：檢查欄位數、空標籤、數值與範圍，失敗就 `raise ValueError`。

**第 2 步：保留每一筆紀錄的順序與重複。** 保留完整資料：一筆紀錄是 dict；三筆紀錄是有順序的 list。設計決策：每次 append 一個新 dict，重複 route 不會被刪除。

> [!example] 範例：第 2 步（片段：需先定義第 1 步的 `parse_trip()`）
> ```python
> lines = ['Campus,12.5,45',
>          'Station,3.5,30',
>          'Campus,0,15']
> records = []
> for line in lines:
>     route, km, minutes = parse_trip(line)
>     records.append({'route': route,
>                     'km': km, 'minutes': minutes})
> print(len(records))
> ```

> [!solution]- 輸出
> ```text
> 3
> ```
> 觀察：3 筆紀錄，最後一筆仍是 Campus / 15 分鐘。驗證焦點：回頭檢查 `records[2]["minutes"]`（Claude 執行：`15`；整筆是 `{'route': 'Campus', 'km': 0.0, 'minutes': 15}`，`float('0')` 是 `0.0`）。

### 4.3 失敗示範：以 route 為 key 會丟資料

對應投影片：W11–13｜94。

**失敗示範：以 route 為 key 會丟資料。** 故意錯誤的表示法：Dict 的每個 key 只能對應一個 value；新資料同 key 會覆寫舊值。

> [!failure] 故意錯誤的表示法：route → 一筆 record
> ```python
> records = [
>     {'route': 'Campus', 'minutes': 45},
>     {'route': 'Campus', 'minutes': 15}
> ]
> by_route = {}
> for record in records:
>     by_route[record['route']] = record
> print(by_route['Campus']['minutes'])
> ```

> [!solution]- 輸出與分析
> ```text
> 15
> ```
> 驗證焦點：第 1 筆的 45 分鐘去哪裡？觀察：**只得到 15；這是設計錯誤，不是 Python 執行錯誤。** Claude 印出整個 `by_route`：`{'Campus': {'route': 'Campus', 'minutes': 15}}`，`len(records)` 是 2、`len(by_route)` 是 1。設計決策：需求是保留多筆，不能把每個 route 直接映射到單一 record。

### 4.4 第 3 步：filter_duration

對應投影片：W11–13｜95–96。

**第 3 步：設計 filter_duration 的輸入輸出。** Function → 合約：查詢至少 30 分鐘的觀測；邊界 30 必須被包含。設計決策：輸入：records 與 minimum。輸出：新 list，裡面是匹配紀錄的獨立 dict。驗證焦點：45、30、15 → 應留下 45、30。

> [!example] 範例：第 3 步：設計 filter_duration 的輸入輸出
> ```python
> def filter_duration(records, minimum):
>     selected = []
>     for record in records:
>         if record['minutes'] >= minimum:
>             selected.append(record.copy())
>     return selected
> ```

觀察：原來的 records 不被篩選操作改變。

**逐步驗證：篩選條件與結果。** Test 1：正常與共享參照。若修改查詢結果反過來改變原資料，Function 的資料合約就被破壞。

> [!example] 範例：逐步驗證：篩選條件與結果（片段：需先定義 `filter_duration()`）
> ```python
> records = [
>  {'route':'Campus','minutes':45},
>  {'route':'Station','minutes':30},
>  {'route':'Campus','minutes':15}
> ]
> selected = filter_duration(records, 30)
> print([r['minutes'] for r in selected])
> selected[0]['minutes'] = 999
> print(records[0]['minutes'])
> ```

> [!solution]- 輸出
> ```text
> [45, 30]
> 45
> ```
> 觀察：`[45, 30]`；45（來源沒有被改成 999）。設計決策：針對平面 scalar fields，可使用 `record.copy()` 防止共用同一個 dict。驗證焦點：選出的時間與來源時間要分別檢查。

> [!failure] Claude 示範：拿掉 `.copy()` 或把 `>=` 寫成 `>`
> 兩個版本都「看起來能跑」：
> - `selected.append(record)`（沒有 copy）：篩選結果仍是 `[45, 30]`，但 `selected[0]['minutes'] = 999` 之後，`records[0]['minutes']` 也變成 **999**。selected 裡裝的是原本那幾個 dict 的參照（[[#2.6 Alias 與淺複製|2.6]]）。
> - `record['minutes'] > minimum`：結果變成 `[45]`，邊界 30 被漏掉。
>
> （Claude 執行兩個版本。）所以投影片的驗證焦點要兩件都檢查：**選出的值對不對、來源有沒有被改。**

> [!tip] cs231n 補充：用帶 if 的推導式寫 filter_duration
> [[#1.8 推導式的更多用法|1.8]] 的「推導式 + if」正好是篩選：
> ```python
> def filter_duration(records, minimum):
>     return [record.copy() for record in records
>             if record['minutes'] >= minimum]
> ```
> Claude 用同一組 records 執行：結果 `[45, 30]`、改 999 後來源仍是 45、`filter_duration([], 30)` 是 `[]`，和投影片的迴圈版完全一樣。考試寫哪一種都可以；迴圈版比較容易逐行追蹤。

### 4.5 第 4 步：group_by_route

對應投影片：W11–13｜97–98、103。

**第 4 步：group_by_route 保留同 key 多筆。** Function → 分組：同一個路線可以有多次旅程；要依 route 查詢每一筆。設計決策：Dict 的 value 不再是一筆 record，而是裝多筆 record 的 List。驗證焦點：Campus 的長度應是 2。

> [!example] 範例：第 4 步：group_by_route 保留同 key 多筆
> ```python
> def group_by_route(records):
>     groups = {}
>     for record in records:
>         route = record['route']
>         if route not in groups:
>             groups[route] = []
>         groups[route].append(record.copy())
>     return groups
> ```

觀察：`route → [record_1, record_2, ...]`，不再覆寫舊資料。

**逐步驗證：分組完成後的巢狀存取。** Test 2：重複路線。同時檢查 route 有幾組，以及每組有幾筆觀測。

> [!example] 範例：逐步驗證：分組完成後的巢狀存取（片段：需先定義 `group_by_route()`）
> ```python
> records = [
>  {'route':'Campus','minutes':45},
>  {'route':'Station','minutes':30},
>  {'route':'Campus','minutes':15}
> ]
> groups = group_by_route(records)
> print(len(groups))
> print(len(groups['Campus']))
> print([r['minutes'] for r in
>        groups.get('Campus', [])])
> ```

> [!solution]- 輸出
> ```text
> 2
> 2
> [45, 15]
> ```
> 設計決策：`groups[route]` 是 List；`groups[route][0]` 是 Dict；後面還能讀 minutes（白板：`groups['Campus'][0]['minutes']` → 45）。驗證焦點：若 Campus 不存在，`get(..., [])` 回空 List（Claude 執行：`groups.get('Library', [])` 是 `[]`，`groups['Library']` 則是 `KeyError: 'Library'`）。

> [!tip] Claude 補充：groups 長什麼樣子
> Claude 印出整個 `groups`：
> ```text
> {'Campus': [{'route': 'Campus', 'minutes': 45}, {'route': 'Campus', 'minutes': 15}], 'Station': [{'route': 'Station', 'minutes': 30}]}
> ```
> 讀 `groups['Campus'][0]['minutes']` 時一層一層剝：`groups['Campus']` 是 List（dict 用 key）→ `[0]` 是第一筆 dict（List 用索引）→ `['minutes']` 是 45（dict 用 key）。三層括號就是 `Dict[str, List[Dict]]` 的三層。

> [!note] 觀念統整：篩選與分組：兩種不同的資料視圖
> 01 原始 records → 02 filter：挑子集 → 03 group：按 key 分類 → 04 複製：避免修改來源。
>
> | 呼叫 | 結果 |
> | --- | --- |
> | `filter_duration(records, 30)` | 保留時間 ≥ 30 的原始紀錄副本。 |
> | `group_by_route(records)` | 同一路線的所有紀錄組在一個 List。 |
> | `record.copy()` | 平面 dict 逐筆複製；避免來源資料被外部直接改掉。 |
> | empty input | filter 得 `[]`，group 得 `{}`，不是例外。 |
>
> 整合結論：**Function 的輸入輸出要能用簡單反例驗證，不只要「跑得動」。**

### 練習 6：分組避免覆寫

對應投影片：W11–13｜99–102。

> [!question] 學生填空 6｜分組避免覆寫
> 請補齊兩個缺口，確保 Campus 同名兩筆不會遺失。先寫預測輸出，再寫填空答案；不要先按 Run。`records` 是 List of Dictionaries：
>
> | Index | route | minutes |
> | --- | --- | --- |
> | 0 | Campus | 45 |
> | 1 | Station | 30 |
> | 2 | Campus | 15 |
>
> ```python
> groups = {}
> for record in records:
>     route = record['route']
>     if route not in groups:
>         groups[route] = ____
>     groups[route].____(record.copy())
> ```

> [!solution]- 參考解答 6｜每個 key 對應一個 list，用 append 逐筆新增
> 填空答案：第一格 `[]`；第二格 `append`。
> ```python
> groups = {}
> for record in records:
>     route = record['route']
>     if route not in groups:
>         groups[route] = []
>     groups[route].append(record.copy())
> print([r['minutes'] for r in groups['Campus']])
> ```
> ```text
> [45, 15]
> ```
> 執行追蹤（Claude 在迴圈每一輪結束時印出 groups，結果相同）：
>
> | 步驟 | 目前值／條件 | 下一個狀態 |
> | --- | --- | --- |
> | 1 | Campus,45 | `groups[Campus] = [45]` |
> | 2 | Station,30 | `groups[Station] = [30]` |
> | 3 | Campus,15 | `groups[Campus] = [45, 15]` |
>
> 目標：Campus → `[0] minutes: 45`、`[1] minutes: 15`；Station → `[0] minutes: 30`（Key → Value 是 List of Dicts）。為什麼要這樣改：dict 的同 key 直接指定會覆寫；應讓每個 key 對應 list，用 append 逐筆新增。
>
> 投影片標出「需要 copy 原因」：`append(record)` 時，`records[0]` 和分組結果指向**同一個 Dict**（minutes: 45）；`append(record.copy())` 時是**兩個獨立的 Dict**。Claude 執行沒有 copy 的版本，改 `groups['Campus'][0]['minutes'] = 999` 之後 `records[0]['minutes']` 也是 999。

> [!failure] 常見錯誤：同 route 只留下最後一筆
> 請說出：(1) 預期得到什麼？(2) 實際會得到什麼？(3) 違反了哪一條資料規則？
> ```python
> groups = {}
> for record in records:
>     groups[record['route']] = record
> # 故意錯誤：同 route 只留下最後一筆
> ```

> [!solution]- 預期輸出與分析
> Claude 加上 `print(groups)` 執行：
> ```text
> {'Campus': {'route': 'Campus', 'minutes': 15}, 'Station': {'route': 'Station', 'minutes': 30}}
> ```
> (1) 預期 Campus 保留 45 和 15 兩筆。(2) 實際只剩 15：第 1 輪 Campus → minutes: 45，第 3 輪同一個 key 被指定成 minutes: 15，**Campus：45 被 15 覆寫**。(3) **這不是 Python 語法錯誤，而是資料結構的設計錯誤**：違反「相同 route 的兩筆資料不可覆寫」。另一種常見寫法 `groups[route] = [record.copy()]`（每次都建新 List）也一樣錯，Claude 執行得 `[15]`：要用 append 加進**已經存在**的 List。

### 4.6 測試、AI 協作與課堂小專案

對應投影片：W11–13｜104–106。

**測試策略：不只是正常輸入。** 正常／邊界／反例：一般輸出正確，不代表所有資料情境都符合規格。設計決策：根據合約先寫預期：30 的邊界、重複標籤、空資料與可變物件隔離。驗證焦點：預期結果要獨立於被測的程式推導。

> [!example] 範例：測試策略（片段：需先定義 `filter_duration()`、`group_by_route()` 與 records）
> ```python
> # 對 filter_duration 設計預期結果
> assert [r['minutes'] for r in
>         filter_duration(records, 30)] == [45, 30]
>
> assert filter_duration([], 30) == []
> assert len(group_by_route(records)['Campus']) == 2
>
> # 更要測試查詢結果不影響 source
> ```

> [!solution]- Claude 執行：三個 assert 都通過，再補上最後一行註解要的測試
> 三個 assert 沒有任何輸出（`assert` 的意思見 [[PROG1 Week 10 整理#實作單元 04：文件說明與測試依據|W10 實作單元 04]]）。註解說「更要測試查詢結果不影響 source」，Claude 補寫：
> ```python
> selected = filter_duration(records, 30)
> selected[0]['minutes'] = 999
> assert records[0]['minutes'] == 45
> groups = group_by_route(records)
> groups['Campus'][0]['minutes'] = 999
> assert records[0]['minutes'] == 45
> assert group_by_route([]) == {}
> print("isolation tests passed")
> ```
> ```text
> isolation tests passed
> ```
> 觀察：可執行完整版單元測試附於教師程式與學生專案。

**AI 協作：先請它比較資料表示法。** Specify → Inspect → Verify：AI 最容易給出看似短、卻默默遺失資料的程式。範例指令：

> 「先不要寫程式。我們要保存依輸入順序到達的路線紀錄，路線名稱和完整紀錄都可能重複。比較 list-of-records 與 route-to-one-record 是否符合需求，再提出 route-to-list-of-records 的替代設計，並給出能揭露資料遺失或共享參照問題的測試。」

設計決策：先比較模型是否保留需求，再讓 AI 提出可被反例推翻的測試。驗證焦點：請用 Campus45、Campus15 的反例檢查。觀察：**把責任放在人的合約、執行追蹤與測試，不只看 AI 產生的行數。**

**課堂小專案：資料功能之間如何合作。** 整合 Input / Process / Output：把單一功能拆為可測試的 Function，比把所有語句塞進一個大迴圈更容易查錯。設計決策：trip_core 處理解析；collections_lab 處理查詢；demo 控制程式執行。

> [!example] 範例：課堂小專案 demo.py（需要教師附檔 `trip_core.py`、`collections_lab.py`）
> ```python
> from trip_core import build_record
> from collections_lab import (
>     filter_duration, group_by_route, unique_routes
> )
> lines = ['Campus,12.5,45',
>          'Station,3.5,30', 'Campus,0,15']
> records = [build_record(line) for line in lines]
> print([r['minutes'] for r in
>        filter_duration(records, 30)])
> print(len(unique_routes(records)))
> ```

> [!solution]- Claude 執行：自己寫兩個模組代替附檔
> 投影片的觀察：`[45, 30]`；2（完整版並顯示分組結果）。驗證焦點：下載附檔後，在同資料夾執行 `python demo.py`。Claude 沒有教師附檔，依前面的程式寫了兩個最小版本放在同一資料夾（不是教師的完整版，沒有輸入驗證）：
> ```python
> # trip_core.py
> def parse_trip(line):
>     route, km, mins = line.split(',')
>     return route, float(km), int(mins)
>
>
> def build_record(line):
>     route, km, minutes = parse_trip(line)
>     return {'route': route, 'km': km, 'minutes': minutes}
> ```
> ```python
> # collections_lab.py：filter_duration、group_by_route 同 4.4、4.5，另加
> def unique_routes(records):
>     return {record['route'] for record in records}
> ```
> ```console
> $ python demo.py
> [45, 30]
> 2
> ```
> 和投影片的觀察一致。模組與 `from … import …` 的用法見 [[PROG1 Week 10 整理#W10 整合實作：行程紀錄程式|W10 整合實作]] 最後的 Module 一段。

## 5 選讀：從 Nested List 到 NumPy ndarray（cs231n）

對應：CS231n Python Numpy Tutorial 的 Numpy 一節（Arrays、Array indexing、Datatypes、Array math、Broadcasting）。投影片沒有這一章。

> [!abstract] 為什麼要讀這一章？
> 第 2 章的「Array」是 nested list：每一列可以不等長、可以放不同型態，加減乘要自己寫迴圈。數值計算（例如 CS231n 的機器學習）用的是 **NumPy 的 ndarray**：一個形狀固定（每列一樣長）、元素同型態的格子，運算一次作用在整個陣列上。這一章用第 1–2 章學過的例子對照兩者，**考試以第 1–4 章為準**。
>
> 本章所有程式都先寫 `import numpy as np`（`np` 是慣用的縮寫）。範例是 Claude 依 cs231n 的主題重寫的，用 NumPy 2.5 執行。

| 比較 | nested list（第 2 章） | NumPy ndarray |
| --- | --- | --- |
| 每列長度 | 可以不同 | 必須相同（矩形） |
| 元素型態 | 可以混合 | 同一種（dtype） |
| 取一格 | `a[i][j]` | `a[i, j]`（`a[i][j]` 也行） |
| 切片 | 建立新的 List（複製） | **view**：和原陣列共用資料 |
| `+`、`*` | 串接、重複序列 | 逐元素加、乘 |
| 建立零矩陣 | `[[0] * m for i in range(n)]` | `np.zeros((n, m))` |

### 5.1 建立 ndarray：shape 與 rank

cs231n 的 Arrays 小節：用 `np.array(nested list)` 建立陣列；`shape` 是各維度長度組成的 tuple；**rank**（維度數，`ndim`）是 shape 的長度。

> [!example] cs231n 範例：從第 2 章的 nested list 建立 ndarray
> ```python
> import numpy as np
>
> a = np.array([[1, 2, 3], [4, 5, 6]])
> print(a)
> print(type(a).__name__)
> print(a.shape, a.ndim, a.dtype)
> print(a[0, 2], a[0][2])
> a[1, 0] = 40
> print(a)
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> [[1 2 3]
>  [4 5 6]]
> ndarray
> (2, 3) 2 int64
> 3 3
> [[ 1  2  3]
>  [40  5  6]]
> ```
> 印出來沒有逗號，是 ndarray 的顯示方式。shape `(2, 3)`：2 列 3 欄；rank 2。`a[0, 2]` 一次給兩個索引，和 [[#2.1 List 裡面還有 List|2.1]] 的 `a[0][2]` 結果相同。

> [!failure] Claude 示範：不等長的 nested list 不能變成 ndarray
> ```python
> import numpy as np
> a = np.array([[1, 2, 3, 4], [5, 6], [7, 8, 9]])
> ```

> [!solution]- 輸出與分析（Claude 執行）
> ```text
> ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (3,) + inhomogeneous part.
> ```
> [[#2.3 走訪二維資料|2.3]] 的不規則 nested list 在 NumPy 2 直接報錯：ndarray 一定是矩形。這就是投影片要用 nested list 教「Array」的原因之一：課堂資料的每一列可以不一樣長。

> [!example] cs231n 範例：常用的建立函式
> ```python
> import numpy as np
>
> print(np.zeros((2, 3)))
> print(np.ones((1, 3)))
> print(np.full((2, 2), 7))
> print(np.eye(3))
> r = np.random.random((2, 3))
> print(r.shape, r.min() >= 0, r.max() < 1)
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> [[0. 0. 0.]
>  [0. 0. 0.]]
> [[1. 1. 1.]]
> [[7 7]
>  [7 7]]
> [[1. 0. 0.]
>  [0. 1. 0.]
>  [0. 0. 1.]]
> (2, 3) True True
> ```
> 參數是 shape（一個 tuple，所以有兩層括號）。`np.eye(3)` 是 3 × 3 單位矩陣；`np.random.random` 產生 [0, 1) 的隨機數（每次不同，所以這裡只印 shape 與範圍）。`np.zeros((2, 3), dtype=int)` 之後 `z[0, 1] = 9`，只有第 0 列改變：**沒有 [[#練習 3：二維 List 的共享參照|練習 3]] 的共享列問題**。

### 5.2 索引與切片：view、整數陣列、布林陣列

**切片是 view。** cs231n 特別提醒：ndarray 的切片和原陣列**共用同一份資料**，改切片就是改原陣列。這和 List 相反：List 切片會複製（[[#1.9 Slice：切出一段|1.9]]）。

> [!example] cs231n 範例：ndarray 切片 vs. List 切片
> ```python
> import numpy as np
>
> a = np.array([[1, 2, 3, 4],
>               [5, 6, 7, 8],
>               [9, 10, 11, 12]])
> b = a[:2, 1:3]
> print(b)
> b[0, 0] = 77
> print(a[0, 1])
> c = a[:2, 1:3].copy()
> c[0, 0] = 0
> print(a[0, 1])
>
> L = [[1, 2, 3, 4], [5, 6, 7, 8]]
> part = L[0][1:3]
> part[0] = 77
> print(L[0])
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> [[2 3]
>  [6 7]]
> 77
> 77
> [1, 2, 3, 4]
> ```
> `a[:2, 1:3]` 是「前兩列、第 1–2 欄」。改 `b[0, 0]` 之後 `a[0, 1]` 變成 77：b 是 a 的 view，是 [[#2.6 Alias 與淺複製|2.6]] 的 alias 現象換了一個形式。`.copy()` 之後的 c 是獨立的，改 c 不影響 a（第二個 77 是剛剛改 b 留下的）。最後的 List 版本：`L[0][1:3]` 是新 List，改它不影響 L。

> [!example] cs231n 範例：整數索引會降低 rank，切片不會
> ```python
> import numpy as np
>
> a = np.array([[1, 2, 3, 4],
>               [5, 6, 7, 8],
>               [9, 10, 11, 12]])
> row_r1 = a[1, :]
> row_r2 = a[1:2, :]
> print(row_r1, row_r1.shape)
> print(row_r2, row_r2.shape)
> col_r1 = a[:, 1]
> col_r2 = a[:, 1:2]
> print(col_r1, col_r1.shape)
> print(col_r2.shape)
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> [5 6 7 8] (4,)
> [[5 6 7 8]] (1, 4)
> [ 2  6 10] (3,)
> (3, 1)
> ```
> 同樣是「第 1 列」：`a[1, :]` 用整數取，得到 rank 1 的 `(4,)`；`a[1:2, :]` 用切片取，保留成 rank 2 的 `(1, 4)`。取欄也一樣。這是 nested list 沒有的操作：List 要取一整欄得寫 `[row[1] for row in L]`。

> [!example] cs231n 範例：整數陣列索引與布林陣列索引
> ```python
> import numpy as np
>
> a = np.array([[1, 2], [3, 4], [5, 6]])
> print(a[[0, 1, 2], [0, 1, 0]])
> print(np.array([a[0, 0], a[1, 1], a[2, 0]]))
>
> minutes = np.array([45, 30, 15, 60])
> mask = minutes >= 30
> print(mask)
> print(minutes[mask])
> print(minutes[minutes < 30])
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> [1 4 5]
> [1 4 5]
> [ True  True False  True]
> [45 30 60]
> [15]
> ```
> 整數陣列索引：兩個 List 一一配對成 (0, 0)、(1, 1)、(2, 0) 三個位置。布林索引：`minutes >= 30` 對每個元素比較，得到同形狀的 True/False 陣列（mask），`minutes[mask]` 只留下 True 的位置。這就是 [[#4.4 第 3 步：filter_duration|4.4]] 的篩選，換成一行陣列運算；[[#1.8 推導式的更多用法|1.8]] 的 `[m for m in minutes if m >= 30]` 是 List 版本。

### 5.3 Datatype 與陣列運算

**Datatype。** ndarray 的元素都是同一種型態，存在 `dtype`。NumPy 依照資料猜 dtype，也可以用 `dtype=` 指定。

> [!example] cs231n 範例：dtype
> ```python
> import numpy as np
>
> x = np.array([1, 2])
> y = np.array([1.0, 2.0])
> z = np.array([1, 2], dtype=np.float64)
> print(x.dtype, y.dtype, z.dtype)
> print(np.array([3.7, -2.7]).astype(np.int64))
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> int64 float64 float64
> [ 3 -2]
> ```
> 轉成整數時是向零截斷，和 `int(-2.7)` 是 −2 一樣（[[PROG1 Week 10 整理#W10-01 Function 的基本觀念|W10-01]] 的 floor／int 比較）。

**逐元素運算。** cs231n 的 Array math 小節：`+ - * /` 與 `np.sqrt` 都是**逐元素**作用；矩陣乘法要用 `dot` 或 `@`。

> [!example] cs231n 範例：同一個符號，List 和 ndarray 意思不同
> ```python
> import numpy as np
>
> L = [1, 2, 3]
> A = np.array([1, 2, 3])
> print(L + L, A + A)
> print(L * 2, A * 2)
>
> x = np.array([[1, 2], [3, 4]])
> y = np.array([[5, 6], [7, 8]])
> print(x * y)
> print(x @ y)
> print(np.sqrt(np.array([1.0, 4.0, 9.0])))
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> [1, 2, 3, 1, 2, 3] [2 4 6]
> [1, 2, 3, 1, 2, 3] [2 4 6]
> [[ 5 12]
>  [21 32]]
> [[19 22]
>  [43 50]]
> [1. 2. 3.]
> ```
> List 的 `+` 是串接、`* 2` 是重複（[[#1.3 加入資料：append、輸入、串接與初始化|1.3]]）；ndarray 的 `+`、`*` 是逐元素加、乘。`x * y` 逐元素相乘（1·5、2·6、3·7、4·8），`x @ y` 才是矩陣乘法（第一格 1·5 + 2·7 = 19）。`x.dot(y)` 與 `x @ y` 相同。

> [!example] cs231n 範例：sum 指定 axis，轉置 .T
> ```python
> import numpy as np
>
> x = np.array([[1, 2], [3, 4]])
> print(np.sum(x))
> print(np.sum(x, axis=0))
> print(np.sum(x, axis=1))
> print(x.T)
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> 10
> [4 6]
> [3 7]
> [[1 3]
>  [2 4]]
> ```
> `axis=0` 沿著列的方向加（每一欄的和），`axis=1` 沿著欄的方向加（每一列的和）。用 nested list 寫同樣的事（Claude 執行，結果相同）：全部加總是 [[#2.3 走訪二維資料|2.3]] 的兩層迴圈；每列的和是 `[sum(row) for row in a]` → `[3, 7]`；每欄的和是 `[a[0][j] + a[1][j] for j in range(2)]` → `[4, 6]`。

### 5.4 Broadcasting

cs231n 的 Broadcasting 小節：形狀不同的陣列也能做逐元素運算，NumPy 會把較小的那個**沿著缺少的維度重複使用**。規則簡化成一句：從最後一維往前比，每一維的長度要相等，或其中一邊是 1。

> [!example] cs231n 範例：把一個向量加到每一列，或加到每一欄
> ```python
> import numpy as np
>
> x = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12]])
> v = np.array([1, 0, 1])
> print(x + v)
> print(x * 2)
>
> m = np.array([[1, 2, 3], [4, 5, 6]])
> w = np.array([10, 20])
> print(m + w.reshape(2, 1))
> print(m + w)
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> [[ 2  2  4]
>  [ 5  5  7]
>  [ 8  8 10]
>  [11 11 13]]
> [[ 2  4  6]
>  [ 8 10 12]
>  [14 16 18]
>  [20 22 24]]
> [[11 12 13]
>  [24 25 26]]
> ValueError: operands could not be broadcast together with shapes (2,3) (2,)
> ```
> x 是 (4, 3)、v 是 (3,)：最後一維都是 3，v 被重複用在每一列。`x * 2` 是純量乘每一格。要把 w（2 個數）加到每一**欄**，得先 `reshape(2, 1)` 變成 (2, 1)；直接 `m + w` 時 (2, 3) 和 (2,) 的最後一維 3 ≠ 2，報錯。

> [!example] Claude 範例：用 broadcasting 重做 2.5 的乘法表與三角形
> ```python
> import numpy as np
>
> i = np.arange(5).reshape(5, 1)
> j = np.arange(6)
> table = i * j
> print(table)
> L = [[i * j for j in range(6)] for i in range(5)]
> print(table.tolist() == L)
>
> n = 4
> i = np.arange(n).reshape(n, 1)
> j = np.arange(n)
> print(np.where(i > j, 2, np.where(i == j, 1, 0)))
> ```

> [!solution]- 輸出（Claude 執行）
> ```text
> [[ 0  0  0  0  0  0]
>  [ 0  1  2  3  4  5]
>  [ 0  2  4  6  8 10]
>  [ 0  3  6  9 12 15]
>  [ 0  4  8 12 16 20]]
> True
> [[1 0 0 0]
>  [2 1 0 0]
>  [2 2 1 0]
>  [2 2 2 1]]
> ```
> (5, 1) 的 i 乘 (6,) 的 j，broadcast 成 (5, 6)：每一格都是 $i \times j$，和 [[#2.5 用 i、j 決定每一格|2.5]] 巢狀推導式的乘法表完全相同（`tolist()` 轉回 nested list 比較，`True`）。三角形圖樣也一樣：`i > j`、`i == j` 先變成 (4, 4) 的布林陣列，`np.where(條件, 是, 否)` 逐格選值，等於 2.5 的 if／elif。這是 cs231n 說的 outer product 用法：**兩層迴圈的工作，交給形狀去做。**

## W11–13 課後自我檢查與複習練習

課後自我檢查：我能解釋，而不只是執行成功嗎？每看到一種寫法，先問：**它保留了哪些資訊？改的是物件還是名稱？結果是新的，還是原地修改？**

| 看到這種寫法… | 我應該能回答… |
| --- | --- |
| `a[i]`、`a[-1]`、`len(a)` | 第幾個元素？最後一個索引和長度差多少？ |
| `a.append(x)`、`a + b`、`a.pop()` | 原地修改還是建立新 List？回傳什麼？ |
| `[int(s) for s in line.split()]` | split 之後是什麼型態？每一步產生什麼？ |
| `A[1:4]`、`A[::-1]`、`B[::-2] = [...]` | 哪些索引被選到？右邊需要幾個值？ |
| `b = a`、`b = a.copy()` | a、b 是同一個物件嗎？內層呢？ |
| `[[0] * m] * n` | 各列是獨立的嗎？ |
| `'Campus' in record` | in 測的是 key 還是 value？ |
| `len(set(routes))` | 回答的是筆數，還是種類數？ |
| `groups[route] = record` | 同一個 key 第二次出現會怎樣？ |

> [!question] 練習
> 1. `primes = [2, 3, 5, 7, 11, 13]`。`primes[-6]`、`primes[6]` 各得到什麼？
> 2. `a = [1, 2, 3]`、`a = a.append(4)`，`print(a)` 印什麼？
> 3. `'1 2 3'.split()` 之後直接 `sum(...)` 會怎樣？如何修正？
> 4. `A = [1, 2, 3, 4, 5, 6, 7]`，`A[5:1:-2]` 是什麼？
> 5. `a = [[0] * 2] * 3`、`a[1][0] = 5`，`print(a)` 印什麼？
> 6. `a = [{'m': 1}]`、`b = a.copy()`、`b[0]['m'] = 9`、`b.append({'m': 2})`，之後 `a` 是什麼？
> 7. `record = {'route': 'Campus'}`，`'Campus' in record` 和 `record.get('km', 0)` 各是什麼？
> 8. `A = {1, 2, 3}`、`B = {2, 3, 4}`，`sorted(A - B)`、`sorted(B - A)`、`sorted(A ^ B)` 各是什麼？
> 9. 為什麼 `set(routes)` 不能用來存出勤紀錄？
> 10. `group_by_route` 若把 `groups[route].append(record.copy())` 寫成 `groups[route] = [record.copy()]`，Campus 會剩幾筆？
> 11. （選讀）`np.array([1, 2]) * 2` 和 `[1, 2] * 2` 各是什麼？

> [!solution]- 解答與理由（Claude 執行驗證）
> 1. `primes[-6]` 是 2（負索引最遠到 −len）；`primes[6]` 是 `IndexError: list index out of range`。
> 2. `None`：append 原地加入 4，但回傳 None，又被指派回 a。
> 3. `TypeError: unsupported operand type(s) for +: 'int' and 'str'`；split 的結果是字串，要寫 `sum(int(s) for s in '1 2 3'.split())`，得 6。
> 4. `[6, 4]`：從索引 5 開始，每次 −2，到 1（不含）前停：索引 5、3。
> 5. `[[5, 0], [5, 0], [5, 0]]`：三列是同一個 List。
> 6. `[{'m': 9}]`：淺複製，內層 dict 共用所以 m 變成 9；但外層 List 是獨立的，b 的 append 不影響 a 的長度。
> 7. `False`（in 測 key）；`0`（沒有 km 這個 key，用預設值）。
> 8. `[1]`、`[4]`、`[1, 4]`：差集有方向性；對稱差集是「只在其中一邊」。
> 9. Set 會把同名的出勤合成一個元素，筆數變少，而且沒有順序；Set 只適合回答「有幾種路線」。
> 10. 1 筆（只剩最後的 15）：每次都用新 List 覆蓋舊的，和直接 `groups[route] = record` 一樣是覆寫。
> 11. `[2 4]`（逐元素乘）與 `[1, 2, 1, 2]`（重複序列）。

> [!tip] Claude 補充：本章出現的錯誤類型
> | 錯誤 | 本章的例子 |
> | --- | --- |
> | `IndexError` | `primes[6]`；`values[3] = 25`（不能靠指定擴充）；`len(a[0])` 走訪不等長的列；空 List `pop()` |
> | `TypeError` | `word[0] = 'r'`（字串不可變）；`sum(['4', '5', '6'])`；`' '.join([1, 2, 3])`；`{2, 3}[0]`；`trip[2] = 50`（tuple 不可變）；List 放進 Set 或當 dict key（unhashable） |
> | `ValueError` | `A.index(9)`；擴展切片指定的長度不符；（選讀）不等長 nested list 轉 ndarray、broadcast 形狀不合 |
> | `KeyError` | `record['speed']`；`groups['Library']`；`routes.remove('Library')` |
> | `EOFError` | 輸入少於 n 行時繼續 `input()` |
>
> 沒有錯誤訊息、結果卻錯的 logic error 更要小心：`a = a.append(x)` 變成 None；`[[0] * m] * n` 共用列；`b = a` 以為複製；忘了 `.copy()` 讓查詢結果改到來源；`set(routes)` 把 3 筆縮成 2 筆；`groups[route] = record` 覆寫同 key 的舊資料；篩選條件把 `>=` 寫成 `>` 漏掉邊界。
