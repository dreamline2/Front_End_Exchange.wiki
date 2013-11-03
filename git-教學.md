# Git 使用心得
這邊聚集了很多先烈自己去嘗試換得的經驗, 希望各位新手看看知道就好, 不要自己手癢又去幹一樣的事情

* 何謂"Fork"
![fork](http://zouber.founder.webfactional.com/fork.png)
簡言之就是"複製這個repository, 然後基於這個副本新開一個repository, 這個新repository 的所有權屬於你"
若repository 本身是隱私的, 那fork 出來的repository 還是隱私的(成員預設同本來的repository), 但你可以決定要新增或刪除任何人
詳細說明請參考下列連結 http://stackoverflow.com/questions/6286571/git-fork-is-git-clone

* 千萬不要block 建勳(lucemia)
![block_user](http://zouber.founder.webfactional.com/block_user.png)
由於建勳是 Tagtoo repository 的建立者, 經過一些先烈的測試, 如果block 他的話, 你會被踢出任何他開啟的repository, 也就是你將無法再參與Tagtoo 的開發...

* 如何刪除一個 repository?
如果你是專案的管理者, 那麼應該會看到"Settings" 這個選項, 點下去
![Settings](http://zouber.founder.webfactional.com/Settings.png)

接著捲到"Danger Zone" 這個區塊
然後你會看到一個按鈕 "Delete this repository"
![danger_zone](http://zouber.founder.webfactional.com/danger_zone.png)

因為刪除就無法復原, 所以, 他會像發射核彈似的小心翼翼, 要求你輸入此專案的名稱以確認你要刪除
![make sure](http://zouber.founder.webfactional.com/sure.png)

直到你輸入正確的repository 名稱, 刪除按鈕才會 highlight 代表你才可以點
![sure-1](http://zouber.founder.webfactional.com/sure-1.png)

點下去後, 你的repository 就會被刪除

# Git 
## 前言
Git 是一套版本控制系統，相較於以往不同的是「分散式」的版本控制，可讓每台電腦都有自己的版本控制，不易出現檔案壞了要還原不能還原的困境，因為基本上所有電腦都有備份。簡而言之就像是玩遊戲會儲存很多的紀錄一樣，寫程式或要完成很大的專案以及協同合作等等都會需要記錄彼此檔案變動的狀況，依循檔案紀錄的狀況便開始有了版本一版本二版本三等各式版本，將這些版本記錄儲存便稱為版本控制系統，有需要時即可做還原的動作。

## 安裝
Tortoisesvn 是一個 git 小工具，可方便看哪些檔案有更動過，基本上用 Commit 就好了，其他用了會幫你多加一些不必要的東西。

Google 輸入 keyword 就可以找到。
## 常用指令(陸續更新)
git init：Comment line 下切到你的目錄底下初始化一個 Repository，它會自動幫你建立.git目錄去記錄，Commit也是記錄在這裡。

git clone https://github.com/lucemia/Tagtoo.git ：從遠端複製一整包 Tagtoo 檔案下來。
 
git pull：從 Remote 端拉下檔案，但會依照你最後一次 Commit 的狀態作 Merge ，如果檔案被刪除 Pull 也不會有那個檔案。

git push：從 Local 端發布檔案到 Remote 端的 Master。

git status：看目前 Local repository 的狀態，哪些是修改過的，哪些是新加入的檔案等等。

git checkout：換到別的分支。

git add -i：互動模式有一些功能，最常用的是 update 跟 untrack ，將檔案 stage 跟 track 。

git log：似乎可以看到過去的 Commit 狀況，使用方式還在調查。(註解1)

git merge：如果不是在 master 盡量用 merge ，若在 master 可改用 pull 。

git fetch：調查中。

git stash：是說把進行到一半的工作不 Commit 但先進行暫存(commit = 工作到一個段落再提交)，詳細用法調查中。

git reset head：讓你回到上一次 Commit 的狀態。(head 的意思還不甚了解:補充 註解2)。

git submodule init：每次 clone 下來之後，需要執行一次。

git submodule update：init 之後要重新 update。 

## Status
Git 有三種表示檔案狀態：已提交(committed)、已修改(modified)及已暫存(staged)。

1.已提交(committed)：表示會將記錄存到 git 目錄底下，已存到本地資料庫，等待發布到遠端。

2.已修改(modified)：表示修改過檔案，需要重新 update 變成已暫存狀態。

3.已暫存(staged)：表示會以快照的方式保存已修改的檔案，等待 Pull 的時候進行比對跟 Merge。

## Untrack
另外還有一種是新加入檔案到你的 local repository 會變成未追蹤(untrack)狀態
如果要追蹤，在 Command line 下 git add -i -> 4 -> * 

## Reference
好麻煩：http://gogojimmy.net/2012/01/17/how-to-use-git-1-git-basic/

git：http://git-scm.com/book/zh-tw/%E9%96%8B%E5%A7%8B-Git-%E5%9F%BA%E7%A4%8E%E8%A6%81%E9%BB%9E

git 無法做 pull / push 時的解決方法：http://wildjcrt.pixnet.net/blog/post/26530050-git-%E7%84%A1%E6%B3%95%E5%81%9A-pull---push-%E6%99%82%E7%9A%84%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95

版本控制系統：http://ihower.tw/git/vcs.html

Git的基本概念：http://suiaing.wordpress.com/2010/04/13/git%E7%9A%84%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5/
## Command line 小技巧
cd ..：回上一層目錄
cd - :回上次工作目錄

註解
---

1. git log 可以list當前branch的commit log, 會有log msg & commit hash
   git log file 會list 有更動到該file的commit log

2. HEAD 指的是在commit的指標..就像editor的cursor一樣, 指向你當前的commit log的!!(所以git reset HEAD 是把log還原到最後   一次commit 的狀態
3. warning:LF will be replaced by CRLF 
似乎是會幫你自動轉字元，因為linux與window不同
一般狀況下都建議關掉 git config core.autocrlf false


http://gogojimmy.net/2012/01/17/how-to-use-git-1-git-basic/