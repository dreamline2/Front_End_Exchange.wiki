## 前言
Git 是一套版本控制系統，相較於以往不同的是「分散式」的版本控制，可讓每台電腦都有自己的版本控制，不易出現檔案壞了要還原不能還原的困境，因為基本上所有電腦都有備份。簡而言之就像是玩遊戲會儲存很多的紀錄一樣，寫程式或要完成很大的專案以及協同合作等等都會需要記錄彼此檔案變動的狀況，依循檔案紀錄的狀況便開始有了版本一版本二版本三等各式版本，將這些版本記錄儲存便稱為版本控制系統，有需要時即可做還原的動作。

## 安裝
Tortoisesvn 是一個 git 小工具，可方便看哪些檔案有更動過，基本上用 Commit 就好了，其他用了會幫你多加一些不必要的東西。

Google 輸入 keyword 就可以找到。
## 常用指令(陸續更新)
git init：Comment line 下切到你的目錄底下初始化一個 Repository，它會自動幫你建立.git目錄去記錄，Commit也是記錄在這裡。

git clone https://github.com/dreamline2/Front_End_Exchange.git：從遠端複製一整包遠端檔案下來。
 
git pull：從 Remote 端拉下檔案，但會依照你最後一次 Commit 的狀態作 Merge ，如果檔案被刪除 Pull 也不會有那個檔案。

git push：從 Local 端發布檔案到 Remote 端的 Master。

git push origin `branchName`: local branch push remote。

git branch -d `branchName`: 刪除 branc，若沒有merge會提醒你。

git branch -D `branchName`: 直接刪除 branch，不管你有沒有merge。

git checkout -b `branchName`:新增一個branch，並直接切換到此branch。

git status：看目前 Local repository 的狀態，哪些是修改過的，哪些是新加入的檔案等等。

git checkout：換到別的分支。

git checkout _file_：針對你要checkout _file_ 回到上一次commit的狀態，單一檔案。

git checkout -f：清除所有修改過的檔案回到上次commit狀態。

git add -i：互動模式有一些功能，最常用的是 update 跟 untrack ，將檔案 stage 跟 track 。

git log：似乎可以看到過去的 Commit 狀況，使用方式還在調查。(註解1)

git merge：如果不是在 master 盡量用 merge ，若在 master 可改用 pull 。

git fetch：調查中。

git stash：是說把進行到一半的工作不 Commit 但先進行暫存(commit = 工作到一個段落再提交)，詳細用法調查中。

git reset head：讓你回到上一次 Commit 的狀態。(head 的意思還不甚了解:補充 註解2)。

git submodule init：每次 clone 下來之後，需要執行一次。

git submodule update：init 之後要重新 update。 

git add -A stages All

git add . stages new and modified, without deleted

git add -u stages modified and deleted, without new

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

簡易完整開發流程
---

一次完整的開發流程

1.git pull 拉下遠端最新的檔案

2.最新的版本，新增修改自己的檔案

3.git add . 讓檔案被git準備好

4.git commit -m “message” 提交你這次修改的東西給local git

5.git push 推上遠端此次commit的檔案

http://gogojimmy.net/2012/01/17/how-to-use-git-1-git-basic/

Git knowhow
---
### submodule pull
如果有開branch並切換到此branch就會岔開與主幹分離，
所以這時下pull會只拉此remote branch下來，
也就是說pull是平行化的拉自己遠端的東西下來，
如果要在別的branch要拉master的資料下來就，
需要使用git pull origin master(git pull <remote> <branch>)，
所以當有專案有維護git submodule時，
切換branch都需要git submodule update， 
一旦submodule有更動每個都要手動在拉一次。

### pull 時會自動 merge
pull時如果已有人更動同部分檔案，則pull之後會自動幫你merge，
看有沒有衝突，有衝突會出現conflict，
若無衝突會進入vim模式要你寫此次auto merge的訊息，
想要結束的話直接輸入`:wq`

### branch push remote 
master `git push` 沒有將branch push remote
是不是要在branch下指令`git push`才會上傳local branch?
待佐證 

### submodule update 
`You need to run this command from the toplevel of the working tree.`
你需要下這個指令在根目錄

### 如何將 git 上傳到 github
cmd 下指令 git remote add origin git@github.com: `account_name` / `repo_name.git`

http://coding.memory-forest.com/%E5%A6%82%E4%BD%95%E7%94%A8git-%E5%B0%87%E5%8E%9F%E5%A7%8B%E7%A2%BC%E4%B8%8A%E5%82%B3%E8%87%B3-github.html


### 如何更改新的 remote url
git remote set-url origin git@github.com:dreamline2/jQuery-tinyMap

http://gitref.org/remotes/


參考資料
---
* http://www-cs-students.stanford.edu/~blynn/gitmagic/intl/zh_tw/index.html
* http://www.cna.ccu.edu.tw/wp-content/uploads/2013/04/git_reference.pdf