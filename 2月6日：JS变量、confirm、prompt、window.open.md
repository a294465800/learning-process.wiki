### JS中的变量
1. 变量必须使用字母、下划线或者美元符号开始。“_”“$”
2. 中间可以用数字
3. 不能使用关键字和保留字
### confirm方法
**语法：**<br>
```javascript
confirm(str);
```
**参数说明：**<br>
str：在消息对话框中要显示的文本<br>
返回值：Boolean值（确定为true，取消为false）<br>
```javascript
var mymessage = confirm("你喜欢JavaScript吗?");
if(mymessage == true){   
    document.write("很好,加油!");   
}else{  
    document.write("JS功能强大，要学习噢!");   
}

//或者直接
if(confirm("你喜欢JavaScript吗?")){
}
else{
}
```
### prompt方法
**语法：**<br>
```javascript
prompt(str1,str2);
```
**参数说明：**<br>
str1：要显示在消息对话框中的文本，不可修改<br>
str2：文本框中的内容，可以修改<br>
**返回值：**<br>
1.点击确定按钮，文本框中的内容将作为函数返回值<br>
2.点击取消按钮，将返回null<br>
例子：
```javascript
var myname = prompt("请输入你的姓名:","");
if(myname != null){
    alert("你好"+myname); 
}else{  
    alert("你好 my friend.");  
}
```
### window.open()和close()
**语法：**<br>
```javascript
window.open([url],[窗口名称],[参数字符串])
```
**参数说明：**<br>
URL：可选参数，在窗口中要显示网页的网址或路径。如果省略这个参数，或者它的值是空字符串，那么窗口就不显示任何文档。<br>
窗口名称：可选参数，被打开窗口的名称。<br>
1. 该名称由字母、数字、下划线字符组成。
2. _top、_blank、_self具有特殊意义的名称。<br>
_top：框架网页中在上部窗口中显示目标网页。<br>
_blank：在新窗口显示目标网页。<br>
_self：在当前窗口显示目标网页。<br>
3. 相同name的窗口只能创建一个，要想创建多个窗口则name不能相同。
4. name不能包含有空格。