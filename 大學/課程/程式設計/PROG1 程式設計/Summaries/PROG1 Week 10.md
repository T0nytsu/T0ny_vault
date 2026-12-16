**函式定義與呼叫的錯誤**（常見的錯誤）：

> [!example] 範例：參數順序錯誤
> ```python
> def f(x, y = 10,z):
>     x=x*y
>     return x
> ```
> 此例中：有初始值的變數要放再沒有初始值的變數之後否則會出現錯誤。

> [!solution]- Claude 執行
> ```text
> SyntaxError: parameter without a default follows parameter with a default
> ```
> 一般位置參數中，無預設值的參數不能排在有預設值參數之後；`def f(x,y=10,z):` 造成 `SyntaxError`。

