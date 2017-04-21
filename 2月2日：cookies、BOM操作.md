### JS函数继承
1. 先了解函数的更深意思：
```javascript
function show(){
    alert(this);         //输出应该是Object:window
}

show.call();      //调用函数的真正写法，平时都不把call写出来
show.call(12);       //此时上面的this输出将变成12

function show(a, b){
    //如果函数有参数
    alert('this是：' + this + '\na是：' + a + '\nb是：' + b);         
}

show(12,5)   //此时输出将是window,12,5
show.call('abc',12,5)   //此时输出将是abc,12,5         加了call相当于多了个参数
```
2. 继承过程
```javascript
function A(){
    this.abc = 12;
}

A.prototype.show = function(){
    alert(this.abc);
}

//继承A
function B(){
    A.call(this);
}

//B.prototype = A.prototype;
for(var i in A.prototype){
    //要明白为什么这样继承方法而不是用上面这种继承
    B.prototype[i] = A.prototype[i];
}

var obj = new B();

obj.show();
```
>函数继承的好处（要先改写成对象函数）：<br>
1.子类可以直接用很少行代码使用父类的全部功能。<br>
2.子类可以直接修改自己想要的不同功能，针对从父类那里继承的方法重写即可。<br>
3.父类改变一些功能，可以直接使所有子类同时拥有该功能。<br>
### JS赋值小知识
```javascript
var arr1 = [1,2,3];
var arr2 = arr1;

arr2.push(4);

alert(arr1);
alert(arr2);
```
>输出结果是两个数组一模一样，实际上arr2 = arr1是相当于指针的，把arr2的地址指向arr1。<br>

**解决办法：**<br>
```javascript
var arr1[1,2,3];
var arr2[];

for(var i = 0;i < arr1.length;i++){
    arr2.push(arr1[i]);
}
```
### BOM操作
```javascript
document.write();             //往页面写入内容，先清空本页面东西再覆盖写

window.open();                //打开一个页面，有返回值，返回一个新的窗口如;
var oNewWin = widow.open('about.blank','_blank');  //第一个值：地址;第二个值：新窗口方式打开
oNewWin.document.write(oTxt.value);     //在新窗口输出内容

window.close();       //关闭当前页面，在IE下会提示是否关闭，在火狐下只能关闭由open打开的页面，所以最后close用来关闭open，联合一起用

window.navigator.userAgent      //显示浏览器版本信息、甚至系统如苹果？安卓？

window.location            //显示文件地址、网址，可用来赋值如下
onclick = "window.location = 'http://www.zhinengshe.com/'"

document.documentElement.clientWidth          //获取可视区宽
document.documentElement.clientHeight         //获取可视区高

document.body.scrollTop            //谷歌，获取滚动条高度
document.documentElement.scrollTop    //IE和火狐兼容此方法


window.onscroll = function(){}     //新事件，当滚动条滚动时触发
window.onresize = function(){}    //新事件，改变窗口大小的时候触发

//系统对话框：
alert();    //用的多，不再说
confirm();         //确认框，有两个选项（确认，取消），有返回值（true,false）
prompt('','')     //弹出输入框，有两个值，第一个:输入框名字；第二个：输入框默认值。也有返回值，返回你输入的东西。
```
### cookies
1. 保存页面信息（帐号、密码、浏览历史信息）
2. 同一套网站（域名）只有一套cookie，不同域名就不是了，例如：<br>
>t.sina.com.cn
weibo.com       //同样都是新浪微博，但不是同一套cookie
3. 数量、大小有限（4k-10k）
4. 有过期时间（比如两周内自动登录）
**注：**<br>
由于cookie都是在网站上的，所以在本地（localhost）测试的时候，浏览器会把本地cookie干掉，但火狐不会，所以可以用火狐测试。<br>
cookie是document上的一个属性。用法：<br>
`document.cookie`