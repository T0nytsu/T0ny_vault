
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

---
