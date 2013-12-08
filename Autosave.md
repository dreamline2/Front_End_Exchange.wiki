#前言
> 一般前端開發常會在開發者工具裡面做修改去看及時的效果，例如修改css看效果或js下斷點，更動過後此時要將更動的程式碼在貼到你的文字編輯器再存檔，而這個工具可以幫你用node.js建立一個server，去解析url檔案的位置並把在開發者工具修改過的更動覆寫，那為何要安裝google extension?原因是要透過插件將更動過的檔案告訴server說哪寫檔案更動，更動哪些部分在叫server處理並儲存。

#安裝流程
Step1.安裝google extension。

![2013-12-06 11 10 50](https://f.cloud.github.com/assets/4657845/1689578/2846ca80-5e26-11e3-8515-a0ca191a83f1.png)

Step2.安裝node.js裡面有[npm](https://github.com/dreamline2/Front_End_Exchange/wiki/npm)，可執行`npm install -g autosave`進行安裝，如果有error要加個sudo打開權限。
* [node.js安裝連結](http://nodejs.org/download/)

![2013-12-06 11 37 07](https://f.cloud.github.com/assets/4657845/1689620/c10bbeb4-5e27-11e3-9ff8-8e8b0c23b723.png)

Step3.使用上打開node.js server(打開terminal or cmd 輸入`autosave`即可)，之後直接在網頁上修改外連檔server會直接去偵測local端的file路徑，遠端的應該沒辦法我猜的xd。
![2013-12-06 11 26 53](https://f.cloud.github.com/assets/4657845/1689579/45212402-5e26-11e3-9465-8aa101ddba0b.png)

Step4.`ctrl+c`可結束Autosave server。
#優缺點
###Strengths:
1.如果是已純css和js做開發可以節省開發時間
###Weaknesses:
1.目前開發方式不是直接用純css和js (ex: sass, scss or 其他方式)，而是有經過編譯器 (compiled) 轉成css和js，開發上有不便，實用性還得再擴增。

#參考資料
* [官方連結_github](https://github.com/NV/chrome-devtools-autosave-server/blob/master/README.mdown)
* [泰瑞安裝參考](http://webdesign.tutsplus.com/tutorials/applications/quick-tip-on-the-fly-editing-with-devtools-autosave/)
* [sudo 管理權限指令](http://note.drx.tw/2008/01/linuxsudo.html)
* [curl linux 爬網頁指令]( http://blog.masterstudio101.com/2013/05/12/cURL%20%E6%8C%87%E4%BB%A4%E6%95%99%E5%AD%B8%20(cURL%20command%20how-to) )