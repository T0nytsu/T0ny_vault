%% unit-summary v1.4 · W10 Functions 投影片（PROG1 Week 10 整理）、W11–13 List・Array・Set 投影片（PROG1 Week 11 12 13 整理）、W14 Python 類別與物件投影片（PROG1 Week 14 整理）、期末範例卷 Python_Review_20_Student.pdf · 2026-12-17 %%

> [!info] 範圍
> 期末考統整（新老師的卷子叫 **Midterm II**）。觀念部分照課本順序：[[PROG1 Week 10 整理|W10 Functions]]、[[PROG1 Week 11 12 13 整理|W11–13 List・Array・Set]]、[[PROG1 Week 14 整理|W14 Python 類別與物件]]。範例卷有考、但課本沒有的快速排序放在最後，標「課本未涵蓋」。Part 2 把範例卷 20 題分成 10 種題型，解答都摺疊：先自己寫，再展開。所有程式與輸出都用 Python 3 跑過。

# 考試風格

老師給的範例卷「Python／考前精選 20 題」（10 頁），註明**不會與正式考試完全相同**。

| 項目 | 範例卷 |
| --- | --- |
| 分級 | **CORE 基礎** 01–12（第 1–6 頁）、**EXTENSION 加強** 13–20（第 7–10 頁） |
| 題型 | 只有兩種：**Write the output**（9 題）、**Complete the code**（11 題）；沒有是非、問答，也不用寫完整程式 |
| 寫輸出 | 逐行寫實際輸出，連最外層的 `print` 也要寫；格式要精確：`[1, 2]`、`(5, 1)`、`True False True` |
| 填空 | 每格一行程式碼或一個運算式，附 Expected output。**填空須適用於同類輸入，不能寫死答案**：通常有第二個呼叫測邊界（結果是 `[]`、剛好等於門檻、明確傳 0） |
| 題目 | 5–15 行，一題一個陷阱；中文說明會點出要注意的地方（「注意哪一列最後仍由兩個外層串列共用」） |
| 再想一步 | 每頁底下一個：改輸入、移動一行、換預設值。正式考題很可能是這種變化題 |
| 語言 | 英文題目名稱＋中文說明，程式是 Python |

> 和期中考不同：舊老師的 Midterm Practice 是英文是非 T001–T100 與問答 Q001–Q040（[[PROG1 考前100題]]）；新老師只考追蹤程式與填空。

| 頁 | 主題 | 題 | 課本 |
| --- | --- | --- | --- |
| 1 | 淺複製與物件身分 | 01–02 | W11–13 2.2、2.6 |
| 2 | 篩選、轉換與編號 | 03–04 | W11–13 1.4、1.8 |
| 3 | 函式介面與預設值 | 05–06 | W10-03 |
| 4 | 實例屬性與狀態更新 | 07–08 | W14 1.5、4.2；W10-03 預設值 |
| 5 | 從紀錄取值到建立索引 | 09–10 | W11–13 2.7、2.8、4.4 |
| 6 | 分組、重複值與獨立串列 | 11–12 | W11–13 4.5、練習 3、練習 6 |
| 7 | 沿用方法與初始化 | 13–14 | W14 1.4、2.4、練習 C |
| 8 | 建構參數與方法呼叫 | 15–16 | W14 練習 C、6.1；W10-03 預設值 |
| 9 | 分割資料與遞迴返回 | 17–18 | W11–13 1.8；W10-08 |
| 10 | 快速排序的執行順序 | 19–20 | 未涵蓋（W14–15 Sort 影片）；W10-08 |

> 範例卷只考 W10 之後的內容；Set、Search、Stack & Queue、Linked List 沒有出現。

# W10 Functions

## 參數、預設值與回傳

