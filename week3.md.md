# 正規表達式
* lexerRegex.js 程式碼中有一段正規表達式
```js
// 本來應該用 .*? 來比對 /*...*/ 註解的，但 javascript 的 . 並不包含 \n, 因此用 \s\S 代替 . 就可以了。
var re = /(\/\*[\s\S]*?\*\/)|(\/\/.*\r?\n)|(\d+)|([a-zA-Z]\w*)|(\r?\n)|(.)/gm; // *?, +? non greedy, m for multiline
```
* `/(\/\*[\s\S]*?\*\/)` : 比對 `/*...*/` 註解
* `(\/\/.*\r?\n)` : 比對 `//...` 註解
* `(\d+)` : 比對數字，可出現一次或多次
* `([a-zA-Z]\w*)` : 比對變數名稱，「英文字母（大小寫都有）」搭配「數字、字母或底線」
* `(\r?\n)` : 比對換行
    * 只有 Windows 系統下會有這個問題，Unix 系統下換行採用 `\n`
* `(.)` : 未知
* `\gm` : 請見下方詳解

### 正規表達式常用符號
* `\`(backslash, 跳脫字元) : 避開特殊字元
* 比對⋯⋯
    * `^` : 比對起始位置
    * `$` : 比對結束位置
    * `.` : 比對任何字元(單一個字元)
* 以下三者變大寫代表相反，如 `\S` 代表比對非空白字元
    * `\s` : 空白字元
    * `\d` : 數字
    * `\w` : 數字、字母或底線
* 其它常用符號
    * `\t` : 定位字元(Tab)
    * `\r` : carriage return
    * `\n` : 換行
* 然後裡面的 r?, d+, w* 的符號是差在出現次數
    * `?` : 零或一次 (if)
    * `*` : 零或多次 (while)
    * `+` : 一或多次
* `\gm` : g = global , m = multiline
    * g : 可比對多個符合的結果，預設是找到一個就停止
    * m : 讓每一行都有字首和字尾，詳情請看下面範例
    * i（補充） : 不分大小寫比對
```js
// m modifier 的功用
/*
text 的內容相當於：
what
is
it
*/

var text = "what\r\nis\r\nit";

// 情況 1：沒加 m modifier 時，內容不會換行，因此只比對到一組字尾 t
var reg1 = /t$/g; // $ 符號代表比對最後一個字元
var m1 = text.match(reg1);
var l1 = m1.length
console.log(l1) // 1
/*
whatisi"t"
*/

// 情況 2：有加 m modifier 時，內容會換行，因此比對到兩組字尾 t
var reg2 = /t$/gm;
var m2 = text.match(reg2);
var l2 = m2.length
console.log(l2) // 2
/*
wha"t"
is
i"t"
*/
```
* 參考：[正規表示式 Regular Expression | 就是愛程式](https://atedev.wordpress.com/2007/11/23/%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%A4%BA%E5%BC%8F-regular-expression/)
* `\gm` 參考：[[Regular Expression][modifiers] 最後面的 i, g, m 意思 | 簡單 Coding - 點部落](https://dotblogs.com.tw/jgame2012/2016/02/27/150013)

# 雜記
* [系統程式 -- 第 1 章](https://www.slideshare.net/ccckmit/1-73472884)
* 編譯器核心：語法理論
* lexer：剖析前的前置動作，先取出其中的詞彙
* ![](media/rfVKKPyXMTVD4hSAT0JK3yFD.jpg)
* ![](media/JhFXH8a0UU7UgBC5CeY8JAgf.jpg)