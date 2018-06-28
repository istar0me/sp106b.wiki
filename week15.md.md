# 競爭情況(Race Condition)
* 前提：只會發生在多工的作業系統底下
* 定義
    1. 兩個（或多個）Thread 修改同一個變數時，可能會造成變數的值產生錯誤
    2. 兩個 Thread 在競爭同一個變數的寫入權
* 發生場景：多核處理器 or 單核多線程處理器
* 發生原因：一行高階語言經過轉換後，可能會變成多行機器碼。若執行到一半時線程被切換，就可能會發生競爭情況

### 解決方法
1. Mutex（互斥鎖）
* ![](./media/Mutex_differtiate.png)
* 左方為原本的版本，右方為採用 Mutex 的版本

2. [Lamport麵包店算法 - Wikiwand](http://www.wikiwand.com/zh-tw/Lamport%E9%9D%A2%E5%8C%85%E5%BA%97%E7%AE%97%E6%B3%95)
* 參考：[競爭情況的C語言範例 – 程式人月刊 – Medium](https://medium.com/%E7%A8%8B%E5%BC%8F%E4%BA%BA%E6%9C%88%E5%88%8A/%E7%AB%B6%E7%88%AD%E6%83%85%E6%B3%81%E7%9A%84c%E8%AA%9E%E8%A8%80%E7%AF%84%E4%BE%8B-1a88df31c20e)

### 為什麼有 Thread ？
1. 因為不同的 Process 間切換成本較大，須將資料完整保存到 __ 才能切換
2. Process 間不能共用變數，只能以共用記憶體的方式，但有些限制

# 雜記
* 作業系統優點：
    * 能呼叫外部程式
    * 能做多工處理
    * 能夠用 Ctrl + C 來 absort process
* 不同 Process 間無法共用變數（除非有特別的設計方法）
* 但 Thread 能共用資料
* Process 能同時擁有多個 Thread，而其本身也是 Thread