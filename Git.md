Git 版本控制系統(3) 還沒push 前可以做的事

`git reset HEAD^` 就會回到前一版本(一個^表示是前一版)，並把其中的 changes 繼續留在 working tree 中。適合發現前一次 commit 有問題或是想要修改 commit log，可以修改後再重新 commit。

# Installation

安裝 [git-for-windows](https://git-for-windows.github.io/)  

[Generating an SSH key](https://help.github.com/articles/generating-an-ssh-key/)
[generate a new SSH key.](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

Open Git Bash. `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

成功的話在.ssh下會生成 id_rsa, id_rsa.pub

`C:\Users\USER\.ssh `  
`id_rsa` private key  
`id_rsa.pub`  public key  

`id_rsa.pub內容` 加入GitHub中 Personal Settings / SSH and GPG keys / New SSH key

clone新專案 新增授權 `known_hosts` 成功專案正確下載


# Usage

通常我們提交git的時候都是
```
git add .
git commit -m "some str"
git push
```

這三步，而實際上，你只需要兩條命令就夠了，除非有新的文件要被添加進去。
```
git commit -am "some str"
git push
```


# TortoiseGit 
```
C:\Users\USER\git-test (master)
λ git commit

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
```

`git push`  


[設定SSH連接](https://backlogtool.com/git-guide/tw/reference/ssh.html#sec1)  
當TortoiseGit安裝完之後就可以在裡面找到Puttygen，這是建立金鑰的工具。


sshkey的id__rsa在Windows下的TortoiseGit沒法直接用，
得先用PuTTY轉成ppk格式；方法如下：
> 開啟TortoiseGit內附的PuTTY KeyGen程式；  
點選 Actions :: Load an existing private key file :: Load  
選擇原本的id__rsa檔案；  
載入成功後，點選 Actions :: Save the generated key :: Save private key  
儲存成id__rsa.ppk；完成收工。  

### Tortoisegit 

How do I tell Git for Windows where to find my private RSA key?  
You can specify the Key Location for Tortoisegit the following way:  
Open an Explorer Window.   
Open the Contextmenu and Navigate `TortoiseGit > Settings`  
In the now opened window Navigate to `Git > Remote`  
Set the Path to your Putty Key in the corresponding Input Box. `load privatekey.ppk`  

### .git

config
```
[remote "origin"]
	url = git@github.com:JacobHsu/git-test.git
	fetch = +refs/heads/*:refs/remotes/origin/*
	puttykeyfile = C:\\Users\\USER\\git\\privatekey.ppk
```

> url = https://github.com/JacobHsu/git-test.git 此會詢問帳密

[連猴子都能懂的Git入門指南](https://backlogtool.com/git-guide/tw/intro/intro2_1.html)  
[30 天精通 Git 版本控管](http://ithelp.ithome.com.tw/articles/10132333)  
[First Aid Git](http://firstaidgit.io/)  集合了很多經常被問到的Git問題  

[Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)
# [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)
![a-successful-git-branching-model](http://nvie.com/img/git-model@2x.png)


[主要分支](https://ihower.tw/blog/archives/5140)  
* master: 永遠處在 production-ready 狀態
* develop: 最新的下次發佈開發狀態

[git-flow-cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/)  

[Adding an existing project to GitHub using the command line](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)

`git init`

.git config
```
[core]
	repositoryformatversion = 0
	filemode = false
	bare = false
	logallrefupdates = true
	symlinks = false
	ignorecase = true
	hideDotFiles = dotGitOnly
```

Create a new repository on GitHub. repo

```
[remote "origin"]
	url = git@github.com:JacobHsu/xxx-xxx.git
	fetch = +refs/heads/*:refs/remotes/origin/*
	puttykeyfile = C:\\xxxx\\yourkey.ppk
[branch "master"]
	remote = origin
	merge = refs/heads/master
```



加入 `.gitignore` 中來讓 Git 忽略他們

`git branch` 列出目前有那些 branch 以及目前在那個 branch  
`git branch <new_branch_name>` 建立本地 local branch  
`git checkout <branch_name>` 切換 branch   

fatal: Not a valid object name: 'master'   
要先commit一些東西,否則master是不存在的

[連猴子都能懂的Git入門指南](https://backlogtool.com/git-guide/tw/intro/intro1_1.html)

回復至最近一次commit
`$ git reset --hard HEAD`

只是要回復且不要commit 可以加 -n or --no-commit 
`$ git revert -n commit_name`


退版
TortoiseGit / show log / Reset current branch "master" to this "pick pre commit"


# Samples

`git clone git@github.com:JacobHsu/Project.git`    
`cd Project\`   
`git branch develop`    
`git checkout develop`   
`git status`    


###TortoiseGit连接github不用每次输入用户名和密码的方法

GitHub入門 [Part.2 工具安裝與環境配置](http://pulipuli.blogspot.tw/2013/02/github-part2.html)

C:\Users\Administrator .gitconfig

每次git clone 和push 都要输入用户名和密码。虽然安全，但在本机上每次都输有些麻烦，如何记住用户名和密码呢？

当你配置好git后，在C:\Users\Administrator 目录下有一个  .gitconfig 的文件，里面会有你先前配好的name 和email，只需在下面加一行
[credential] 
     helper = store 
 
下次再输入用户名 和密码 时，git就会记住，从而在在C:\Users\Administrator\ 目录下形成一个  .git-credentials 文件，里面就是保存的你的用户名和密码（注意是明文存储！！！）。

这样以后再连接时，就不用再输入用户名和密码了！

[Where does git config --global get written to?   ](http://stackoverflow.com/questions/2114111/where-does-git-config-global-get-written-to) 


Stash
---

```git
git stash list
git status
git rebase develop
git pull   (pull = fetch + merge)  
git commit -a
git rebase --continue
git rebase --skip
git st
git stash list
git stash drop
```


還原   
`git branch -D develop`   
`git checkout -b develop origin/develop`   
切回 yourbranch繼續coding
git checkout -b (branch名稱)


強制恢復到上一版本  
`$ git reset --hard HEAD~1`  

[30分钟Git命令入门](http://www.codeceo.com/article/git-30-miniute.html)

### [儲藏 (Stashing)] (https://git-scm.com/book/zh-tw/v1/Git-%E5%B7%A5%E5%85%B7-%E5%84%B2%E8%97%8F-Stashing)  

`$ git stash save --include-untracked`    
`$ git stash list `   
`$ git stash apply `  


### Changing git commit message after push

`git commit --amend -m "New commit message"`  
`git push --force origin <BRANCH-NAME>`  
