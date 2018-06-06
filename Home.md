
[Explore GitHub](https://github.com/trending)

https://guides.github.com/  

[Emoji](http://www.webpagefx.com/tools/emoji-cheat-sheet/)  



https://nvie.com/posts/a-successful-git-branching-model/
![git-model](https://nvie.com/img/git-model@2x.png)

# News

[lobste.rs](https://lobste.rs/)  



### Step 1: Installing TortoiseGit

[TortoiseGit](https://tortoisegit.org/) 
[git-for-windows](https://git-for-windows.github.io/)  
[SourceTree] (https://www.sourcetreeapp.com/)  

### Step 2: Puttygen

當TortoiseGit安裝完之後就可以在裡面找到Puttygen，建立金鑰的工具。
`C:\Program Files\TortoiseGit\bin puttygen.exe`

按下Generate按鈕，開始產生金鑰。

上面是公鑰的OpenSSH authorized_keys版本，要把它加入GitHub中；
下面有個「Save private key」，則是儲存私鑰。

for bitbucket
https://bitbucket.org/account/user/JacobHsu/ssh-keys/
[Add an SSH key to an account](https://confluence.atlassian.com/bitbucket/add-an-ssh-key-to-an-account-302811853.html)

### Step 3: Creating a SSH key for GitHub
[generate a new SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)  

key 存取的位置  
C:\Users\User .ssh  

id_rsa  
id_rsa.pub  

### Step 4: Cloning your own local repository with GitHub:

Load Putty Key: your private key

### Step 5: GitHub push requires username and password

TortoiseGit連接github上不用每次輸入用戶名和密碼的方法

當你配置好git後，在C:\Users\Administrator 目錄下有一個.gitconfig 的文件，
裡面會有你先前配好的name 和email，只需在下面加一行
`[credential]`
     `helper = store`

下次再輸入用戶名和密碼時，git就會記住，從而在在
`C:\Users\Administrator\` 目錄下形成一個.git-credentials 文件，
裡面就是保存的你的用戶名和密碼（注意是明文存儲！）


###How do I tell Git for Windows where to find my private RSA key?
You can specify the Key Location for Tortoisegit the following way:  
- Open an Explorer Window.
- Open the Contextmenu and Navigate `TortoiseGit > Settings`
- In the now opened window Navigate to `Git > Remote`
- Set the Path to your Putty Key in the corresponding Input Box. `Remote/origin/Putty Key:`

###TortoiseGit
TortoiseGit→ Switch/Checkout → develop   
`git checkout <existing-branch>`  
`git checkout develop`  

TortoiseGit→ Fetch   
`git fetch origin develop`  
TortoiseGit→Pull  
`git pull origin develop` 

###Cmd

`git checkout <existing-branch>`   
`git branch`  
`git fetch`   
`git pull` 
`git push origin gh-pages`  


###Git

```bash
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

>GitHub isn't able to authenticate you. So, either you aren't setup with an SSH key, because you haven't set one up on your machine, or your key isn't associated with your GitHub account.


start a CMD window, type the following command:
```bash
set HOME=C:\Users\(you Windows username)
ssh-keygen -t rsa
```
Done.


https://github.com/settings/ssh  
add public key  
`C:\Users\User\.ssh id_rsa.pub`  
Your key associated with your GitHub account.  


# Windows

`C:\Users\User\.ssh\id_rsa.pub`

內容對應 ssh-keys設定 (public key)  
https://github.com/settings/keys  
https://bitbucket.org/account/user/JacobHsu/ssh-keys/  


#.git

config
```
[remote "origin"]
	url = git@github.com:JacobHsu/project.git
	fetch = +refs/heads/*:refs/remotes/origin/*
	puttykeyfile = C:\\Dropbox\\Git\\yourprivatekey.pp
```


[bitbucket](https://bitbucket.org/)
---
Add SSH key   `C:\Users\Jacobhsu\.ssh\id_rsa.pub`  
初始專案不要為空 線上創建.gitignore再clone


Create Repo  
Bitbucket settings / ssh-keys/ Add Key   

內容同 `C:\Users\User\.ssh\id_rsa.pub`  

起始空專案 不給`branch` 也不給`clone` 必須先第一次commit才能正常clone  
`git commit --allow-empty`

`git clone https://JacobHsu@bitbucket.org/JacobHsu/selenium.git`    
此會要ssh key  
`git clone git@bitbucket.org:JacobHsu/selenium.git`  
此會要輸入帳號密碼  
