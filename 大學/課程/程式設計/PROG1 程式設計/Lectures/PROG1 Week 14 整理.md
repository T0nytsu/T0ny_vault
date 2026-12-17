---
course: [PROG1]
semester: "115-1"
tags: [programming, lecture, class-object]
source:
  - "Ch4_Class_and_Object.pdf（第四章 Python 類別與物件 Classes and objects 投影片，41 頁）"
created: 2026-12-17
up: "[[PROG1 Index]]"
format: "global 1.0"
---
l> [!info] Coverage
> W14：第四章「Python 類別與物件 Classes and objects」投影片 41 頁（封面：「從一台車開始，追蹤一個名稱究竟指向哪個物件。」），依投影片閱讀地圖的四個單元排列，最後是原題延伸與選做原題。每個單元把程式導讀頁、物件示意圖、淺藍觀念統整頁、淺黃應用頁，以及四頁一組的數學練習（填空・追蹤・故意錯誤・解答）放在一起。
>
> 標示方式：`[!tip] Claude 補充` 是 Claude 加的解釋，`[!warning] Claude 提醒` 是考試陷阱，標題有「Claude」的 `[!solution]` 是 Claude 跑程式得到的結果或解答（投影片的「請自行設計」與選做作業沒有附答案，答案都是 Claude 執行後寫的）。其餘內容都來自投影片；投影片上另外加的標註（第 4 頁的紅字與程式截圖、第 25、31 頁的黃色螢光、第 31–32 頁的程式截圖、第 34 頁的藍字）寫成「投影片標註」。投影片的紅字重點句在筆記裡用粗體。輸出一律收在 `[!solution]-` 裡：先預測，再展開。所有程式都用 Python 3.13 跑過。
>
> 頁碼：「對應投影片」寫的是 PDF 頁碼。投影片右下角印的頁碼是「xx / 42」：第 32 頁是插入的截圖頁，沒有印頁碼，所以第 33–37 頁印的頁碼比 PDF 少 1；印的第 37、39 頁不在這份 PDF 裡，PDF 第 38–41 頁印的是 38、40、41、42。
> 上一個：[[PROG1 Week 11 12 13 整理]]

## W14：Python 類別與物件

對應投影片：W14｜1–2。

> [!abstract] 這一章要解決哪些問題？
> Follow a car from its definition to a tested calculation：從一台車開始，追蹤一個名稱究竟指向哪個物件。

本章閱讀地圖：

| 01 設計一個類別 | 02 追蹤名稱與物件 | 03 動手寫與除錯 | 04 把程式接起來 |
| --- | --- | --- | --- |
| 用 Car 描述資料與動作，再從 Patient 讀懂 self。 | 分清同一個物件、不同實例，以及共用的內層資料。 | 寫出面積、里程更新和繼承方法，預測每次輸出。 | 用 module 與 scope 解釋呼叫，完成車程距離測試。 |

本章的頁面：

| 頁面 | 怎麼讀 |
| --- | --- |
| 程式導讀 | 左邊是程式；右欄是「閱讀提示」與實際輸出。 |
| 物件示意圖 | 名稱與物件各畫成方框，箭頭代表物件參照。 |
| 觀念統整（淺藍） | 把前面幾頁的程式歸納成三、四條規則。 |
| 應用（淺黃） | 把觀念放進車子的情境：共用的紀錄、拆成兩個責任、用 assert 檢查。 |
| 數學練習 A–C | 四頁一組：填空 → 追蹤 → 故意錯誤 → 解答。先寫下預測，再翻頁追蹤。 |