課本：[[PROG1 Week 10 整理#W10-03 參數、回傳與常見呼叫錯誤|W10-03]]、[[PROG1 Week 10 整理#實作單元 03：參數、回傳與介面|實作單元 03]]、[[PROG1 Week 10 整理#W10-07 Global State、Return 與資料傳遞|W10-07]]

`def f(x, y=10)`
- 省略 y ⇒ 用預設值 10；有傳 ⇒ 用傳入值（**傳 0 也算有傳**）
- keyword argument：呼叫時用名稱指定，`f(3, y=7)`、`use(k=2)`
- 沒有預設值的參數不能排在有預設值的後面
- 沒有 return ⇒ 回傳 `None`
- `return a, b` 回傳 tuple；`x, y = f()` 拆開

| 程式 | 結果 | 要記住的事 |
| --- | --- | --- |
| `keep(1)`，`def keep(x, low=3)` | `low` 是 3 | 省略才用預設值 |
| `keep(1, 0)` | `low` 是 0 | 明確傳 0，不會換成預設值 |
| `def f(x, y=10, z):` | `SyntaxError` | 定義時就錯，一行都不跑 |
| `f(3)`，`def f(x, z, y=10)` | `TypeError: f() missing 1 required positional argument: 'z'` | 必要參數不能省，就算本體沒用到 |
| 定義前呼叫 `f(3)` | `NameError` | 跑到那一行才錯 |
| `print(f(3))`，f 沒有 return | `None` | |
| `print(two())`，`return 5, 1` | `(5, 1)` | 回傳兩個值是 tuple，印出有括號 |
| `def add(x, acc=[])`，`print(add(1), add(2))` | `[1, 2] [1, 2]` | 預設的 list 只建一次，每次呼叫共用；改寫成 `acc=None`（Claude 補充） |

## Scope

課本：[[PROG1 Week 10 整理#W10-05 Variable Scope 與 Call Stack|W10-05]]、[[PROG1 Week 10 整理#W10-06 UnboundLocalError 與作用域陷阱|W10-06]]

- 函式內被賦值的名稱是 local，不會改到外面的同名變數
- 參數也是 local：`n += 2` 只改這次呼叫的 n
- 函式裡有對 a 賦值，又在賦值前讀 a ⇒ `UnboundLocalError`
- `global a` 才會改綁全域的 a；用 return 交回結果比較好測試
- 傳 list 進函式：`xs.append(9)` 改到呼叫者的 list（同一個物件）；`xs = [0]` 只改 local 名稱（Claude 補充，原理同 2.2）

> [!example] 範例：傳 list 進函式
> ```python
> def f(xs):
>     xs.append(9)
>     xs = [0]
>     return xs
> a = [1]
> print(f(a), a)
> ```

> [!solution]- 輸出
> ```text
> [0] [1, 9]
> ```
> `append` 改的是 a 指向的那個 list；`xs = [0]` 之後 xs 改指新的 list，a 不受影響。

## Recursion

課本：[[PROG1 Week 10 整理#W10-08 Recursion、Loop 與執行成本|W10-08]]

- Base case（停下來）＋每次呼叫更接近 base case；少一個 ⇒ `RecursionError`
- 每一層呼叫有自己的局部變數；內層回傳之後，外層才繼續往下跑
- **print 在遞迴呼叫之前：往下走時印，外層先印；print 在遞迴呼叫之後：往回走時印，內層先印**

> [!example] 範例：往下印與往回印
> ```python
> def total(a):
>     if len(a) == 0:
>         return 0
>     print("in", a[0])
>     s = total(a[1:])
>     print("back", s)
>     return a[0] + s
> print("sum", total([1, 2, 3]))
> ```

> [!solution]- 輸出
> ```text
> in 1
> in 2
> in 3
> back 0
> back 3
> back 5
> sum 6
> ```
> ```text
> total([1,2,3])  印 in 1 ─> total([2,3])  印 in 2 ─> total([3])  印 in 3 ─> total([]) 回傳 0
>                                                               印 back 0，回傳 3
>                                        印 back 3，回傳 5
>                 印 back 5，回傳 6
> ```

# W11–13 List・Array・Set

## 走訪與 enumerate

課本：[[PROG1 Week 11 12 13 整理#1.4 走訪 List：for、Iterable 與 enumerate|1.4]]

- `for elem in a`：elem 是值；`elem = ...` 不會改到 list，要改寫 `a[i] = ...`
- `enumerate(a)` 每一輪給 `(i, elem)`，i 從 0 開始；從 1 編號寫 `i + 1` 或 `enumerate(a, start=1)`（cs231n 補充）
- **編號跟著傳給 enumerate 的那個 list**：先 enumerate 再 if ⇒ 保留原位置；先篩選再 enumerate ⇒ 重新編號

> [!example] 範例：先編號 vs. 先篩選
> ```python
> xs = [7, 1, 9]
> for i, x in enumerate(xs):
>     if x > 5:
>         print(i + 1, x)
> ys = [x for x in xs if x > 5]
> for i, x in enumerate(ys, start=1):
>     print(i, x)
> ```

> [!solution]- 輸出
> ```text
> 1 7
> 3 9
> 1 7
> 2 9
> ```

## List comprehension

課本：[[PROG1 Week 11 12 13 整理#1.6 List comprehension|1.6]]、[[PROG1 Week 11 12 13 整理#1.8 推導式的更多用法|1.8]]

`[expr for x in iterable if cond]`
- **先用 if 篩選，再對留下的元素算 expr**；順序保留、重複保留，建立新的 list
- 讀法：「對每個 x，如果 cond，放進 expr」：`[x * 10 for x in [3, -2, 5, -4] if x > 0]` ⇒ `[30, 50]`
- 一維 `[0] * n` 可以；二維要 `[[0] * m for i in range(n)]`，`[[0] * m] * n` 各列是同一個 list（[[PROG1 Week 11 12 13 整理#練習 3：二維 List 的共享參照|練習 3]]）

> Python 的 `%` 結果和除數同號：`-5 % 2` 是 `1`、`-4 % 2` 是 `0`，所以 `x % 2 == 1` 對負奇數也成立；`x % 2 == -1` 永遠不成立。`-7 // 2` 是 `-4`（往下取整）

## Slice 與查詢

課本：[[PROG1 Week 11 12 13 整理#1.9 Slice：切出一段|1.9]]、[[PROG1 Week 11 12 13 整理#1.10 常用查詢：in、min、max、index、count|1.10]]

- `A[start:stop:step]`：start 包含、stop 不包含；切片建立**新的 list**
- `a[1:]` 去掉第一個；`[4][1:]` 與 `[][1:]` 都是 `[]`，不會報錯；`a[-1]` 最後一個
- `in` 回傳布林值、`index` 第一個出現的位置、`count` 次數

## Mutable 與 Immutable

課本：[[PROG1 Week 11 12 13 整理#2.2 名稱指向物件：Mutable 與 Immutable|2.2]]

| 這一行 | 做了什麼 | 共用同一物件的名稱看得到嗎 |
| --- | --- | --- |
| `b[0] = 99`、`b.append(15)`、`b[0][1] = 7`、`b += [5]` | 改物件（mutation） | 看得到 |
| `b = 99`、`b = [99, 8, 9]`、`b = b + [5]` | 名稱改指向別的物件（rebinding） | 看不到 |

> - `is`：是不是同一個物件；`==`：內容是否相等
> - list 的 `b += [5]` 是原地修改，`b = b + [5]` 是建立新 list：兩者不一樣
> - int、str、tuple 不可變：只能讓名稱改指向別的物件

## Alias 與淺複製

課本：[[PROG1 Week 11 12 13 整理#2.6 Alias 與淺複製|2.6]]

- `b = a`：alias，同一個 list
- `b = a.copy()`、`a[:]`、`list(a)`：**新的外層，共用的內層**
- 換掉一整列（`n[0] = n[0] + [5]`）只改 n 的外層那一格；改列裡的東西（`n[1][0] += 6`、`n[0].append(5)`、`n[0] += [5]`）兩邊都看得到
- 連內層一起複製：`copy.deepcopy(a)`（課本沒教）

| | `b = a` | `b = a.copy()` |
| --- | --- | --- |
| `a is b` | `True` | `False` |
| `a[0] is b[0]` | `True` | `True` |
| 外層 | 共用 | 獨立 |
| 內層 | 共用 | 共用 |

```text
m ─> [ ●, ● ]      n = m.copy() 之後：外層兩個，列只有兩個
n ─> [ ●, ● ]      m[0]、n[0] ─> 同一個第 0 列
                   m[1]、n[1] ─> 同一個第 1 列
```

## Dictionary 與 Tuple

課本：[[PROG1 Week 11 12 13 整理#2.7 Dictionary 與 Tuple：具名欄位|2.7]]

- `d[k] = v`：k 已存在 ⇒ **覆寫**；不存在 ⇒ 新增
- `k in d` 測 key，不是 value
- 讀不存在的 key：`d[k]` ⇒ `KeyError`；`d.get(k, 預設值)` 不報錯
- `for k, v in d.items()`；走訪順序是放入的順序
- tuple 不能修改；`route, km, mins = trip` 拆開；`(45,)` 才是 tuple

## List of Dicts

課本：[[PROG1 Week 11 12 13 整理#2.8 List of Dicts：一串具名紀錄|2.8]]

- `records[1]` 是 dict，`records[1]["route"]` 才是欄位值
- 外層 list 管筆數與順序，內層 dict 管欄位名稱

## Set

課本：[[PROG1 Week 11 12 13 整理#3 Set：唯一性與集合運算|3]]

- 不重複、沒有順序：要固定輸出順序先 `sorted()`
- `|` 聯集、`&` 交集、`-` 差集、`^` 對稱差集：`{1, 2, 3}` 與 `{2, 3, 4}` ⇒ `[1, 2, 3, 4]`、`[2, 3]`、`[1]`、`[1, 4]`（sorted 後）
- `remove` 不存在的元素 ⇒ `KeyError`；`discard` 不報錯
- 要保留筆數、順序、重複 ⇒ list；只問有哪些不同的值 ⇒ set

## 篩選與分組

課本：[[PROG1 Week 11 12 13 整理#4.3 失敗示範：以 route 為 key 會丟資料|4.3]]、[[PROG1 Week 11 12 13 整理#4.4 第 3 步：filter_duration|4.4]]、[[PROG1 Week 11 12 13 整理#4.5 第 4 步：group_by_route|4.5]]、[[PROG1 Week 11 12 13 整理#練習 6：分組避免覆寫|練習 6]]

篩選：回傳新 list；邊界要包含就用 `>=`；`record.copy()` 避免改到來源；空輸入 ⇒ `[]`

```python
def filter_duration(records, minimum):
    selected = []
    for record in records:
        if record['minutes'] >= minimum:
            selected.append(record.copy())
    return selected
```

分組：一個 key 對應一個 list

```python
groups = {}
for record in records:
    route = record['route']
    if route not in groups:
        groups[route] = []
    groups[route].append(record.copy())
```

> - `[]` 在 if **裡面**：新 key 才建 list
> - `append` 在 if **外面**：每一筆都要加；同一個 key 再出現時，前面的資料還在

| 錯誤寫法 | 結果 | 原因 |
| --- | --- | --- |
| `groups[route] = record` | 同 key 只剩最後一筆 | dict 同 key 覆寫（4.3） |
| 每次都寫 `groups[route] = [record]` | 同 key 只剩最後一筆 | 每次建新 list，舊的丟掉 |
| `append` 寫進 if 裡 | 每個 key 只有第一筆 | 第二次以後不會 append |
| 所有 key 指向同一個 list（`g[k] = empty`、`dict.fromkeys(keys, [])`） | 每組內容都一樣，`g["L"] is g["R"]` 是 `True` | 每個 key 要在迴圈裡各建一個 `[]`（Claude 補充） |

# W14 Python 類別與物件

## 類別、實例與 self

課本：[[PROG1 Week 14 整理#1.2 定義類別與建立實例|1.2]]、[[PROG1 Week 14 整理#1.3 呼叫方法：誰的速度改變|1.3]]、[[PROG1 Week 14 整理#1.5 初始化：Patient 建立時做了哪些事|1.5]]、[[PROG1 Week 14 整理#1.6 同一份 class 建立兩個病患|1.6]]

- 資料 → 屬性（`self.speed`），動作 → 方法（`def set_speed(self, value)`）
- 執行 class 區塊建立類別；呼叫 `Car()` 才得到實例。`a = Car` 讓 a 指向類別本身，`a = Car()` 才是一台新的車
- `a.set_speed(40)`：點號左邊的 a 就是 self，value 是 40（等於 `Car.set_speed(a, 40)`）
- **`__init__` 初始化剛建立的實例**：`Patient("Joey", 10)` ⇒ self 是新實例、name 是 `"Joey"`、age 是 10，再把實例交給 p
- 每呼叫一次 `Patient(...)` 就多一個實例；**is 檢查兩個運算式是否指向同一個物件**
- 屬性要等寫入它的方法執行過才存在，之前讀 ⇒ `AttributeError`

| 程式 | 結果 | 要記住的事 |
| --- | --- | --- |
| `def set_speed(value):`（忘了 self），呼叫 `a.set_speed(40)` | `TypeError: Car.set_speed() takes 1 positional argument but 2 were given` | 多出來的那個就是 a |
| `Patient("Joey")` | `TypeError: Patient.__init__() missing 1 required positional argument: 'age'` | 參數規則和函式一樣，也能用 keyword argument |
| `__init__` 拼成 `__int__` | 建立時 `TypeError: Patient() takes no arguments` | 前後各兩個底線 |
| 兩次 `Patient("Joey", 10)` | `a is c`、`a == c` 都是 `False` | 資料一樣，仍是兩個物件 |

## 名稱、實例與共用

課本：[[PROG1 Week 14 整理#2.1 b = a：兩個名稱指向同一個病患|2.1]]、[[PROG1 Week 14 整理#2.2 重新綁定：改 b 的指向|2.2]]、[[PROG1 Week 14 整理#2.3 類別屬性：兩台車共用同一份紀錄|2.3]]、[[PROG1 Week 14 整理#2.4 實例屬性：每台車有自己的紀錄|2.4]]

- `b = a`：兩個名稱指向同一物件（aliasing）；`b.age = 11` 寫入物件屬性，a 也讀到 11
- `b = Patient("Mei", 20)`：b 改指另一個物件，之後 `b.age = ...` 和 a 無關
- **`b = …` 綁定名稱，`b.age = …` 寫入物件屬性**：和型態無關，同 W11–13 2.2

| | 類別屬性 | 實例屬性 |
| --- | --- | --- |
| 寫在哪裡 | class 裡、方法外面：`records = []` | 方法裡透過 self：`self.records = []` |
| 有幾份 | 整個類別一份，所有實例共用 | 每個實例各一份 |
| 什麼時候建立 | 執行 class 區塊時，一次 | 每次 `Car()` 進入 `__init__` |

> - 讀 `a.records`：先找 a 自己的屬性，找不到才找類別
> - `a.records.append(x)`：改的是類別那一份，所有實例都看到
> - `a.wheels = 6`、`a.records = [...]`：在 a 身上新增自己的屬性，蓋住類別那份；b 和類別不變
> - `Car.wheels = 3`：改類別那份，沒有自己 wheels 的實例跟著變
> - **`a is b` 和 `a.records is b.records` 問的是兩個不同層次**

## 繼承與 super

課本：[[PROG1 Week 14 整理#1.4 繼承：子類別沿用父類別的方法|1.4]]、[[PROG1 Week 14 整理#練習 C：Square 沿用 Rectangle 的 area|練習 C]]、[[PROG1 Week 14 整理#6.1 員工與主管：用 super 共享基本資料|6.1]]

- `class Car(BasicCar):` 括號裡是父類別；**子類別可以沿用父類別定義的行為**
- 找方法：從子類別往父類別找（`LuxuryCar` → `Car` → `BasicCar`）；子類別自己定義同名方法 ⇒ 覆寫（override）
- 類別屬性也這樣找：物件 → 子類別 → 父類別
- `super().__init__(side, side)` 呼叫父類別的 `__init__`，屬性寫在這個子類別實例上；**方法定義在父類別，self 仍是呼叫它的子類別物件**
- 子類別多的資料自己存：`super().__init__(name, emp_id)` 之後 `self.bonus = bonus`
- 子類別不寫 `__init__` ⇒ 沿用父類別的，要給父類別要的參數

| 程式 | 結果 | 要記住的事 |
| --- | --- | --- |
| `super().__init__(side)`（少一個） | `TypeError: Rectangle.__init__() missing 1 required positional argument: 'height'` | 建立物件時就錯，還沒走到 area() |
| 子類別的 `__init__` 只寫 `self.side = side` | `area()` 時 `AttributeError: 'Square' object has no attribute 'width'` | 父類別的屬性沒有建立 |
| `super().__init__(self, side, side)` | `TypeError: Rectangle.__init__() takes 3 positional arguments but 4 were given` | `super()` 已經帶著 self |
| `Rectangle.__init__(self, side, side)` | 可以 | 用類別名稱呼叫時才要自己傳 self（Claude 補充） |
| 在子類別裡寫 `Cursor.stride = 2` | 父類別也變成 2 | 改的是父類別那份 |
| 用 `Point(3, 3)` 測試 | 看不出 x、y 寫反 | 檢查時用不相等的參數 |

## 方法與作用域

課本：[[PROG1 Week 14 整理#4.1 三個問題檢查一個方法呼叫|4.1]]、[[PROG1 Week 14 整理#4.2 speed 與 self.speed|4.2]]、[[PROG1 Week 14 整理#4.3 UnboundLocalError：函式內的 total 讀不到|4.3]]

- 一個方法呼叫問三件事：誰收到呼叫（self 是誰）？在哪裡找到方法（自己或父類別）？對外發生什麼事（回傳值，或改狀態、隱含回傳 None）？
- 方法裡的 `speed` 是區域參數，`self.speed` 是實例屬性：**同一個拼字可以出現在不同位置，讀有點號的名稱時要先找物件**
- 函式裡 `total = total + 1` ⇒ `UnboundLocalError`；修法：參數＋return，或 `global total`
- `self.km += step` 寫的是物件屬性，沒有這個錯誤；寫成 `km += step` 就有
- 追蹤法：一步一列，欄位是每個物件的屬性，加上方法裡的區域變數與外面的變數

> [!example] 範例：speed 與 self.speed
> ```python
> speed = 100
>
> class Car:
>     def set_speed(self, speed):
>         self.speed = speed
>         speed = 0
>         print(speed, self.speed)
>
> car = Car()
> car.set_speed(40)
> print(speed, car.speed)
> ```

> [!solution]- 輸出
> ```text
> 0 40
> 100 40
> ```
> 模組層的 speed 一直是 100；參數 speed 40 → 0，呼叫結束就不見；`car.speed` 是 40，呼叫結束後還在。

## Module 與 assert

課本：[[PROG1 Week 14 整理#4.4 Module：把函式放進另一個檔案|4.4]]、[[PROG1 Week 14 整理#5.2 怎麼知道車程計算是對的|5.2]]、[[PROG1 Week 14 整理#5.3 assert：檢查結果與型別|5.3]]

- `from travel_math import distance_km`；`if __name__ == "__main__":` 底下的程式只在直接執行那個檔案時跑，被 import 時不跑
- `assert 條件`：不成立 ⇒ `AssertionError`；**`12 == 12.0` 為 True，回傳型別需要獨立檢查**（`type(actual) is float`）
- 測四種情況：正常、邊界（0 分鐘）、輸入錯誤（`ValueError`）、型別錯誤（`TypeError`）

# 課本未涵蓋：分割與快速排序

> [!warning] 來源
> 範例卷第 9–10 頁；W14–15 的 Sort 影片可能有，但 vault 裡沒有。這一節是 Claude 依範例卷的程式整理的。

- 三向分割：以基準 p 分成 `< p`、`== p`、`> p` 三個 list，用推導式；保留原順序與重複值
- 基準是**元素** `a[i]`，不是索引 i
- 只放一個 `[p]`、沒有 `== p` 那組 ⇒ 重複值會不見：`[4, 2, 6, 1, 4, 7]` 排成 `[1, 2, 4, 6, 7]`
- 快速排序：`sort(小) + 相等 + sort(大)`；降冪：`desc(big) + eq + desc(small)`
- Base case：長度 0 或 1 直接回傳（`len(a) <= 1` 和 `len(a) < 2` 一樣）
- 基準位置：`a[0]` 是第一個；`a[len(a) // 2]` 遇到偶數長度取**中間偏右**（長度 6 ⇒ 索引 3）

> print 的位置決定輸出順序
> - 分割後、遞迴前印：先印自己，再印整個先處理的那組，最後另一組
> - 兩次遞迴之後印：先印先處理的那組，再另一組，最後自己
> - 最後的排序結果和 print 在哪裡無關

# Part 2 題型

## 總覽

| # | 題型 | 怎麼認 | 做法 | 範例題 |
| --- | --- | --- | --- | --- |
| 1 | 物件身分與淺複製 | `copy()`、`b = a`、`is`、巢狀 list／dict | 畫名稱 → 物件的箭頭；每行判斷改物件還是改名稱 | 01、02 |
| 2 | 推導式篩選＋轉換 | `[__ for x in xs if __]` | if 放條件，前面放留下之後要變成的值 | 03、05、17 |
| 3 | enumerate 編號 | `enumerate`、`i + 1`、`101 + i` | 編號跟著被 enumerate 的那個 list | 04、05 |
| 4 | 預設參數 | `low=3`、`k=2`、`count=2`、`base=0` | 省略才用預設值；傳 0 是有傳 | 06、08、15、16 |
| 5 | 參數 vs. 屬性 | 方法參數和屬性同名、兩個物件交錯呼叫 | 一步一列記每個物件的屬性與局部變數 | 07、08 |
| 6 | 紀錄篩選 | list of dicts＋門檻 | `r["欄位"] >= cutoff`、`append(r["id"])` | 09 |
| 7 | 建索引與分組 | `g = {}`、`if __: g[t] = __`、`append` | 新 key 才建 `[]`，append 在 if 外；每個 key 各自的 list | 10、11、12 |
| 8 | 繼承 | `class B(A)`、`super().__init__`、class attribute | 子類別換算參數交給父類別；查找：物件 → 子類別 → 父類別 | 13、14、15、16 |
| 9 | 遞迴追蹤 | 函式呼叫自己，print 在遞迴前／後 | 畫呼叫樹：往下走印前面的 print，往回走印後面的 | 18 |
| 10 | 分割與快速排序 | lo／eq／hi、big／small、pivot | 先算基準與三組，再照呼叫順序印 | 17、19、20 |

> 先判斷：**Write the output** ⇒ 有 copy／is 畫物件圖，有 class 畫屬性表，有遞迴畫呼叫樹；**Complete the code** ⇒ 先讀第二個測試（`[]`、`base=0`、剛好等於門檻），填的答案要兩個都對，而且不能寫死數字

## 1 物件身分與淺複製

做法：每一行問「這行改的是物件，還是名稱？」改物件 ⇒ 所有指向它的名稱都看到；改名稱 ⇒ 只有那個名稱變。課本練習：[[PROG1 Week 11 12 13 整理#練習 3：二維 List 的共享參照|練習 3]]。

> [!warning] 陷阱
> - `n[0] = n[0] + [5]` 換掉整列（m 不變）；`n[0] += [5]` 改共用的列（m 也變）
> - `.copy()` 後 `append` 外層：另一邊長度不變
> - `is` 印 `True`／`False`，不是 1／0

> [!solution]- 範例題 01、02 解答
> **01**
> ```text
> [[1, 2], [9, 4]]
> [[1, 2, 5], [9, 4]]
> ```
> `n = m.copy()`：外層兩個、兩列共用。`n[0] = n[0] + [5]` 建新的 list 放進 n 的第 0 格，m 的第 0 列不變；`n[1][0] += 6` 改共用的第 1 列，兩邊都是 9。最後仍共用的是第 1 列。
>
> **02**
> ```text
> True False True
> 2 6 9 False
> ```
> b 是 a 的 alias，c 是淺複製。`b[0]["n"] *= 3` 改共用的 dict（a、c 都看到 6）。`c[0] = {"n": 9}` 只換 c 的第 0 格；`b.append(...)` 加在 a／b 那個 list，c 的長度仍是 2。

> [!question] 再想一步（第 1 頁）
> 畫出外層串列與內層物件的連線。替換整列與修改列內元素，各改變哪一條連線？

> [!solution]- 解答（Claude）
> 替換整列（`n[0] = ...`）改的是 **n 外層第 0 格**的箭頭，指到新的 list；m 的箭頭不動。修改列內元素（`n[1][0] += 6`）改的是**共用那一列裡面**第 0 格的箭頭（3 → 9），外層的箭頭都沒動，所以 m、n 都看到。換成 `n[0] += [5]`：m 也會變成 `[[1, 2, 5], [3, 4]]`。

## 2 推導式篩選＋轉換

做法：題目的「只保留…」寫在 if，「回傳／轉成…」寫在最前面。課本練習：[[PROG1 Week 11 12 13 整理#4.4 第 3 步：filter_duration|4.4]] 的推導式版。

> [!warning] 陷阱
> - 「嚴格小於」是 `<`；「至少」「達標」是 `>=`
> - 負奇數：`x % 2 == 1` 或 `x % 2 != 0` 都對；`x % 2 == -1` 一個都選不到
> - 分割的基準是 `a[i]`，寫成 `p = i` 會分錯

> [!solution]- 範例題 03、05（A、B）、17 解答
> **03**　(A) `-x`　(B) `x < 0 and x % 2 == 1`
> 第二個測試 `[1, 2]` → `[]`：正奇數不能被選到。
>
> **05**　(A) `x - base`　(B) `x != base`　(C) `enumerate(ds)`
> `report([5, 7, 4, 5])` 留下 7、4 → 2、-1；`report([2, 0], base=0)` 留下 2 → 2。編號 101 + i 跟著 ds（篩選後）重新開始。
>
> **17**　(A) `a[i]`　(B) `x < p`　(C) `x == p`　(D) `x > p`
> `a[3]` 是 6；兩個 6 都留在相等那組，其他保持原順序。

## 3 enumerate 編號

做法：先找出 enumerate 的對象：原 list ⇒ 原位置；篩選後的 list ⇒ 重新從 0 數。

> [!solution]- 範例題 04 解答
> ```text
> 2 8
> 4 6
> 1 8
> 2 6
> ```
> 第一段先編號：8、6 在 xs 的索引 1、3，印 i + 1。第二段先篩選：ys 是 `[8, 6]`，重新編號 1、2。

> [!question] 再想一步（第 2 頁）
> 把不符合條件的數插在最前面。哪些編號會變？哪些會保持不變？

> [!solution]- 解答（Claude 執行）
> 例如 `xs = [-1, 0, 8, 1, 6]`：第一段變成 `3 8`、`5 6`（全部往後一號）；第二段仍是 `1 8`、`2 6`（篩選後才編號，不受影響）。

## 4 預設參數

做法：每個呼叫先寫出參數實際的值，再算。

> [!warning] 陷阱
> - `keep(1, 0)` 的 low 是 0，不是 3
> - 填空的參數要讓「省略」和「指定」都對：`a.use()` 扣 1、`b.use(k=2)` 扣 2 ⇒ 參數寫 `k=1`
> - 預設值是 list 會被共用（`def add(x, acc=[])`）

> [!solution]- 範例題 06 解答
> ```text
> 3 1
> 0 5
> ```
> `keep(1)`：1 < 3 ⇒ 3。`keep(1, 0)`：1 < 0 不成立 ⇒ 1。`keep(-2, 0)`：-2 < 0 ⇒ 0。`keep(5)`：5 < 3 不成立 ⇒ 5。

> [!question] 再想一步（第 3 頁）
> 把預設值改成 8，分別測試省略參數與明確傳入 0。

> [!solution]- 解答（Claude 執行）
> `low=8` 時同樣兩行印 `8 1`、`0 8`：省略的兩個呼叫跟著變成 8，明確傳 0 的兩個不受影響。

## 5 參數 vs. 屬性

做法：畫表，一步一列，欄位是每個物件的屬性＋方法裡的局部變數＋外面的變數。課本：[[PROG1 Week 14 整理#4.2 speed 與 self.speed|W14 4.2]]、[[PROG1 Week 14 整理#練習 B：里程表與 alias|練習 B]]。

> [!warning] 陷阱
> - 方法裡改參數 `n` 不會改到外面的 `n`，也不會改到 `self.n`
> - `self.n -= n` 用的是**已經改過**的局部 n

> [!solution]- 範例題 07、08 解答
> **07**
> ```text
> 5
> 3 7
> ```
> `b.move(3)`：局部 n 3 → 5；`self.n` 12 − 5 = 7；回傳 5。外面的 n 仍是 3。
>
> **08**　(A) `self.tag = tag`　(B) `self.lives = lives`　(C) `k=1`　(D) `self.lives -= k`

> [!question] 再想一步（第 4 頁）
> 交錯呼叫兩個物件的方法，每一步分別記下兩個物件的屬性值。

> [!solution]- 解答（Claude 執行，用 08 的程式）
> | 步驟 | `a.lives` | `b.lives` |
> | --- | --- | --- |
> | 建立 `Player("K")`、`Player("M", 5)` | 3 | 5 |
> | `a.use()` | 2 | 5 |
> | `b.use(k=2)` | 2 | 3 |
> | `a.use(0)` | 2 | 3 |

## 6 紀錄篩選

做法：`r["欄位"]` 取值，`append` 要的欄位；保留原順序與重複。

> [!warning] 陷阱
> - 「at the cutoff」包含門檻：寫 `>` 會漏掉剛好 6 的那筆，答案變 `['X']`
> - 第二個測試門檻 9 ⇒ 沒有人達標 ⇒ `[]`

> [!solution]- 範例題 09 解答
> (A) `r["score"] >= cutoff`　(B) `names.append(r["id"])`

## 7 建索引與分組

做法：固定三行：`if k not in g:`、`g[k] = []`、`g[k].append(值)`（最後一行和 if 對齊）。課本練習：[[PROG1 Week 11 12 13 整理#練習 6：分組避免覆寫|練習 6]]。

> [!warning] 陷阱
> - append 寫進 if 裡：每個 key 只剩第一筆（`"ABACA"` 的 A 變成 `[0]`）
> - 每次都 `g[k] = [i]`：只剩最後一筆（A 變成 `[4]`）
> - 獨立串列：每個 key 在迴圈裡各建一個 `[]`；`g["L"] is g["R"]` 要是 `False`

> [!solution]- 範例題 10、11、12 解答
> **10**　(A) `ch not in pos`　(B) `pos[ch] = []`　(C) `pos[ch].append(i)`
>
> **11**　(A) `r["team"]`　(B) `t not in g`　(C) `[]`　(D) `g[t].append(r["id"])`
> 未完成的 A-5 被 `if r["ok"]` 先擋掉；B 的兩次 3 都保留。
>
> **12**　(A) `g[key] = []`　(B) `g[key][0]`　(C) `g["L"] is g["R"]`
> `ends` 回傳兩個值，所以印 `(5, 1)`，有括號。

> [!question] 再想一步（第 5、6 頁）
> 同一個鍵隔幾筆再出現時，你能保留前面的資料嗎？加入一筆重複紀錄，再改動其中一組，檢查次數、順序和另一組的內容。

> [!solution]- 解答（Claude 執行）
> 能：每個 key 對應 list，append 只加在後面，A 在索引 0、2、4 都留著。12 再加一筆 `("R", 5)`、再 `g["L"].append(0)`：R 是 `[5, 1, 5]`（3 筆、5 出現 2 次、順序照加入），L 是 `[8, 0]`，R 不受影響，因為兩組是不同的 list。

## 8 繼承

做法：先寫出父類別每個參數的意義，再決定子類別要交什麼給 `super().__init__`。課本：[[PROG1 Week 14 整理#練習 C：Square 沿用 Rectangle 的 area|W14 練習 C]]、[[PROG1 Week 14 整理#6.1 員工與主管：用 super 共享基本資料|6.1]]，類別屬性見 [[PROG1 Week 14 整理#2.4 實例屬性：每台車有自己的紀錄|2.4]]。

> [!warning] 陷阱
> - 13 的 Expected output 有 `Cursor.stride`：用 `Cursor.stride = 2` 會印 `6 2`，所以要在 Fast 裡寫 `stride = 2`
> - 16 只交 `unit` 給父類別會印 `7 14`
> - `super().__init__` 不要再傳 self

> [!solution]- 範例題 13–16 解答
> **13**　(A) `stride = 2`　(B) `p.step()`
> step 沿用父類別的，`self.stride` 先在 Fast 找到 2：三次共 6。
>
> **14**　(A) `self.start = start`　(B) `self.stop = stop`　(C) `Interval`　(D) `super().__init__(c - r, c + r)`
>
> **15**
> ```text
> -2 2
> 5 1
> ```
> `Mirror(3)` 交給父類別 `(-3, 3)`；`a.shift()` 用預設 d = 1 ⇒ -2、2。`b.shift(2)` ⇒ 5、1。
>
> **16**　(A) `price`　(B) `self.price * count`　(C) `Product`　(D) `super().__init__(unit * size)`

> [!question] 再想一步（第 7、8 頁）
> 不看範例數字，先寫出父類別每個參數所代表的意義。改用不相等的兩個參數，檢查初始化後的屬性，再算方法的回傳值。

> [!solution]- 解答（Claude 執行）
> 14：start 是左端 `c - r`、stop 是右端 `c + r`，width = 2r。
> 15：`Mirror(4)` 是 x −4、y 4，`shift()` 後 −3、3；`Point(2, 7).shift(2)` 後 4、5（`Point(3, 3)` 看不出 x、y 寫反）。
> 16：`Pack(5, 4)` 的 price 是 20，`cost()` 20、`cost(count=3)` 60。

## 9 遞迴追蹤

做法：畫呼叫樹；print 在遞迴前的在往下走時印，在遞迴後的在往回走時印。base case 先判斷會不會印東西。

> [!solution]- 範例題 18 解答
> ```text
> in 4
> in 2
> back 0
> back 2
> sum 6
> ```
> `total([])` 直接回傳 0，不印。`total([2])` 印 back 0、回傳 2；`total([4, 2])` 印 back 2、回傳 6。

> [!question] 再想一步（第 9 頁）
> 將輸入換成空串列或單一元素，判斷會不會進入遞迴。

> [!solution]- 解答（Claude 執行）
> `total([])`：不進入遞迴，只印 `sum 0`。`total([5])`：進入一次（呼叫 `total([])`），印 `in 5`、`back 0`、`sum 5`。

## 10 分割與快速排序

做法：每一層寫出基準、三組；照呼叫順序（先 big 或先 left）一層一層往下。最後一行是最外層 print 的排序結果。

> [!warning] 陷阱
> - 等於基準的值全部在 eq，排序結果保留重複（兩個 4）
> - 偶數長度：`len(a) // 2` 取中間偏右，`[7, 3, 1, 4, 6, 4]` 的基準是 4
> - 19 是降冪：big 在前

> [!solution]- 範例題 19、20 解答
> **19**
> ```text
> 4 [6, 7] [2, 1]
> 6 [7] []
> 2 [] [1]
> [7, 6, 4, 4, 2, 1]
> ```
> ```text
> desc([4,2,6,1,4,7])   印 4 [6, 7] [2, 1]
> ├─ desc([6,7])        印 6 [7] []
> │  ├─ desc([7]) → [7]
> │  └─ desc([])  → []
> └─ desc([2,1])        印 2 [] [1]
>    ├─ desc([])  → []
>    └─ desc([1]) → [1]
> ```
>
> **20**
> ```text
> done 1 [] [3]
> done 6 [] [7]
> done 4 [1, 3] [6, 7]
> all [1, 3, 4, 4, 6, 7]
> ```
> ```text
> sort_part([7,3,1,4,6,4])   p = a[3] = 4，最後才印 done 4
> ├─ sort_part([3,1])        p = a[1] = 1，印 done 1 [] [3]
> └─ sort_part([7,6])        p = a[1] = 6，印 done 6 [] [7]
> ```

> [!question] 再想一步（第 10 頁）
> 把 print 移到兩次遞迴之前。哪些行的順序會變？最後的排序結果會變嗎？

> [!solution]- 解答（Claude 執行）
> 移到遞迴之前（這時 left、right 還沒算出來，改印 `print("start", p, a)`）：順序變成 4、1、6，先印自己再印兩邊；最後一行仍是 `all [1, 3, 4, 4, 6, 7]`。反過來，把 19 的 print 移到遞迴之後，順序變成 6、2、4。
