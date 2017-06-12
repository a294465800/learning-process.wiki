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
`git log -n 1`查看最新一条commit。
3. git status    
查看当前git状态：缓存区、最后提交的commit等。
4. git add **/directory**    
把需要提交的文件预提交到缓存区做准备，这时候可以通过git status查看到缓存区的数据。可以用 `git add *`来提交所有更改过的。
5. git commit    
提交在缓存区的修改，输入后提示添加本次修改的备注，但可以通过`git commit -m "remark"`命令来一步到位。
6. git diff    
用来比较修改的文件。
* 当用来比较修改过的文件与缓存区的文件之间的差异时，可以直接用`git diff`，因为不是commit过的文件是没有id供比较的。
* 如果是想比较缓存区和commit区的文件差异，使用`git diff --staged`。
* 比较commit区域的文件差异，使用`git diff /id /id`。
7. git reset    
放弃工作目录或者暂存区的更改，使用`git reset --hard commit[id]`。**注意：此操作无法恢复！**
8. git checkout
切换分支或者查看旧版本。对其中一个commit使用的话，可以回退到对应提交。
9. git branch
查看当前存在的分支。可以用`git branch branch_name`来切换当前分支。
10. git log --graph --oneline master othersBranch    
展示分支信息。
11. git checkout -b new_branch_name    
为分离的HEAD创建一个新的分支，然后切换并保存在这个新的分支上。