> [!tip] Claude 補充：這份投影片接在 W10、W11–13 後面
> - 名稱與物件：[[PROG1 Week 11 12 13 整理#2.2 名稱指向物件：Mutable 與 Immutable|W11–13 2.2]] 用 List 和整數講「改物件 vs. 改名稱」；這一章換成自己寫的 class：`b.age = 11` 是改物件，`b = a`、`b = 99` 是改名稱。
> - 作用域與 module：第 4 章的 `UnboundLocalError` 是 [[PROG1 Week 10 整理#W10-06 UnboundLocalError 與作用域陷阱|W10-06]]；`from … import …` 和 `if __name__ == "__main__":` 是 [[PROG1 Week 10 整理#W10 整合實作：行程紀錄程式|W10 整合實作]] 最後的 Module 一段；`raise`、`assert` 也在 W10 用過。
> - 期末考：新老師的範例卷有 class 題（參數 vs. 屬性、繼承），題型與解答見 [[PROG1 Final Summary#5 參數 vs. 屬性|Final Summary 5]]、[[PROG1 Final Summary#8 繼承|Final Summary 8]]。Final Summary 寫的時候把繼承標成「課本未涵蓋」；這份投影片的 [[#1.4 繼承：子類別沿用父類別的方法|1.4]]、[[#練習 C：Square 沿用 Rectangle 的 area|練習 C]]、[[#6.1 員工與主管：用 super 共享基本資料|6.1]] 就是課本的繼承。
>
> T0ny 把這份投影片標為 W14；[[PROG1 Index]] 的課程進度表寫的是 W10–W11 Class & Object、W14 Search & Sort。

## 1 類別與方法：設計一個類別

對應投影片：W14｜3–9。

從「一台車要記住什麼」開始：先定義類別，再建立實例、呼叫方法、沿用父類別，最後用 Patient 看初始化和兩個實例。

### 1.1 一台車要記住什麼

對應投影片：W14｜3。

**一台車要記住什麼？**（Choose the data and actions for a Car）

| | 名稱 | 說明 |
| --- | --- | --- |
| 資料 | `speed` | 用公里／小時表示目前車速。不同車可以有不同的值。 |
| 動作 | `set_speed(value)` | 收到新車速後，更新這一台車的 speed。 |
| 事件 | 車門被開啟 | 若題目要處理開門，可以設計對應的方法。Python 的 class 語法沒有專屬的 event 宣告。 |

> [!tip] Claude 補充：資料 → 屬性，動作 → 方法
> 在 Python 裡，「資料」寫成實例的**屬性**（attribute，`self.speed`），「動作」寫成類別裡的**方法**（method，`def set_speed(self, value)`）。「事件」沒有專屬語法，就是一個方法，事件發生時由程式呼叫它：
> ```python
> class Car:
>     def __init__(self):
>         self.door_open = False
>
>     def open_door(self):
>         self.door_open = True
>
> car = Car()
> print(car.door_open)
> car.open_door()
> print(car.door_open)
> ```
> ```text
> False
> True
> ```
> （Claude 執行）`__init__` 在 [[#1.5 初始化：Patient 建立時做了哪些事|1.5]]。

### 1.2 定義類別與建立實例

對應投影片：W14｜4。

**寫下 Car，何時才有一台車？**（Define the class, then create one instance）

> [!example] 範例：寫下 Car，何時才有一台車？
> ```python
> class Car:
>     pass
>
> print(isinstance(Car, type))
> a = Car()
> print(isinstance(a, Car))
> ```

> [!solution]- 輸出
> ```text
> True
> True
> ```
> 閱讀提示：執行 class 區塊時，Python 建立類別物件並命名為 Car。呼叫 `Car()` 才得到這個範例的車子實例。**pass 讓空白的類別定義也有合法的區塊。**

投影片標註：`print(isinstance(Car, type))` 上方有紅字「實體」；程式下方貼了一段程式，紅字分別標出 Class 和 Object 兩段：

> [!example] 投影片標註：a 指向類別本身，還是新建立的車？
> ```python
> a = Car       # a 指向類別本身
> print(a is Car)          # True
>
> a = Car()    # a 現在指向新建立的那台車
> print(a is Car)          # False
> print(isinstance(a, Car))  # True
> ```

> [!solution]- 輸出（Claude 執行，前面加上 `class Car: pass`）
> ```text
> True
> False
> True
> ```
> 有沒有括號差很多：`a = Car` 只讓 a 也指向**類別**（Class 那段）；`a = Car()` 才是呼叫類別、建立一台新的車（Object 那段）。

> [!tip] Claude 補充：類別本身也是物件
> 「實體」和投影片說的「實例」都是 instance 的中譯。`isinstance(Car, type)` 是 True：類別 Car 本身也是一個物件，它是 `type` 的實例；`Car()` 做出來的車才是 Car 的實例。
> ```python
> class Car:
>     pass
>
> a = Car()
> b = Car()
> print(type(a).__name__, type(Car).__name__)
> print(a is b, isinstance(b, Car))
> ```
> ```text
> Car type
> False True
> ```
> （Claude 執行）每呼叫一次 `Car()` 就多一台車：a、b 是兩個不同的實例。直接 `print(Car)` 印出 `<class '__main__.Car'>`，`print(Car())` 印出 `<__main__.Car object at 0x…>`（後面的位址每次執行都不同）。

### 1.3 呼叫方法：誰的速度改變

對應投影片：W14｜5。

**呼叫 set_speed 時，誰的速度改變？**（Find the receiver before tracing the assignment）

> [!example] 範例：呼叫 set_speed 時，誰的速度改變？
> ```python
> class Car:
>     def set_speed(self, value):
>         self.speed = value
>
> a = Car()
> a.set_speed(40)
> print(a.speed)
> ```

> [!solution]- 輸出
> ```text
> 40
> ```
> 閱讀提示：點號左邊是 a。進入方法時，self 指向 a 所指的車，value 取得 40。屬性寫入後，呼叫端仍可讀取。**self 是慣用的參數名稱。這裡的 self.speed 是實例屬性。**

> [!tip] Claude 補充：`a.set_speed(40)` 就是 `Car.set_speed(a, 40)`
> 點號左邊的物件會被自動當成第一個參數傳進去，所以定義時有兩個參數（self、value），呼叫時只寫一個。Claude 執行 `Car.set_speed(a, 40)`，`a.speed` 一樣是 40。屬性要等方法真的執行過才存在：另建 `b = Car()` 後直接 `print(b.speed)`，得到 `AttributeError: 'Car' object has no attribute 'speed'`。

> [!warning] Claude 提醒：定義方法時忘了寫 self
> ```python
> class Car:
>     def set_speed(value):
>         self.speed = value
>
> a = Car()
> a.set_speed(40)
> ```
> ```text
> TypeError: Car.set_speed() takes 1 positional argument but 2 were given
> ```
> （Claude 執行）呼叫時 Python 傳了 a 和 40 兩個值，定義卻只收一個。錯誤訊息說「給了 2 個」，多出來的那個就是 a 自己。

### 1.4 繼承：子類別沿用父類別的方法

對應投影片：W14｜6。

**子類別如何沿用車子的功能？**（Look up a method through the inheritance chain）

> [!example] 範例：子類別如何沿用車子的功能？
> ```python
> class BasicCar:
>     def wheels(self):
>         return 4
>
> class Car(BasicCar):
>     pass
>
> class LuxuryCar(Car):
>     pass
>
> print(LuxuryCar().wheels())
> ```

> [!solution]- 輸出
> ```text
> 4
> ```
> 閱讀提示：豪華車是一種車。Python 從 LuxuryCar 往父類別找 wheels，最後在 BasicCar 找到方法。**子類別可以沿用父類別定義的行為。**

> [!tip] Claude 補充：查找順序與覆寫
> `class Car(BasicCar):` 括號裡寫的是父類別。查找順序可以用 `__mro__` 看；子類別自己定義同名方法，就會**覆寫**（override）父類別的版本：
> ```python
> class BasicCar:
>     def wheels(self):
>         return 4
>
> class Car(BasicCar):
>     pass
>
> class LuxuryCar(Car):
>     pass
>
> class Truck(Car):
>     def wheels(self):
>         return 6
>
> print([c.__name__ for c in LuxuryCar.__mro__])
> print(isinstance(LuxuryCar(), BasicCar))
> print(Truck().wheels(), Car().wheels())
> ```
> ```text
> ['LuxuryCar', 'Car', 'BasicCar', 'object']
> True
> 6 4
> ```
> （Claude 執行）LuxuryCar 也是一種 BasicCar，`isinstance` 成立。Truck 自己有 wheels，查找在 Truck 就停下來；Car 沒有，往上找到 BasicCar 的 4。整條鏈都找不到，例如 `BasicCar().doors()`，就是 `AttributeError: 'BasicCar' object has no attribute 'doors'`。

### 1.5 初始化：Patient 建立時做了哪些事

對應投影片：W14｜7。

**Patient("Joey", 10) 做了哪些事？**（Match the arguments to the new instance）

> [!example] 範例：Patient("Joey", 10) 做了哪些事？
> ```python
> class Patient:
>     def __init__(self, name, age):
>         self.name = name
>         self.age = age
>
> p = Patient("Joey", 10)
> print(p.name, p.age)
> ```

> [!solution]- 輸出
> ```text
> Joey 10
> ```
> 閱讀提示：name、age 是這次呼叫的參數。寫入 self.name 和 self.age 後，資料留在 p 所指的物件上。**`__init__` 初始化剛建立的實例。**

> [!tip] Claude 補充：`Patient("Joey", 10)` 的三步
> 1. Python 建立一個新的 Patient 實例。
> 2. 呼叫 `__init__(新實例, "Joey", 10)`：self 是新實例，name 是 `"Joey"`，age 是 10。
> 3. 把這個實例交回，`p = …` 讓 p 指向它。
>
> 參數的規則和一般函式一樣（[[PROG1 Week 10 整理#W10-03 參數、回傳與常見呼叫錯誤|W10-03]]）：`Patient(age=20, name="Mei")` 可以；`Patient("Joey")` 少一個引數，得到 `TypeError: Patient.__init__() missing 1 required positional argument: 'age'`（Claude 執行）。

> [!warning] Claude 提醒：`__init__` 拼錯不會在定義時報錯
> 把 `__init__` 寫成 `__int__`，class 定義照樣成功；要到 `Patient("Joey", 10)` 才出錯：`TypeError: Patient() takes no arguments`（Claude 執行）。Python 找不到 `__init__`，只好用預設的、不收引數的初始化。前後各是**兩個**底線。

### 1.6 同一份 class 建立兩個病患

對應投影片：W14｜8–9。

**同一份 class 可以建立幾個病患？**（Construct two instances and inspect them separately）

> [!example] 範例：同一份 class 可以建立幾個病患？
> ```python
> class Patient:
>     def __init__(self, name, age):
>         self.name = name
>         self.age = age
>
> a = Patient("Joey", 10)
> b = Patient("Mei", 20)
> a.age = 11
> print(a.age, b.age)
> print(a is b)
> ```

> [!solution]- 輸出
> ```text
> 11 20
> False
> ```
> 閱讀提示：兩次呼叫 `Patient()` 各建立一個實例。修改 a.age 後，請分別讀 a.age 和 b.age。**is 檢查兩個運算式是否指向同一個物件。**

> [!tip] Claude 補充：資料一樣的兩個病患，仍是兩個物件
> Claude 執行 `a = Patient("Joey", 10)`、`c = Patient("Joey", 10)`：`a is c` 和 `a == c` 都是 `False`。自己寫的 class 沒有另外定義「相等」時，`==` 也是比「是不是同一個物件」；這和 List 不同（兩個內容相同的 List，`==` 是 True，見 [[PROG1 Week 11 12 13 整理#2.2 名稱指向物件：Mutable 與 Immutable|W11–13 2.2]]）。

> [!note] 觀念統整：從定義到呼叫，該追哪一行？
> Trace the expression before you trace the state。
>
> | 程式 | 做了什麼 | 說明 |
> | --- | --- | --- |
> | `class Car` | 建立類別 | 定義可被實例使用的方法。 |
> | `a = Car()` | 建立實例 | a 取得新實例的參照。若有 `__init__`，會初始化它。 |
> | `a.set_speed(40)` | 修改欄位 | 呼叫的方法收到 a 作為 self，再把 40 存進 self.speed。 |

## 2 名稱、實例與共用：追蹤名稱與物件

對應投影片：W14｜10–16。

先分清「同一個物件」和「不同實例」，再看兩台不同的車為什麼會共用內層的 list。

### 2.1 b = a：兩個名稱指向同一個病患

對應投影片：W14｜10–11。

**b = a 之後，有幾個病患？**（Read the assignment from right to left）

> [!example] 範例：b = a 之後，有幾個病患？
> ```python
> class Patient:
>     def __init__(self, name, age):
>         self.name = name
>         self.age = age
>
> a = Patient("Joey", 10)
> b = a
> b.age = 11
> print(a.age, b.age)
> print(a is b)
> ```

> [!solution]- 輸出
> ```text
> 11 11
> True
> ```
> 閱讀提示：先讀右側 a 指向的物件，再把名稱 b 綁到同一物件。兩個名稱都可以讀到更新後的年齡。**b = a 是賦值。兩個名稱指向同一物件，稱為 aliasing。**

**箭頭要畫在哪裡？**（Trace both names to the same Patient）投影片的物件示意圖：畫一個 Patient 方框，為 a 和 b 各畫一條指向它的箭頭。

```text
b = a

名稱        同一個物件
 a ──┐
     ├──>  ┌──────────┐
 b ──┘     │ Patient  │
           │ age = 11 │
           └──────────┘
```

讀圖：b.age = 11 改的是箭頭終點的欄位。此時執行 print(a.age) 也讀到 11。**箭頭代表物件參照。**

### 2.2 重新綁定：改 b 的指向

對應投影片：W14｜12。

**改 b 的指向，a 會跟著走嗎？**（Rebind a name and read both values again）

> [!example] 範例：改 b 的指向，a 會跟著走嗎？
> ```python
> a = 7
> b = a
> b = 99
> print(a, b)
> ```

> [!solution]- 輸出
> ```text
> 7 99
> ```
> 閱讀提示：b = 99 重新綁定名稱 b。整數 7 的值沒有被改寫，a 仍指向 7。**比較上頁寫法。b = … 綁定名稱，b.age = … 寫入物件屬性。**

> [!tip] Claude 補充：換成 Patient 也一樣
> 判斷規則和型態無關，只看這一行是 `b = …` 還是 `b.欄位 = …`：
> ```python
> class Patient:
>     def __init__(self, name, age):
>         self.name = name
>         self.age = age
>
> a = Patient("Joey", 10)
> b = a
> b = Patient("Mei", 20)
> b.age = 11
> print(a.age, b.age, a is b)
> ```
> ```text
> 10 11 False
> ```
> （Claude 執行）`b = Patient("Mei", 20)` 讓 b 改指另一個病患，之後的 `b.age = 11` 改的是 Mei，Joey 仍是 10。和 [[PROG1 Week 11 12 13 整理#2.2 名稱指向物件：Mutable 與 Immutable|W11–13 2.2]] 的 `b = [99, 8, 9]` 是同一件事。

### 2.3 類別屬性：兩台車共用同一份紀錄

對應投影片：W14｜13。

**兩台不同的車，怎麼看到同一筆紀錄？**（Predict what car B sees after car A adds a trip）

> [!example] 範例：兩台不同的車，怎麼看到同一筆紀錄？
> ```python
> class Car:
>     records = []
>
> a, b = Car(), Car()
> a.records.append("Campus")
> print(a is b, a.records is b.records)
> print(b.records)
> ```

> [!solution]- 輸出
> ```text
> False True
> ['Campus']
> ```
> 閱讀提示：這裡建立兩個 Car 實例。它們都從 Car 讀取類別屬性 records。append 會修改查找到的同一份 list。**a is b 和 a.records is b.records 問的是兩個不同層次。**

### 2.4 實例屬性：每台車有自己的紀錄

對應投影片：W14｜14–16。

**怎麼讓每台車有自己的紀錄？**（Move list creation into each initialization）

> [!example] 範例：怎麼讓每台車有自己的紀錄？
> ```python
> class Car:
>     def __init__(self):
>         self.records = []
>
> a, b = Car(), Car()
> a.records.append("Campus")
> print(a is b, a.records is b.records)
> print(b.records)
> ```

> [!solution]- 輸出
> ```text
> False False
> []
> ```
> 閱讀提示：每次呼叫 `Car()` 都進入 `__init__`，重新執行 [] 並把參照存入該車的 self.records。同樣的 append 只改到 a 的清單。**Observe both levels. 兩台車、兩份 list。**

**同一段 append，兩種箭頭畫法**（Compare the class attribute with two instance attributes）：

```text
由類別提供 records                         由各實例保存 records
查找同一個 Car.records                     每次初始化都建立一份 list

車 a ──┐                                   a.records ──> ['Campus']
       ├──> Car.records ──> ['Campus']
車 b ──┘                                   b.records ──> []
```

**左側只有一份 list。右側每台車都有獨立的 list。**

> [!tip] Claude 補充：類別屬性 vs. 實例屬性
> | | 類別屬性 | 實例屬性 |
> | --- | --- | --- |
> | 寫在哪裡 | class 裡、方法外面：`records = []` | 方法裡，透過 self：`self.records = []` |
> | 有幾份 | 整個類別一份，所有實例共用 | 每個實例各一份 |
> | 什麼時候建立 | 執行 class 區塊時，一次 | 每次 `Car()` 進入 `__init__` 時 |
>
> 讀 `a.records` 時，Python 先找 a 自己的屬性，找不到才找類別。所以「改物件」和「改名稱」在這裡又分成兩種結果：
> ```python
> class Car:
>     records = []
>
> a, b = Car(), Car()
> a.records.append("Campus")
> print(Car.records, vars(a), vars(b))
> a.records = ["Station"]
> print(a.records, b.records, Car.records)
> print(vars(a), vars(b))
> ```
> ```text
> ['Campus'] {} {}
> ['Station'] ['Campus'] ['Campus']
> {'records': ['Station']} {}
> ```
> （Claude 執行）`vars(a)` 列出 a **自己**的屬性：append 之後 a、b 都還是空的 `{}`，list 掛在 Car 上。`a.records = ["Station"]` 是賦值，在 a 身上新增一個自己的 records，蓋住類別那份；b 和 Car 仍看到 `['Campus']`。

> [!warning] Claude 提醒：數字當類別屬性
> ```python
> class Car:
>     wheels = 4
>
> a, b = Car(), Car()
> a.wheels = 6
> print(a.wheels, b.wheels, Car.wheels)
> Car.wheels = 3
> print(a.wheels, b.wheels)
> ```
> ```text
> 6 4 4
> 6 3
> ```
> （Claude 執行）`a.wheels = 6` 只在 a 身上新增屬性；`Car.wheels = 3` 改的是類別那份，沒有自己 wheels 的 b 跟著變成 3，a 不受影響。期末範例卷 13 的 `stride` 就是這個規則（[[PROG1 Final Summary#8 繼承|Final Summary 8]]）。**用 list 當類別屬性再 append，是所有實例一起改；要每台車各一份，就在 `__init__` 裡建立。**

> [!note] 觀念統整：看到改值，先判斷寫入的位置
> Locate the target of the assignment or method call。
>
> | 程式 | 類型 | 說明 |
> | --- | --- | --- |
> | `b = a` | 名稱綁定 | b 取得 a 的參照。此行沒有呼叫類別建立新實例。 |
> | `b.age = 11` | 屬性寫入 | 若 a 與 b 是同一病患，a.age 會讀到 11。 |
> | `a.records.append(x)` | 清單內容變更 | 即使 a、b 是不同的車，也要看 records 是否指向同一清單。 |

## 3 數學練習 A–C：動手寫與除錯

對應投影片：W14｜17–28。

寫出面積、里程更新和繼承方法，預測每次輸出。每個練習四頁一組：填空 → 追蹤 → 故意錯誤 → 解答。

### 練習 A：正方形面積

對應投影片：W14｜17–20。

> [!question] 練習 A 填空｜邊長 3 的正方形，面積如何回傳？
> Store a side length and return its square。題目條件：Square 接收一個邊長。本題測試非負整數；先把長度保留在實例上，再讓 area() 取回它。**請填兩個欄位，並在執行前寫下預測輸出。** 先寫下預測，再翻頁追蹤。
> ```python
> class Square:
>     def __init__(self, side):
>         ____ = side
>
>     def area(self):
>         return ____ ** 2
>
> s = Square(3)
> print(s.area())
> ```

> [!solution]- 參考解答 A｜兩格都填 self.side
> 填空答案：兩格都填 `self.side`。
> ```python
> class Square:
>     def __init__(self, side):
>         self.side = side
>
>     def area(self):
>         return self.side ** 2
>
> s = Square(3)
> print(s.area())
> ```
> ```text
> 9
> ```
> 正方形面積的執行追蹤：
>
> | 步驟 | 程式 | 說明 |
> | --- | --- | --- |
> | 呼叫 | `Square(3)` | 新實例進入 `__init__`，參數 side 的值是 3。 |
> | 保存 | 屬性 side | 初始化之後，s 所指的物件存有邊長 3。 |
> | 計算 | `s.area()` | 從這個物件讀出 3；3 的平方等於 9。 |
>
> 追蹤頁的問題：**哪一個 side 在 `__init__` 結束後仍可透過 s 讀到？** 答（Claude）：`self.side`。參數 side 是 `__init__` 的區域名稱，這次呼叫結束就不見了；`self.side` 存在 s 所指的物件上。修改理由：兩格都填 self.side，把長度保存在實例上。

> [!failure] 故意錯誤 A｜正方形面積在哪一行出錯？
> Run the faulty version and locate the first difference。**先找第一個分歧，再回到填空頁修正。**
> ```python
> class Square:
>     def __init__(self, side):
>         side = side
>
>     def area(self):
>         return self.side ** 2
>
> s = Square(3)
> print(s.area())
> ```

> [!solution]- 預期例外與分析
> ```text
> AttributeError: 'Square' object has no attribute 'side'
> ```
> （Claude 執行；traceback 前幾行省略，錯誤指在 `return self.side ** 2`。）定位錯誤：side = side 只在區域名稱上運算，實例缺少 side。錯誤在 area() 嘗試讀 self.side 時出現。第一個分歧在第 3 行，錯誤卻**出現**在第 6 行：Claude 在 `Square(3)` 之後印 `vars(s)`，得到 `{}`，初始化結束時物件上什麼都沒有。

> [!warning] Claude 提醒：另一格寫錯也會錯
> `__init__` 寫對、area 寫成 `return side ** 2`，得到 `NameError: name 'side' is not defined. Did you mean: 'self.side'?`（Claude 執行）。area 裡沒有叫 side 的參數或區域名稱，`__init__` 的參數早就不見了。**同一個物件的資料要在方法之間傳遞，只能透過 self 上的屬性。**

### 練習 B：里程表與 alias

對應投影片：W14｜21–24。

> [!question] 練習 B 填空｜同一個里程表加 3，兩個名稱各讀到什麼？
> Trace an update through an alias。題目條件：初始里程是 5。兩個名稱要操作同一個里程表。add 只更新欄位，輸出由最後的 print 負責。**填完再預測兩個數字，並畫出 Meter 方框的數量。** 先寫下預測，再翻頁追蹤。
> ```python
> class Meter:
>     def __init__(self, km):
>         self.km = km
>
>     def add(self, step):
>         ____ += step
>
> a = Meter(5)
> b = ____
> b.add(3)
> print(a.km, b.km)
> ```

> [!solution]- 參考解答 B｜依序填 self.km 和 a
> 填空答案：第一格 `self.km`；第二格 `a`。
> ```python
> class Meter:
>     def __init__(self, km):
>         self.km = km
>
>     def add(self, step):
>         self.km += step
>
> a = Meter(5)
> b = a
> b.add(3)
> print(a.km, b.km)
> ```
> ```text
> 8 8
> ```
> 里程累加的執行追蹤：
>
> | 步驟 | 程式 | 說明 |
> | --- | --- | --- |
> | 建立 | `a = Meter(5)` | 此時有一個里程表，km 為 5。 |
> | 綁定 | 讓 b 也指向這個里程表 | 經由 b 進入 add 時，self 指向同一物件。 |
> | 讀回 | 更新後的兩次讀取 | km 從 5 變成 8；a.km 與 b.km 都從同一欄位讀取。 |
>
> **更新物件的欄位後，兩個名稱都能觀察到結果。** Meter 方框只有 1 個。修改理由：依序填 self.km 和 a，讓兩個名稱操作同一實例。

> [!failure] 故意錯誤 B｜里程累加在哪一行出錯？
> Run the faulty version and locate the first difference。**先找第一個分歧，再回到填空頁修正。**
> ```python
> class Meter:
>     def __init__(self, km):
>         self.km = km
>
>     def add(self, step):
>         self.km += step
>
> a = Meter(5)
> b = Meter(a.km)
> b.add(3)
> print(a.km, b.km)
> ```

> [!solution]- 輸出與分析
> ```text
> 5 8
> ```
> 定位錯誤：重新呼叫 Meter(a.km) 會用 5 初始化另一個里程表。b.add(3) 改到第二個物件。這一版沒有任何錯誤訊息，是 logic error：Meter 方框有 2 個。Claude 執行 `print(a is b, b.add(3))` 得到 `False None`：兩個名稱指向不同物件，而 add 只改狀態、不回傳（[[#4.1 三個問題檢查一個方法呼叫|4.1]]）。

> [!warning] Claude 提醒：第一格只寫 km
> `km += step` 得到 `UnboundLocalError: cannot access local variable 'km' where it is not associated with a value`（Claude 執行）。`+=` 是賦值，km 在 add 裡被當成區域名稱，讀取時還沒有值：和 [[#4.3 UnboundLocalError：函式內的 total 讀不到|4.3]] 的 total 是同一個錯誤。

### 練習 C：Square 沿用 Rectangle 的 area

對應投影片：W14｜25–28。

> [!question] 練習 C 填空｜Square 如何沿用 Rectangle.area？
> Initialize two equal sides and reuse the inherited method。題目條件：super() 讓 Square 的初始化方法接著使用父類別的初始化邏輯。正方形的寬和高都由同一個 side 決定。**填入父類別與兩個引數，再預測邊長 4 的面積。** 先寫下預測，再翻頁追蹤。（投影片標註：`super().` 用黃色螢光標出。）
> ```python
> class Rectangle:
>     def __init__(self, width, height):
>         self.width = width
>         self.height = height
>
>     def area(self):
>         return self.width * self.height
>
> class Square(____):
>     def __init__(self, side):
>         super().__init__(____, ____)
>
> print(Square(4).area())
> ```

> [!solution]- 參考解答 C｜填 Rectangle、side、side
> 填空答案：`Rectangle`、`side`、`side`。
> ```python
> class Rectangle:
>     def __init__(self, width, height):
>         self.width = width
>         self.height = height
>
>     def area(self):
>         return self.width * self.height
>
> class Square(Rectangle):
>     def __init__(self, side):
>         super().__init__(side, side)
>
> print(Square(4).area())
> ```
> ```text
> 16
> ```
> 繼承的面積方法的執行追蹤：
>
> | 步驟 | 程式 | 說明 |
> | --- | --- | --- |
> | 建立 | `Square(4)` | `Square.__init__` 接到 side = 4。 |
> | 初始化 | 寬與高各需一個值 | 父類別把寬 4、高 4 寫到同一個 Square 實例。 |
> | 回傳 | `area()` | 方法由 Rectangle 提供，讀到 4 × 4，回傳 16。 |
>
> **方法定義在父類別，self 仍是呼叫它的子類別物件。** 修改理由：填 Rectangle、side、side，以相等的長度初始化寬和高。

> [!failure] 故意錯誤 C｜繼承的面積方法在哪一行出錯？
> Run the faulty version and locate the first difference。**先找第一個分歧，再回到填空頁修正。**
> ```python
> class Rectangle:
>     def __init__(self, width, height):
>         self.width = width
>         self.height = height
>
>     def area(self):
>         return self.width * self.height
>
> class Square(Rectangle):
>     def __init__(self, side):
>         super().__init__(side)
>
> print(Square(4).area())
> ```

> [!solution]- 預期例外與分析
> ```text
> TypeError: Rectangle.__init__() missing 1 required positional argument: 'height'
> ```
> （Claude 執行）定位錯誤：父類別需要 width 和 height。只傳一個 side，初始化時就缺少 height。錯誤在建立 `Square(4)` 時就發生，還沒走到 area()。

> [!tip] Claude 補充：super() 做了什麼
> ```python
> class Rectangle:
>     def __init__(self, width, height):
>         self.width = width
>         self.height = height
>
>     def area(self):
>         return self.width * self.height
>
> class Square(Rectangle):
>     def __init__(self, side):
>         super().__init__(side, side)
>
> s = Square(4)
> print(vars(s))
> print(isinstance(s, Rectangle), type(s).__name__)
> print(Rectangle(4, 3).area())
> ```
> ```text
> {'width': 4, 'height': 4}
> True Square
> 12
> ```
> （Claude 執行）`super().__init__(side, side)` 呼叫的是 **Rectangle 的** `__init__`，但 self 還是這個 Square，所以 width、height 都寫在 Square 實例上。Square 是一種 Rectangle，`isinstance` 成立。常見寫錯（Claude 執行）：
>
> | 寫法 | 結果 |
> | --- | --- |
> | Square 的 `__init__` 只寫 `self.side = side`，沒呼叫 super | `area()` 時 `AttributeError: 'Square' object has no attribute 'width'` |
> | `super().__init__(self, side, side)` | `TypeError: Rectangle.__init__() takes 3 positional arguments but 4 were given`：super() 已經帶著 self |
> | Square 不寫 `__init__`（只有 `pass`） | 沿用 Rectangle 的：`Square(4, 4).area()` 是 16，`Square(4)` 是 `TypeError …missing… 'height'` |
>
> 期末範例卷的繼承題（14–16）就是「子類別換算參數，交給 `super().__init__`」，見 [[PROG1 Final Summary#8 繼承|Final Summary 8]]。

## 4 方法與作用域：把程式接起來

對應投影片：W14｜29–34。

先用三個問題檢查一個方法呼叫，再分清區域名稱、實例屬性與模組層的名稱，最後把函式放進另一個檔案。

### 4.1 三個問題檢查一個方法呼叫

對應投影片：W14｜29。

> [!note] 觀念統整：三個問題檢查一個方法呼叫
> Identify the receiver, the implementation, and the result。
>
> | 問題 | 答案 | 說明 |
> | --- | --- | --- |
> | 誰收到呼叫？ | `s.area()` | 先找 s 指向的那一個 Square，這就是 self。 |
> | 哪裡找到方法？ | Square 或父類別 | 方法可以來自父類別，呼叫時仍使用同一個實例。 |
> | 對外發生什麼事？ | 回傳值或改動狀態 | area() 回傳數字；Meter.add() 更新里程，隱含回傳 None。 |

### 4.2 speed 與 self.speed

對應投影片：W14｜30。

**speed 與 self.speed 從哪裡取值？**（Follow the local parameter and the instance attribute）

> [!example] 範例：speed 與 self.speed 從哪裡取值？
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
> 閱讀提示：方法內的 speed 是區域參數。self.speed = speed 先把 40 存到實例，後面的 speed = 0 只改區域名稱。**同一個拼字可以出現在不同位置。讀有點號的名稱時要先找物件。**

> [!tip] Claude 補充：三個 speed
> | 名稱 | 在哪裡 | 值的變化 |
> | --- | --- | --- |
> | 模組層的 `speed` | 檔案最外層 | 一直是 100 |
> | 參數 `speed` | set_speed 這次呼叫的區域名稱 | 40 → 0，呼叫結束就不見 |
> | `self.speed`（`car.speed`） | car 這個物件的屬性 | 40，呼叫結束後還在 |
>
> 參數和屬性同名是期末範例卷 07–08 的題型（[[PROG1 Final Summary#5 參數 vs. 屬性|Final Summary 5]]）：一步一列，記下每個物件的屬性和方法裡的區域變數。

### 4.3 UnboundLocalError：函式內的 total 讀不到

對應投影片：W14｜31–32。

**為什麼函式內的 total 讀不到？**（Find which name Python treats as local）

> [!failure] 故意錯誤：為什麼函式內的 total 讀不到？
> 投影片標註：`total + 1` 用黃色螢光標出。
> ```python
> total = 5
>
> def add_one():
>     total = total + 1
>     return total
>
> print(add_one())
> ```

> [!solution]- 預期例外與分析
> ```text
> UnboundLocalError: cannot access local variable 'total' where it is not associated with a value
> ```
> （Claude 執行；錯誤指在 `total = total + 1` 右側的 total。）定位錯誤：函式內有對 total 賦值，Python 因此把它當區域名稱。運算右側讀取 total 時，這次函式呼叫還沒替它綁值。**可把數值設成參數，再用 return 把更新後的值傳回。**

投影片標註：同一頁右上角貼了一段只讀、不賦值的程式和它的執行畫面：

> [!example] 投影片標註：函式裡只讀取 total
> ```python
> total = 5
> def avg():
>   return total
> print(avg())
> ```
> ```console
> $ python main.py
> 4
> ```

> [!note] 截圖的輸出和程式對不上
> Claude 執行這四行，印出的是 `5`，不是截圖上的 `4`。重點不受影響：函式裡**只讀** total、沒有賦值，total 就不是區域名稱，Python 讀到外面的 5。

投影片第 32 頁（插入的截圖頁）把錯誤版和 `global` 版並排：

> [!example] 投影片標註：錯誤版與 global 版
> ```python
> total = 5
>
> def add_one():
>     total = total + 1
>     return total
>
> print(add_one())  # 發生 UnboundLocalError
> ```
> ```python
> total = 5
>
> def add_one():
>     global total       # 函式內的 total 指的是外面的 total
>     total = total + 1
>     return total
>
> print(add_one())  # 印出 6：函式回傳的值
> print(total)      # 印出 6：外面的 total 也更新了
> ```

> [!solution]- global 版的輸出（Claude 執行）
> ```text
> 6
> 6
> ```
> `global total` 讓函式裡的 total 就是模組層那個，`total = total + 1` 直接改掉外面的值。

> [!tip] Claude 補充：投影片建議的寫法：參數＋return
> 紅字建議「把數值設成參數，再用 return 把更新後的值傳回」，Claude 依此改寫：
> ```python
> total = 5
>
> def add_one(total):
>     total = total + 1
>     return total
>
> print(add_one(total), total)
> total = add_one(total)
> print(total)
> ```
> ```text
> 6 5
> 6
> ```
> （Claude 執行）`add_one(total)` 回傳 6，外面的 total 還是 5：函式不碰外面的名稱，要不要更新由呼叫端決定（`total = add_one(total)`）。這樣的函式容易測試，也是 [[PROG1 Week 10 整理#W10-06 UnboundLocalError 與作用域陷阱|W10-06]] 的結論。class 裡的狀態放在 self 上：[[#練習 B：里程表與 alias|練習 B]] 的 `self.km += step` 寫的是物件的屬性，不是名稱，所以不會有這個錯誤。

### 4.4 Module：把函式放進另一個檔案

對應投影片：W14｜33–34。

**函式放進另一個檔案，如何呼叫？**（Import a helper and keep the units visible）將下列兩個檔案放在同一資料夾。travel_math.py 定義距離函式；demo.py 用 from … import … 取得這個名稱。

> [!example] 範例：demo.py
> ```python
> from travel_math import distance_km
>
> print(distance_km(60, 30))
> ```

> [!example] 範例：travel_math.py（距離函式接受哪些輸入？Check the inputs before computing kilometers）
> ```python
> def distance_km(speed, minutes):
>     for value in (speed, minutes):
>         if type(value) not in (int, float):
>             raise TypeError("number required")
>         if value < 0:
>             raise ValueError("negative input")
>     return speed * minutes / 60
>
> if __name__ == "__main__":
>     print(distance_km(60, 30))
> ```

> [!solution]- 輸出
> 兩頁的實際輸出都是 `30.0`。Claude 把兩個檔案放在同一資料夾執行：
> ```console
> $ python travel_math.py
> 30.0
> $ python demo.py
> 30.0
> ```
> demo.py 的閱讀提示：**時速乘上「分鐘 ÷ 60」得到公里。**
>
> travel_math.py 的閱讀提示：本練習使用有限的非負整數或小數。直接執行檔案會跑下方示例；被其他檔案 import 時只載入定義。**本題排除布林、字串和負數。除法 / 讓此例回傳 float。** 投影片標註（藍字）：當 travel_math.py 本身是主程式時，`if __name__ == "__main__":` 裡的 print 才會執行。
>
> 所以 `python demo.py` 只印一次 30.0：被 import 時，travel_math 的 `__name__` 不是 `"__main__"`，最後那行 print 沒有執行。

> [!tip] Claude 補充：`__name__`，以及為什麼用 `type()` 擋布林
> ```python
> import travel_math
>
> print(__name__, travel_math.__name__)
> print(travel_math.distance_km(48, 15))
> ```
> ```text
> __main__ travel_math
> 12.0
> ```
> （Claude 執行，和 travel_math.py 放在同一資料夾）直接執行的檔案叫 `__main__`，被 import 的檔案用自己的模組名稱（[[PROG1 Week 10 整理#W10 整合實作：行程紀錄程式|W10 整合實作]]）。`import travel_math` 之後要寫 `travel_math.distance_km`；`from travel_math import distance_km` 則直接用 distance_km 這個名稱。
>
> 「排除布林」靠的是 `type(value) not in (int, float)`：
> ```python
> from travel_math import distance_km
>
> print(type(True).__name__, isinstance(True, int), True * 30 / 60)
> for args in ((True, 30), (60, -1), ("60", 30)):
>     try:
>         distance_km(*args)
>     except (TypeError, ValueError) as error:
>         print(args, type(error).__name__, error)
> ```
> ```text
> bool True 0.5
> (True, 30) TypeError number required
> (60, -1) ValueError negative input
> ('60', 30) TypeError number required
> ```
> （Claude 執行）True 的型態是 bool，但 bool 是 int 的子類別：`isinstance(True, int)` 是 True，`True * 30 / 60` 也算得出 0.5。用 `type(...)` 比對才能把 True 擋下來。迴圈對兩個參數做同樣的檢查，所以時速是字串 `"60"` 也會被擋。`distance_km(*args)` 的 `*` 把 tuple 拆成兩個引數。

## 5 整合與驗證：車程距離的測試

對應投影片：W14｜35–37。

Car 記住時速，距離函式負責計算；再用四種情況和 assert 檢查結果。

### 5.1 把等速行駛拆成兩個責任

對應投影片：W14｜35。

**把等速行駛拆成兩個責任**（Let the helper calculate and let the car keep its speed）

> [!example] 範例：把等速行駛拆成兩個責任（和 travel_math.py 放在同一資料夾）
> ```python
> from travel_math import distance_km
>
> class Car:
>     def __init__(self, speed):
>         self.speed = speed
>
>     def travel(self, minutes):
>         return distance_km(self.speed, minutes)
>
> car = Car(48)
> print(car.travel(15))
> ```

> [!solution]- 輸出
> ```text
> 12.0
> ```
> 閱讀提示：Car 記住這台車的時速；travel 收到分鐘數後呼叫距離函式。48 km/h 行駛四分之一小時，手算可得 12 km。**travel 把數字回傳給呼叫端。此範例在計算距離時驗證兩項輸入。**

### 5.2 怎麼知道車程計算是對的

對應投影片：W14｜36。

> [!note] 觀念統整：怎麼知道車程計算是對的？
> Predict each case before running the tests。
>
> | 情況 | 呼叫 | 預期 |
> | --- | --- | --- |
> | 正常 | `Car(48).travel(15)` | 12.0 公里，且回傳型別為 float。 |
> | 邊界 | `Car(48).travel(0)` | 0.0 公里。時間為零，距離也應為零。 |
> | 輸入錯誤 | `Car(48).travel(-1)` | 負分鐘數引發 ValueError。 |
> | 型別錯誤 | `Car(48).travel("15")` | 字串分鐘數引發 TypeError。 |

> [!solution]- Claude 執行：四種情況都和預期相同
> ```python
> from travel_math import distance_km
>
> class Car:
>     def __init__(self, speed):
>         self.speed = speed
>
>     def travel(self, minutes):
>         return distance_km(self.speed, minutes)
>
> r = Car(48).travel(15)
> print(r, type(r).__name__)
> print(Car(48).travel(0))
> for minutes in (-1, "15"):
>     try:
>         Car(48).travel(minutes)
>     except (TypeError, ValueError) as error:
>         print(repr(minutes), type(error).__name__, error)
> ```
> ```text
> 12.0 float
> 0.0
> -1 ValueError negative input
> '15' TypeError number required
> ```

> [!warning] Claude 提醒：時速在建立時沒有檢查
> `car = Car("48")` 可以建立成功，要到 `car.travel(15)` 才出現 `TypeError: number required`（Claude 執行）。投影片說的是「此範例在計算距離時驗證兩項輸入」：時速也會被驗證，只是延到計算的時候。

### 5.3 assert：檢查結果與型別

對應投影片：W14｜37。

**寫兩個 assert，檢查結果與型別**（Compare the actual result with a hand calculation）

> [!example] 範例：寫兩個 assert，檢查結果與型別（和 travel_math.py 放在同一資料夾）
> ```python
> from travel_math import distance_km
>
> actual = distance_km(48, 15)
> assert actual == 12.0
> assert type(actual) is float
> assert distance_km(48, 0) == 0.0
> print("checks passed")
> ```

> [!solution]- 輸出
> ```text
> checks passed
> ```
> 閱讀提示：assert 比較條件。條件成立，程式往下一行走；若結果不同，Python 會引發 AssertionError。**12 == 12.0 為 True，回傳型別需要獨立檢查。**

> [!failure] Claude 示範：把 / 改成 //，第一個 assert 抓不到
> ```python
> def distance_km(speed, minutes):
>     return speed * minutes // 60
>
> actual = distance_km(48, 15)
> print(actual, actual == 12.0)
> assert actual == 12.0
> assert type(actual) is float
> print("checks passed")
> ```

> [!solution]- 輸出與分析（Claude 執行）
> ```text
> 12 True
> AssertionError
> ```
> `48 * 15 // 60` 是整數 12；`12 == 12.0` 是 True，第一個 assert 通過，第二個 `type(actual) is float` 才抓到。這就是投影片說回傳型別要獨立檢查的原因。

> [!tip] Claude 補充：錯誤的情況也要測
> [[#5.2 怎麼知道車程計算是對的|5.2]] 表格的後兩列是「應該出錯」。可以用 try／except 檢查錯誤真的發生，而且種類對（try／except 與 raise 見 [[PROG1 Week 10 整理#W10 整合實作：行程紀錄程式|W10 整合實作]]）：
> ```python
> from travel_math import distance_km
>
> for bad, expected in ((-1, ValueError), ("15", TypeError)):
>     try:
>         distance_km(48, bad)
>     except expected as error:
>         print(repr(bad), type(error).__name__, error)
>     else:
>         raise AssertionError(f"{bad!r} 應該引發 {expected.__name__}")
> print("error checks passed")
> ```
> ```text
> -1 ValueError negative input
> '15' TypeError number required
> error checks passed
> ```
> （Claude 執行）`else` 只在 try 沒有出錯時執行：如果 `distance_km(48, -1)` 竟然回傳了數字，就主動 raise AssertionError。

## 6 原題延伸與選做原題

對應投影片：W14｜38–41。

把前面的初始化做法帶回原有的員工題，再看兩題選做原題與選做作業。

### 6.1 員工與主管：用 super 共享基本資料

對應投影片：W14｜38。

**員工與主管如何共享基本資料？**（Reuse the employee initializer in a subclass）

> [!example] 範例：員工與主管如何共享基本資料？
> ```python
> class Employee:
>     def __init__(self, name, emp_id):
>         self.name = name
>         self.emp_id = emp_id
>
> class Supervisor(Employee):
>     def __init__(self, name, emp_id, bonus):
>         super().__init__(name, emp_id)
>         self.bonus = bonus
>
> s = Supervisor("Lin", 7010, 300)
> print(s.name, s.emp_id, s.bonus)
> ```

> [!solution]- 輸出
> ```text
> Lin 7010 300
> ```
> 閱讀提示：把 Rectangle 與 Square 的初始化做法轉回原有的員工題。父類別建立姓名與編號；主管額外保存獎金。

> [!question] 動手練習：Worker 子類別
> **請自行設計 Worker(Employee)，讓它多記錄 shift 和 rate。** 選做作業（[[#6.4 選做作業：把原題規格擴充一步|6.4]]）的規格：以姓名、編號、班別和時薪初始化。檢查 7010、班別 2、時薪 90 能否分別讀回。

> [!solution]- 解答（Claude 執行）
> ```python
> class Employee:
>     def __init__(self, name, emp_id):
>         self.name = name
>         self.emp_id = emp_id
>
> class Worker(Employee):
>     def __init__(self, name, emp_id, shift, rate):
>         super().__init__(name, emp_id)
>         self.shift = shift
>         self.rate = rate
>
> w = Worker("Lin", 7010, 2, 90)
> print(w.name, w.emp_id, w.shift, w.rate)
> assert (w.emp_id, w.shift, w.rate) == (7010, 2, 90)
> print(isinstance(w, Employee), vars(w))
> ```
> ```text
> Lin 7010 2 90
> True {'name': 'Lin', 'emp_id': 7010, 'shift': 2, 'rate': 90}
> ```
> 和 Supervisor 同一個模式：父類別要的 name、emp_id 交給 `super().__init__`，子類別多的 shift、rate 自己用 self 保存。`vars(w)` 顯示四個屬性都在同一個 Worker 實例上。

### 6.2 字串轉大寫：保存 upper 的回傳值

對應投影片：W14｜39。

**字串轉大寫時，要保存哪個回傳值？**（Read the text, then use the string returned by upper()）

> [!example] 範例：字串轉大寫時，要保存哪個回傳值？
> ```python
> class Message:
>     def get_string(self, text):
>         self.text = text
>
>     def print_string(self):
>         print(self.text.upper())
>
> m = Message()
> m.get_string("car")
> m.print_string()
> print(m.text)
> ```

> [!solution]- 輸出
> ```text
> CAR
> car
> ```
> 閱讀提示：沿用輸入與顯示兩個方法。這裡用固定字串模擬輸入，方便重跑。upper() 回傳新字串，原本的 self.text 仍是小寫。**若要保存轉換結果，可以把回傳的字串寫回 self.text。**

> [!tip] Claude 補充：寫回 self.text，以及呼叫順序
> ```python
> class Message:
>     def get_string(self, text):
>         self.text = text
>
>     def print_string(self):
>         print(self.text.upper())
>
> m = Message()
> m.get_string("car")
> m.text = m.text.upper()
> print(m.text)
> n = Message()
> n.print_string()
> ```
> ```text
> CAR
> AttributeError: 'Message' object has no attribute 'text'
> ```
> （Claude 執行）`m.text = m.text.upper()` 之後 m.text 才是 `CAR`：字串不可變，upper() 只能做一個新字串（[[PROG1 Deck 5 整理#D5-Q3 如何檢查與修改文字而不破壞意義|D5-Q3]]）。另一個 `n = Message()` 沒先呼叫 get_string 就 print_string，self.text 還不存在。這個 class 沒有 `__init__`，屬性要等 get_string 執行過才有（和 [[#1.3 呼叫方法：誰的速度改變|1.3]] 的 speed 一樣）。

### 6.3 加減計算機：遞迴拆出較小的問題

對應投影片：W14｜40。

**加減計算機如何拆出較小的問題？**（Split at the last operator and recurse on the prefix）

> [!example] 範例：加減計算機如何拆出較小的問題？
> ```python
> class Calculator:
>     def calc(self, text):
>         for i in range(len(text) - 1, 0, -1):
>             if text[i] in "+-":
>                 left = self.calc(text[:i])
>                 right = int(text[i + 1:])
>                 if text[i] == "+":
>                     return left + right
>                 return left - right
>         return int(text)
>
> print(Calculator().calc("1-3+4"))
> ```

> [!solution]- 輸出
> ```text
> 2
> ```
> 閱讀提示：本題只輸入非負整數與二元加減號組成的合法算式。從右往左找最後一個運算子：先算 1−3，再加 4。**遞迴終點是一段純數字。這裡的規格不含括號、乘除或連續符號。**

> [!tip] Claude 補充：呼叫過程，以及為什麼從右邊切
> Claude 在 calc 裡加 print 追蹤，順序如下：
> ```text
> calc('1-3+4')      從右邊找到 +：left = calc('1-3')，right = 4
>   calc('1-3')      從右邊找到 -：left = calc('1')，right = 3
>     calc('1')      沒有運算子，遞迴終點 → 1
>   → 1 - 3 = -2
> → -2 + 4 = 2
> ```
> 加減要由左往右算：`1-3+4` 是 `(1-3)+4`。從**最後**一個運算子切開，左半是「前面全部」、交給遞迴算完，右半只剩一個數字，剛好符合由左往右。改成從第一個運算子切開：
> ```python
> class FirstSplit:
>     def calc(self, text):
>         for i in range(1, len(text)):
>             if text[i] in "+-":
>                 left = int(text[:i])
>                 right = self.calc(text[i + 1:])
>                 if text[i] == "+":
>                     return left + right
>                 return left - right
>         return int(text)
>
> print(FirstSplit().calc("1-3+4"), 1 - 3 + 4)
> ```
> ```text
> -6 2
> ```
> （Claude 執行）那一版算成 `1-(3+4)`。另外幾個輸入（Claude 執行）：`calc("7")` 是 7、`calc("12-3+40")` 是 49、`calc("10-2-3")` 是 5；`range(len(text) - 1, 0, -1)` 不含索引 0，開頭的字元不會被當成運算子。超出規格的 `calc("1+2*3")` 得到 `ValueError: invalid literal for int() with base 10: '2*3'`：right 那段不是純數字。

### 6.4 選做作業：把原題規格擴充一步

對應投影片：W14｜41。

**選做作業：把原題規格擴充一步**（Write the expected result before extending your program）

> [!question] 選做作業
> | 題目 | 內容 | 規格 |
> | --- | --- | --- |
> | Area | 圓形、三角形、長方形 | 設計方法計算面積。三角形底 4 高 3 應回傳 6；半徑 2 的圓應回傳 4π。 |
> | Calculator | 加入括號與乘除 | 先預測 `1+2*3`、`(1+2)*3`、`9/4` 的結果；再測除以零。解答檔保留原始字串輸入。 |
> | Employee | 實作 Worker 子類別 | 以姓名、編號、班別和時薪初始化。檢查 7010、班別 2、時薪 90 能否分別讀回。 |

> [!solution]- Area 解答（Claude 執行）
> ```python
> import math
>
> class Circle:
>     def __init__(self, radius):
>         self.radius = radius
>
>     def area(self):
>         return math.pi * self.radius ** 2
>
> class Triangle:
>     def __init__(self, base, height):
>         self.base = base
>         self.height = height
>
>     def area(self):
>         return self.base * self.height / 2
>
> class Rectangle:
>     def __init__(self, width, height):
>         self.width = width
>         self.height = height
>
>     def area(self):
>         return self.width * self.height
>
> print(Triangle(4, 3).area(), Triangle(4, 3).area() == 6)
> print(Circle(2).area(), Circle(2).area() == 4 * math.pi)
> print(Rectangle(4, 3).area())
> for shape in (Circle(1), Triangle(2, 5), Rectangle(2, 2)):
>     print(type(shape).__name__, shape.area())
> ```
> ```text
> 6.0 True
> 12.566370614359172 True
> 12
> Circle 3.141592653589793
> Triangle 5.0
> Rectangle 4
> ```
> 三角形用 `/ 2`，回傳 6.0（`6.0 == 6` 是 True）；圓面積 `math.pi * r ** 2`，半徑 2 時等於 `4 * math.pi`，約 12.566。三個類別都有 `area()`，迴圈對任何一種形狀都能呼叫 `shape.area()`，不必判斷是哪一種。

> [!solution]- Calculator 解答（Claude 執行）
> 預測：`1+2*3` 是 7（先乘除），`(1+2)*3` 是 9，`9/4` 是 2.25（`/` 回傳 float），除以零會引發 `ZeroDivisionError`。
>
> 做法沿用原題「從右往左找最後一個運算子」，加兩條規則：先找括號外的 `+`、`-`，找不到才找括號外的 `*`、`/`，所以乘除先算；整段被括號包住時，拆掉括號再算。depth 記錄目前在幾層括號裡：從右往左讀，遇到 `)` 加 1、遇到 `(` 減 1。
> ```python
> class Calculator:
>     def calc(self, text):
>         for ops in ("+-", "*/"):
>             depth = 0
>             for i in range(len(text) - 1, 0, -1):
>                 if text[i] == ")":
>                     depth += 1
>                 elif text[i] == "(":
>                     depth -= 1
>                 elif depth == 0 and text[i] in ops:
>                     left = self.calc(text[:i])
>                     right = self.calc(text[i + 1:])
>                     if text[i] == "+":
>                         return left + right
>                     if text[i] == "-":
>                         return left - right
>                     if text[i] == "*":
>                         return left * right
>                     return left / right
>         if text[0] == "(":
>             return self.calc(text[1:-1])
>         return int(text)
>
> c = Calculator()
> for text in ("1+2*3", "(1+2)*3", "9/4", "1-3+4", "8/2/2", "2*(3-1)", "(1)+(2)"):
>     print(text, "=", c.calc(text))
> print(c.calc("1/0"))
> ```
> ```text
> 1+2*3 = 7
> (1+2)*3 = 9
> 9/4 = 2.25
> 1-3+4 = 2
> 8/2/2 = 2.0
> 2*(3-1) = 4
> (1)+(2) = 3
> ZeroDivisionError: division by zero
> ```
> 輸入仍是原始字串。`8/2/2` 從最後一個 `/` 切開，是 `(8/2)/2` = 2.0，和原題一樣保持由左往右。`1/0` 在 `left / right` 那行引發 `ZeroDivisionError`；要回傳錯誤訊息而不讓程式停下，可以在呼叫 calc 的地方用 try／except 接。

Employee 的解答見 [[#6.1 員工與主管：用 super 共享基本資料|6.1]] 的 Worker。

## W14 課後自我檢查與複習練習

這份投影片沒有自我檢查頁；以下由 Claude 整理。每看到一行，先問：**這個名稱指向哪個物件？這一行改的是物件，還是名稱？資料存在實例上、類別上，還是區域名稱裡？**

| 看到這種寫法… | 我應該能回答… |
| --- | --- |
| `a = Car` 和 `a = Car()` | a 指向類別，還是新的實例？ |
| `a.set_speed(40)` | self 是誰？value 是多少？等於哪一個 `Car.set_speed(…)`？ |
| `def __init__(self, name, age)` | `Patient("Joey", 10)` 的三個參數各拿到什麼？ |
| `b = a`、`b = Patient(…)`、`b.age = 11` | 哪幾行改物件，哪幾行改名稱？共有幾個方框？ |
| class 裡寫 `records = []` | 有幾份 list？`a.records.append(…)` 和 `a.records = […]` 差在哪？ |
| `class Square(Rectangle)` 與 `super().__init__(side, side)` | 方法在哪裡找到？屬性寫在哪個物件上？ |
| 方法裡的 `speed` 和 `self.speed` | 哪個是區域名稱？呼叫結束後還在嗎？ |
| 函式裡 `total = total + 1` | 為什麼是 UnboundLocalError？有哪兩種修法？ |
| `if __name__ == "__main__":` | 直接執行和被 import 時，下面那行跑不跑？ |
| `assert actual == 12.0` | 為什麼還要 `type(actual) is float`？ |

> [!question] 練習
> **1.** 印什麼？
> ```python
> class Car:
>     pass
>
> a = Car
> b = Car()
> print(a is Car, b is Car, isinstance(b, a))
> ```
> **2.** 印什麼？共有幾個 P 物件？
> ```python
> class P:
>     def __init__(self, x):
>         self.x = x
>
> a = P(1)
> b = a
> b.x = 2
> b = P(3)
> b.x = 4
> print(a.x, b.x)
> ```
> **3.** 印什麼？
> ```python
> class Bag:
>     items = []
>
>     def __init__(self, name):
>         self.name = name
>
> a, b = Bag("A"), Bag("B")
> a.items.append(1)
> b.items = [9]
> a.items.append(2)
> print(a.items, b.items, Bag.items)
> ```
> **4.** 印什麼？hello 定義在 A，裡面的 `self.who()` 找到哪一個？
> ```python
> class A:
>     def who(self):
>         return "A"
>
>     def hello(self):
>         return "hi " + self.who()
>
> class B(A):
>     def who(self):
>         return "B"
>
> print(B().hello(), A().hello())
> ```
> **5.** 用練習 B 的 Meter：`m = Meter(5)`，`print(m.add(3), m.km)` 印什麼？
> **6.** 練習 C 的 Square 寫成 `super().__init__(side)`，錯誤種類是什麼？發生在建立物件時，還是呼叫 area() 時？
> **7.** `n = 1`；`def f(): n = 5; return n`；`print(f(), n)` 印什麼？把函式改成 `n = n + 1` 呢？
> **8.** travel_math.py 拿掉 `if __name__ == "__main__":`，把 `print(distance_km(60, 30))` 直接寫在最外層。`python demo.py` 會印幾行？
> **9.** distance_km 改成 `return speed * minutes // 60`，[[#5.3 assert：檢查結果與型別|5.3]] 的三個 assert 哪幾個會通過？
> **10.** 原題 Calculator 的 `calc("5-1-1")` 是多少？如果從第一個運算子切開呢？

> [!solution]- 解答與理由（Claude 執行驗證）
> 1. `True False True`：a 指向類別本身；b 是新實例，不是類別；`isinstance(b, a)` 就是 `isinstance(b, Car)`。
> 2. `2 4`，共 2 個 P 物件：`b.x = 2` 改的是 a 那個物件；`b = P(3)` 讓 b 改指新物件，之後的 `b.x = 4` 和 a 無關。
> 3. `[1, 2] [9] [1, 2]`：a 的 append 改的是類別共用的 list；`b.items = [9]` 在 b 身上新增自己的屬性，蓋住類別那份，之後 b 看不到類別的 list。
> 4. `hi B hi A`：方法定義在父類別，self 仍是呼叫它的子類別物件（練習 C 追蹤頁的重點），所以 `B().hello()` 裡的 `self.who()` 先在 B 找到。
> 5. `None 8`：add 沒有 return，隱含回傳 None；狀態改了，km 是 8。
> 6. `TypeError: Rectangle.__init__() missing 1 required positional argument: 'height'`，在建立 `Square(4)` 時就發生。
> 7. `5 1`：函式裡的 n 是區域名稱，外面的 n 不變。改成 `n = n + 1` 是 `UnboundLocalError`，和 [[#4.3 UnboundLocalError：函式內的 total 讀不到|4.3]] 的 total 一樣。
> 8. 兩行 `30.0`：import 時 travel_math.py 最外層的 print 也會執行一次，demo.py 自己再印一次。
> 9. 第 1、3 個通過（`12 == 12.0`、`0 == 0.0` 都是 True），第 2 個 `type(actual) is float` 失敗：AssertionError。
> 10. 3，也就是 `(5-1)-1`；從第一個運算子切開會算成 `5-(1-1)` = 5。

> [!tip] Claude 補充：本章出現的錯誤類型
> | 錯誤 | 本章的例子 |
> | --- | --- |
> | `AttributeError` | 屬性還沒建立就讀：`side = side` 之後讀 `self.side`；沒呼叫 set_speed 就讀 speed；沒呼叫 get_string 就 print_string；子類別沒呼叫 `super().__init__`；整條繼承鏈都沒有的方法 |
> | `TypeError` | 定義方法忘了 self；`Patient("Joey")` 少一個引數；`__init__` 拼錯成 `__int__`；`super().__init__(side)` 少 height；`super().__init__(self, …)` 多一個；distance_km 收到字串或布林 |
> | `NameError` | area 裡直接寫 side |
> | `UnboundLocalError` | 函式裡 `total = total + 1`；方法裡 `km += step` |
> | `ValueError` | 負的分鐘數；原題計算機遇到超出規格的 `2*3` |
> | `ZeroDivisionError` | 擴充的計算機算 `1/0` |
> | `AssertionError` | `//` 版的 distance_km 沒通過 `type(actual) is float` |
>
> 沒有錯誤訊息、結果卻錯的 logic error 更要小心：`b = Meter(a.km)` 以為是同一個里程表（印 `5 8`）；類別屬性的 list 被所有實例共用；`a = Car` 少了括號，a 指向類別；upper() 的結果沒有寫回；計算機從第一個運算子切開（算成 −6）。
