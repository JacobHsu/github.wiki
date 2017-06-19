management tool 
===
[Zenkit](https://zenkit.com/) | A project management tool that grows with you

editor
===
[Brackets](http://brackets.io/) text editor that understands web design


[Trello](https://trello.com/) organize anything with anyone.  
[Pomello](https://chrome.google.com/webstore/detail/pomello/ahjnfakocpfoocnncbgmondnnnlfjide?hl=zh-TW&utm_source=chrome-ntp-launcher) Pomodoro meets Trello  
[Elegantt](https://elegantt.com/) Awesome Gantt charts for Trello

[Asana](https://asana.com/) is the easiest way for teams to track their work


[Slack](https://slack.com/) messaging app for teams.  
[Dropbox Paper](https://www.dropbox.com/paper) Capture and build on ideas together  
[Google Keep](https://keep.google.com/)  save your thoughts.  
[Airtable](https://airtable.com/) is a modern database created for everyone.    

[Heroku](https://www.heroku.com/) - A platform as a service (PaaS) that enables developers to build and run applications entirely in the cloud.    
[Cloud9](https://c9.io) - Your development environment, in the cloud.    
[Runnable ](http://code.runnable.com/) - Discover Everything through Code. 


[Bitly](https://bitly.com/) | URL Shortener and Link Management Platform

[chrome-devtools](https://developers.google.com/web/tools/chrome-devtools/debug/console/console-ui)  
[requestb.in] (http://requestb.in/) Inspect HTTP Requests  

 
[Laverna] (https://laverna.cc) keep your notes private  

[Unicode编码转换] (http://tool.chinaz.com/Tools/unicode.aspx)

# Docs

[hackpad](https://hackpad.com/)  
[hackmd](https://hackmd.io/)  

### UML
[PlantUML Gizmo - Google Docs add-on](https://chrome.google.com/webstore/detail/plantuml-gizmo/gkhhgpmifdpiagjagcbconfnnhkmomnp)  

# online IDE

http://ideone.com/  
http://c9.io/  
https://codeanywhere.net/  

Debugger
---
[Facebook Open Graph 與 SEO 檢測器 (Debugger)](http://simular.co/tools/og/)  

Scaffolding
---
[yeoman](http://yeoman.io) 
THE WEB'S SCAFFOLDING TOOL FOR MODERN WEBAPPS

WebKit
---
[phantomjs](http://phantomjs.org/)
Full web stack No browser required


Git
---
[SourceTree]( https://www.sourcetreeapp.com/) 
A free Git & Mercurial client for Windows or Mac.   

Cmd
---
[Cmder](http://cmder.net/) 

如何在系統右鍵選單出現 Cmer Here  
1.用管理員開啟命令提示字元   
2.移動到Cmder的目錄  `cmder_mini`  
3.執行`.\cmder.exe /REGISTER ALL`  



>...loper\cmder_mini/vendor/clink-completions/npm_prompt.lua:11: attempt to concatenate local 'package) nil valu  
C:\Users\User\todos {git}{hg}  

[npm_prompt.lua:11: attempt to concatenate local 'package_version' (a nil value) ](https://github.com/cmderdev/cmder/issues/700)

修改`CMDER_HOME\vendor\clink-completions\npm_prompt.lua`文件
```
local package_name = string.match(package_info, '"name"%s*:%s*"(.-)"')
 +            or "<invalid_name>"
 	          
local package_version = string.match(package_info, '"version"%s*:%s*"(.-)"')
 +            or "<invalid_version>"
```
重啟cmder  


設定以系統管理者身分執行

click on the cmder title bar, settings for ConEmu, `startup` and change the `{cmd}` box to say `{AdminPowerShell}`  
Backend
---
[Firebase](https://www.firebase.com/)  is a cloud services provider and backend.  
  
Backup
---
[BackHub](https://backhub.co) - Back up and Archive your GitHub Repositories  

Presentation
---
[slides](https://slides.com/) Make better presentations.  
[Reveal.js] (http://lab.hakim.se/reveal-js/#/) The HTML Presentation Framework


Cloud
---
[pCloud] (https://my.pcloud.com/) 

# Web Design Wireframes

[Pencil Project](http://www.evolus.vn/Pencil/)  
[Cacoo](http://cacoo.com/)  