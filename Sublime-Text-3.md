[Sublime Text 3](https://www.sublimetext.com/3)
---

[Sublime Text 3 新手上路：必要的安裝、設定與基本使用教學] (http://blog.miniasp.com/post/2014/01/06/Useful-tool-Sublime-Text-3-Quick-Start.aspx)

references -> Settings-User
```
{
  "font_size": 14,
}

```

配置tab為4個空格
```
Preference-defalut:
// The number of spaces a tab is considered equal to
“tab_size”: 4,
// Set to true to insert spaces when tab is pressed
“translate_tabs_to_spaces”: true,
```



[How to show .gitignore file in the sidebar in Sublime Text 2/3](http://superuser.com/questions/623157/how-to-show-gitignore-file-in-the-sidebar-in-sublime-text-2-3)  
> `Sublime Text > Preference > Settings - User`  

```
{
    "folder_exclude_patterns": [".svn", ".hg", "CVS"]
}
```


[Package Control](https://sublime.wbond.net/) 套件


Hide Side Bar `Ctrl+K,Ctrl+B`

File/ Open Folder /
找程式碼 Folder/ right mouse / Finde in Folder

* `ctrl + Shift + K` 刪除一行
* `Ctrl + J`　複製行

* `ctrl + Shift + D`  相當於 copy c copy v
* 
* `ctrl + G`  跳至指定行數

* `Ctrl + Shift + H` HTML, CSS, JavaScript 格式化

* `ctrl + P`  有用資料夾開可以快速查找
 
* `ctrl + R`  可以快速查找檔案的function

* `ctrl + M`  可以快速找到結尾

**HTML-CSS-JS Prettify**([GitHub](https://github.com/victorporof/Sublime-HTMLPrettify))

需先安裝 [node.js](http://nodejs.org/) ，安裝此套件才會有作用。

多控制點 `滑鼠點 + ctrl`

快速文件切換 `ctrl + p`

快捷鍵提示 `ctrl + shift + p`

開關側邊攔 `Ctrl + k  Ctrl +B` 

`雙擊 Alt+F3` 所有字符替換
`ctrl + J` 合併兩行 
`ctrl + L` 選擇當前行
`shift + ctrl +enter` 在上一行新開一行
`ctrl +enter` 在下一行新開一行
`ctrl + shift 方向鍵` 單行快速移動


Plugins
---
[Package Control](https://packagecontrol.io/installation#st3)
`ctrl+shift+p`→ `install package`

[DocBlockr](https://github.com/spadgos/sublime-jsdocs)
用來產生註解的 Plugin

[Emmet](http://docs.emmet.io/) — the essential toolkit for web-developers    
`html:5` or `!` for an HTML5 doctype   `tab `  
`ul.nav >li*5` `tab `  

[HTML-CSS-JS Prettify](https://packagecontrol.io/packages/HTML-CSS-JS%20Prettify)  
[Evernote](https://packagecontrol.io/packages/Evernote)  [#How](http://www.jianshu.com/p/0add426fdd26)  
[PlantUML for Sublime](https://github.com/jvantuyl/sublime_diagram_plugin) [#How](http://www.jianshu.com/p/e92a52770832#)   

[livestyle](http://livestyle.io/)  

### Evernote

`ctrl+e, ctrl+o`後，會打開印象筆記，  
按`ctrl+s`會將筆記保存並且同步到印象筆記。  

### PlantUML

PlantUML依賴`Graphviz`，故先安裝：[graphviz](http://www.graphviz.org/Download_windows.php)

Sublime Text 的集成使用的是sublime_diagram_plugin因為默認的包管理中沒有，[所以需要自己添加源。](http://blog.javachen.com/2016/02/29/plantuml-install-and-usage.html)

使用 `Command-Shift-P` 打開 `Command Palette`  
輸入 `add repository` 找到 `Package Control:Add Repository` 在下方出現的輸入框中輸入   `https://github.com/jvantuyl/sublime_diagram_plugin.git`， 然後回車  
等待添加完成後再次使用`Command-Shift-P`打開`Command Palette`  
輸入`install package`找到`Package Control:Install Package`  
等待列表加載完畢，輸入`diagram`找到`sublime_diagram_plugin` 安裝  
重啟Sublime Text  


為了簡化使用,可以在 Sublime 中配置的快捷鍵。打開 `Preferences -> Key Binding - User`,添加一個快捷鍵:
```
{ "keys": ["alt+d"], "command": "display_diagrams"}
```
`Alt + d` 來生成 PlantUML 圖片


最後檢驗一下工作安裝是否正確。打開 Sublime 輸入：
````
Bob -> Alice : Hello, how are you
Alice -> Bob : Fine, thank you, and you?
```
選中這些文本內容,按`Alt + d` 會在當前工作目錄下生成這個圖片文件,同時自動彈出窗口顯示圖片。

預設Tab縮排空間四個變二個   
> 「Preferences/Settings-User」 「tab_size」4改成2 重新啟動