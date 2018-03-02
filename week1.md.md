# 課程評分
* 考慮期中會再筆試
* 期中重點：編譯器生成理論

# 雜記
* 高階語言 -> 中介語言/中間碼/Object file -> 組合語言 -> 機器碼
* Compiler(編譯器)
    * 功能 : H.L. Language/Operating Sys. -> Virtual Machine
    * H.L. Language : High-Level Language
* VM Translator
    * 功能 : Virtual Machine -> Assembly Language
* Assembler(組譯器)
    * 功能 : Assembly Language -> Machine Language
    * 老師 : 組譯器沒有很難，但你要對程式很熟
* 編譯式語言 : C, C#, C++, Java (JS並不是)
    * 註 : JS 為解譯式語言
    * C 語言編譯完能直接在機器上跑
    * Java 編譯完跑在模擬機上
    * Go : 專門用來當伺服器上的語言，編譯後會直接變成機器碼，速度跟 C 一樣快
* Vue.js 要搭配 Web Pack，會更好用
    * `vue init webpack <專案名稱>` : 會自動生成單元測試等等的檔案，只需要修改框架內的內容即可，非常方便
* Docker : 虛擬機，速度接近原生(100%)，但目前只有支援 Linux
* [創作共用電子書：語言處理技術](https://www.slideshare.net/ccckmit/ss-15898210)
* C 語言誕生於 Unicode 之前，因此對它的支援度不好
* 剖析(parse) : 將原始的句子轉換成生成樹