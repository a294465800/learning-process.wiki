## 一、在Windows上设置你的工作空间
##### 你可以在[这里](https://storage.googleapis.com/supplemental_media/udacityu/3341718587/bash_profile_course)下载.bash_profile_course。
### 更改背景色
如果不喜欢Git Bash 的背景色为黑色，可在“颜色”选项卡下的“默认值”菜单中更改背景色。如果喜欢原来的背景色，则无需进行更改。
### 下载必要的文件
* 将[此文件](https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash)保存在你的主目录中（文件名为`git-completion.bash`）。
* 将[此文件](https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh)保存在你的主目录中（文件名为`git-prompt.sh`）。
* 从辅助材料下载`.bash_profile_course`。
* 如果你的主目录中已有一个名为`.bash_profile`的文件，则将`bash_profile_course`中的内容复制并粘贴到`.bash_profile`的底部。如果没有，将`bash_profile_course`移到你的主目录中，然后将其重命名为`.bash_profile`。
### 配置 Git
运行一下Git配置命令。如果使用的文本编辑器不是Sublime，或者Sublime安装在其他位置中，则需要修改第一条命令。有关适用于其他多个常见文本编辑器的正确命令，请看[这里](https://help.github.com/articles/associating-text-editors-with-git/)。对于任何其他编辑器，你需要从Git Bash启动该编辑器时使用的命令。
```bash
git config --global core.editor "'C://Program Files/Sublime Text 2/sublime_text.exe' -n -w"
git config --global push.default upstream
git config --global merge.conflictstyle diff3
```
### 确保可从Git Bash 启动编辑器
如果你使用Sublime Text，则可通过将下一行添加到`.bash_profile`中来这样做：
```bash
alias subl="C:/Program\ Files/Sublime\ Text\ 2/sublime_text.exe"
```
### 重新启动Git Bash
必须关闭Git Bash，然后重新打开它，这样所有更改才会生效。

## 二、Git的初始操作
1. git init    
初始化仓库
2. git log    
查看当前所有commit的信息（如果有）。
3. git status    
查看当前git状态：缓存区、最后提交的commit等。
4. git add **/directory**    
把需要提交的文件预提交到缓存区做准备，这时候可以通过git status查看到缓存区的数据。
