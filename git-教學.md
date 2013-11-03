# Git 基本操作

## 前言
* 使用 command line, 不要信任 GUI 工具 (GUI會做你不知道的事)
* 隨時使用 `git status` (`pull`, `merge`, `commit` ...前 記得 `git status`, 錯誤早發現能夠早處理, 免得在歧途越走越遠)
* git 使用方式博大精深, 這裡只列出最不會出錯, 錯了找得到人救的方法. 人的冒險精神是任何事阻擋不了的, 但最好要有自救的能力再去冒險. 免得要出動救難大隊 
* 使用GitX 等工具來監看 git 情況
* 盡量保持 repo 乾淨的情況 (`git status` 後什麼都沒有)
* `git submodule` 相關的指令都必須在 repo root (Tagtoo資料夾下才能夠執行)

像這樣!!
```
Sylvia@Sylvias-MacBook-Air ~/T/t/adex> git status 
# On branch adselect2
nothing to commit (working directory clean)
```

## 開始使用 tagtoo 的 repo `git clone`
```
git clone https://github.com/lucemia/Tagtoo.git
cd tagtoo
git submodule init
git submodule update
```
### 說明
我們有使用 submodule, `git clone`下來的code只會包含submodule 的reference, 不會包含內容
因此沒做 `git submodule init` 與 `git submodule update` 的話拿到的會是空資料夾.
如果 `git submodule init` or `git submodule update` 時出現權限錯誤, 請洽 @lucemia

## 提交更動 `git commit`, `git push`
```
# 新增要提交的檔案或資料夾
git add [file_path/folder_path]
...
# 移除要提交的檔案或資料夾
git rm [file_path/folder_path]
...
# 確定一下內容是否正確
git status 
...
# 提交
git commit -m "這次更動的內容"

# 取得別人的更動 (請見git pull的說明)
git pull
# 修正 conflict 
... 

# 上傳更動
git push
```

### 說明
修改的過程如果發生意外地處理方式:
* 還沒有`git commit` 想放棄改過的程式碼: 
  - 想刪除所有的更動 `git checkout -f`
  - 想刪除特定檔案或資料夾內的更動 `git checkout -f [file_path]`
* 已經`git commit` 但想重來: 
  - `git reset` 將commit 全部取消, 但不更動檔案
* 已經 `git commit` 並且已 `git push` 但想重來: 
  - 請洽公司資深工程師 @lucemia @flowlin

## 取得更新 `git pull`

```
git status
# 做一些更新前需要的調整...

git pull 
# 切換到 repo 的 root (submodule 需要在root才能作用)
git submodule init 
git submodule update

git status
# 做一些更新後需要的調整...
```

### 說明
在更新之前, 記得先用 git status先看看repo的情況. 成功更新後記得更新 `submodule`
使用 status 後會看到幾種情況
* repo is clean
  - 安全,不用做任何事, 直接 `git pull`吧
* repo 有未commit的變更 (按順序)
  - 提交需要的變更: (使用 `git add`, `git commit` 將目前已經完成的部分提交上去)
  - 放棄不需要的變更: (使用 `git checkout` 將不希望更動的檔案還原回去)
  - 暫緩處理未完成的東西: (如果有些檔案改掉一半, 使用 `git stash` 將這些修改收藏起來, 等到 `git pull` 完成後 再用 `git stash apply` 還原)
* repo 有 Untracked files
  - untracked file 有時候會產生 conflict error 與 tree conflict error (不一定會發生, 建議把要用的檔案 commit, 可以用 `git clean -df` 清除所有不要的檔案和資料夾)

這樣子可以減少不必要的 merge failed, 在更新之後, 記得處理 merge conflict.
TODO: 補 example

## 分支`git branch` 
```
# 列出local 有的 branch
git branch -l
# 列出remote 有的 branch
git branch -r

# 新增local branch, 不要local或 remote已經有同名的branch
git branch [bracn_name]

# 切換 branch
git checkout [branch_name]
# 更動submodule
git submodule update

# 在branch 內開發
git add OOXX
git commit OOXX
git push

# 回到master (主branch)
git checkout master
```

### 說明
branch 是git 最強大的功能之一, 應該多多利用, 當有以下的情況,建議使用branch
* 修改需要花一點時間才能完成
* 實驗性的開發
* 需要與同伴合作開發新功能

開branch 時的注意事項:
* 不要開同名的branch (local, remote都不要)
* branch名稱交代目的 (如 `new_ad_server`)

切換branch 時的注意事項
* `git checkout branch` 時會更動submodule 的reference, 但不會更動其內容, 因此要`git submodule update` 才會得到正確的版本


## 協同工作 `git branch` 

```
# 如果需要和別人協同工作, 需要將branch 推成 remote brach
# User A

# 切換到branch 中
git checkout [branch_name]
# 將branch 推倒 remote (第一次才需要, 之後只要git push)
git push origin [branch_name]

...

# User B

# 更新, 此時會收到更新資訊
git pull

# 切換到 branch
git checkout [branch_name] 
```

### 說明
在branch 內使用 git push origin [branch_name] 可以將branch 傳到網路上, 
其他人在 `git pull` 以後會收到此remote branch更新的資訊, 之後的使用就如同原本在 master branch 一樣

## 合併分支 `git merge`

```
# Case1, 將master的更新合併到目前的branch, 避免差距越來越大
# 更新 master
git checkout master
git pull
git submodule init
git submodule update

# 將master 的更新merge 進去
git checkout [branch_name]
git merge master

# 將merge 結果儲存起來
git push

# Case2, branch 開發完成, 將更動合併回 master
# 更新 branch
git checkout [branch_name]
git pull
git submodule init
git submodule update

# 將 branch 的更新 merge 進去
git checkout master
git merge [branch_name]

# 測試

# 將merge 結果儲存起來
git push

# 如果branch 已經不用了, 就把它刪掉
# 刪除 remote branch
git push origin :[branch_name]
# 刪除 local branch
git branch -d [branch_name]
```

### 說明
兩種情況下會使用到 `git merge`, 讓branch 取得 master上的更新 (master->branch), 與將branch開發結果整合進 master (branch->master)
* (master->branch) branch 應該常merge master 的更動(如一周一次), 能夠讓branch 的內容不會相差太大. 
* (branch->master) 需要經過測試與整合, 請確保由資深工程師來進行或從旁指導 (@zouber, @lucemia, @flowlin)
* 不要使用 git pull origin master 進行 merge, 會有很多可能錯誤

## 子模組 `git submodule`
**新人先不要用**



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