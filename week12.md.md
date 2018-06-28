# C 語言
* [C · cccnqu/sp106b Wiki](https://github.com/cccnqu/sp106b/wiki/C)

### 從 JS 轉到 C 語言注意事項
* 變數、參數、傳回值記得加上型態

### 巨集(Marco)
* define 比較快速
* 能改善把__丟到堆疊(Stack)的時間

### 陣列與指標的關係
* 指標儲存的是位址（指標的內容就是位址，而非數字、布林值等等）
* `&c` : 取 c 的位址
* C 語言參數傳遞都傳值，連指標也是傳值

### 引用檔
* 應該把函數原型寫在`.h`檔案內，而非直接寫在程式本身

### C/C++ 語言新手十三誡
* [C/C++ 語言新手十三誡 -- Ver. 2016 - 看板 C_and_CPP - 批踢踢實業坊](https://www.ptt.cc/bbs/C_and_CPP/M.1465304337.A.9F2.html)
* 如果做 malloc 後沒有 free，會導致記憶體漏洞

# 嵌入式系統
* 現在寫嵌入式系統的程式不需要寫底層
* 儘管現在不太需要碰到底層，但底層會很大地影響上層的效能
* C 語言的底層：組合語言、機器碼
* 記憶體映射輸出都要加 volatile（揮發性）

### 中斷與切換
* NAND2tetris 沒有中斷的機制，而是不斷輪詢(poll)

# 雜記
* typescript : 為 JS 強制加上型態（變成強型態）
    * 有加型態比較不容易產生 Bug
* 引用防護
    * `ifndef` : if not defind
* BSS 段：通常是指用來存放程序中未初始化的全局變量的一塊內存區域
    * BSS = Block Started by Symbol