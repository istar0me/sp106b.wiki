
* 課程規劃：[lecture · cccnqu/sp106b Wiki · GitHub](https://github.com/cccnqu/sp106b/wiki/lecture)
* 期中考試，期末預計看專案
    * 如果期末大家的基礎不夠，可能會變成筆試
* `Exp = T ([+-] T)?` 的 ? 代表可出現或不可出現
    * 與正規表達式相關
    * 若改成星號(*)代表重複 0 次以上；加號(+)代表重複 1 次以上
* [專為中學生寫的 C 語言程式書 >> 前言](https://mdbookspace.com/view/c/)
* 開發程式最好不要依賴 IDE，最好熟悉 GCC 的指令
* 現在也可考慮 LLVM，蘋果主導的 C 語言編譯器
* C99 後的能在 for 迴圈的第一個 argument 中定義
```C
#include <stdio.h>

int main() {
  int i, sum=0; // C99 後的能在 for 迴圈的第一個 argument 中定義
  for (i=1;i<=10;i++) { // 如能改成 for(int i=1;...)
    sum = sum + i;
    printf("i=%d sum=%d\n", i, sum);
  }    
}
```
* 注意 C 語言中陣列使用大括號（{}），並非中括號（[]）
```C
int a[]={1,6,2,5,3,6,1};
```
* 不會造成「緩衝區溢位」的程式
```C
#include <stdio.h>

int main() {
  char input[6]; // 注意，這裡必須宣告 6=5+1，因為還有結束字元 \0。
  scanf("%5s", input); // %5s 代表只能放 5 個字元，再多會被切掉
  printf("Your input : %s", input);
}
```
* C 語言沒有物件導向，但有一種結構（Struct）的組織模式