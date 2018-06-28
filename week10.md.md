# 雜記
* `0b000` 代表 binary 的 000
```js
var dtable = {
  ""   :0b000,
  "M"  :0b001,
  "D"  :0b010,
  "MD" :0b011,
  "A"  :0b100,
  "AM" :0b101,
  "AD" :0b110,
  "AMD":0b111
}
```
* 框中的部分，在字典中能夠省略
    * ![](media/cTable_spaceArea.png)
* big ending v.s. little ending
    * 最後一個數字是最大還是最小
* C 語言中不能用正規表達式，但能用一個 sscanf 的方法
* 正規表達式中的 `^` 有兩種用法：
    * 一般來說代表字串開頭
        * 如 `^\(` 代表 `(` 開頭
    * 在中括號中代表不包含
        * 如`[^\)]` : 不包含 `)`
* RegExp.$n : n 代表第幾個括號內的內容
    * RegExp.$0 // 最外面的大框框，`(/^((([AMD]*)=)?([AMD01\+\-\&\|\!]*))(;(\w*))?$/))`
    * d:RegExp.$3 // ([AMD]*)
    * c:RegExp.$4 // ([AMD01\+\-\&\|\!]*)
    * j:RegExp.$6 // (\w*))?
```js
  } else if (line.match(/^((([AMD]*)=)?([AMD01\+\-\&\|\!]*))(;(\w*))?$/)) {
    return { type:"C", c:RegExp.$4, d:RegExp.$3, j:RegExp.$6 }
```
* js 沒區分整數與浮點數
    * return 0b111<<13|cx<<6|d<<3|j;
* num.toString(radix)
```js
// 將 15 轉成八進位
var num = 15
n = num.toString(8) // n = 17
```
* intToStr(num: any, size: any, radix: any): string // 註 : 並非標準語法，而是老師新增的函數
    * size : 長度
    * radix : 基數/進位制
```js
// 008:0000000000000010 @2
c.log("%s:%s %s", intToStr(i+1, 3, 10), intToStr(code, 16, 2),  lines[i]);
```