###  Ajax大概
>无刷新读取数据<br>
**Ajax作用：**<br>
1.从服务器读取数据，并返回给你处理。（保持HTML与所要读取的文档的编码一致）<br>
2.缓存（或者需要阻止，其中IE最严重）<br>
解决：在url后面加上?变量<br>
```javascript
window.onload=function(){
    var oBtn = document.getElementById('btn1');
    oBtn.onclick = function(){
	ajax('aaa.txt?t='+new Date().getTime(), function(str){
            //阻止缓存
	    alert(str);
	}, function(){
	    alert('失败');
	});
    };
};
```
### 数据传输格式
>1.get方式：放入url<br>
格式：?name=value&name=value......<br>
2.post方式：url上没有显示<br>
比较：<br>
**get：通过网址传递数据**<br>
网址不可能无限长的，一般就4k到10k。这种方式容量小，非常不适合传递大数据。<br>
安全性差、有缓存。<br>
从名字上来看，get更适合获取数据。<br>
**post：不通过网址**<br>
容量大（2G）、安全性好一点、没有缓存<br>
从名字上来看，post更适合上传数据<br>
### JS小知识
```javascript
var a = 12;
window.alert(window.a);
```
>我们平常所熟知的全局变量，属性之类的都是属于window的。<br>
当直接写alert(a);但不去定义先的话，那么输出就是报错。<br>
同样不定义，直接写alert(window.a);不会报错，会报undefined。<br>
**总结：**<br>
用没有定义的变量——报错。<br>
用没有定义的属性——undefined。<br>
### 面向对象
>1.对象：一个黑盒子，不了解内部结构，知道表面的操作。<br>
2.面向对象概念：在不知道工作原理的情况下，仍能正常使用的功能。<br>
*编程的语法都是源自人类文化历史遗留的习惯，借鉴生活例子。*

>面向对象的有两种人 **1.用对象** **2.写对象**
JS中的面向对象编程特点：<br>
1.抽象：**抽——把最主要的特征、跟问题相关的特征抽出来。**<br>
把与问题相关的属性抽出来。<br>
2.封装：**看不到里面的东西，用好表面功能就好。**<br>
3.继承：**从父类上继承出一些方法和属性，子类又有自己独立的一些特性。**<br>
多重继承：同时继承多父类功能，会让程序变得混乱，所以用的少。<br>
多态：<br>
**注：**<br>
面向对象中，涉及到this这个东西都要小心。
### JS中的变量和属性/函数与方法
```javascript
var a=12;
alert(a);    //变量:自由的，不属于任何人

var arr=[1,2,3,4,5,6];

arr.a=12;     //属性：属于一个对象的
alert(arr.a);
```
>功能上两者是完全一样的，类似于男女朋友关系（自由）----->到结婚（属于）<br>
```javascript
function aaa(){
    //函数：自由
    alert('abc');
}

var arr=[1,2,3,4];

arr.aaa=function(){
    //方法：属于一个对象
    alert('abc');
};

//对比一下，可以看出事件也就是对象的方法。
oDiv.onclick=function(){
    alert(this);
};
```
### JS原型prototype
>对比：<br>
**CSS：**<br>
class——一次给一组元素加样式<br>
行间样式——一次给一个元素加样式<br>
**JS：**<br>
原型——相当于class<br>
给对象加事件——相当于行间样式<br>
**例如：**<br>
```javascript
var arr1=new Array(12,55,32,52,13);
var arr2=new Array(23,214,24,1);

Array.prototype.sum = function()      //类似于class
//arr1.sum = function(){
    //类似行间样式
    var result = 0;
    for(var i = 0;i<this.length;i++){
	result += this[i];
    }
    return result;
};
alert(arr1.sum());
alert(arr2.sum());
``` 
>1.<br>
类：模子（不具备实际功能）<br>
对象：产品（成品）<br>
2.<br>
var arr=new Array(1,2,3,4);<br>
Array——类<br>
arr——对象<br>
### 构造函数
1. 工厂方式
```javascript
function createPerson(name, qq){
    //原料
    var obj=new Object();    
    //加工
    obj.name=name;
    obj.qq=qq;
    obj.showName=function(){
	alert('我的名字叫：'+this.name);
    };
    obj.showQQ=function(){
	alert('我的QQ号：'+this.qq);
    };
    //出厂
    return obj;
}
```
>**缺陷：**<br>
1.没有new：类似于 var a= new Object();<br>
2.函数重复：明明函数都一样，但每次调用都是一个新的方法，占用空间。<br>
```javascript
alert(obj.showName == obj2.showName);   
```
>结果是false，所以可以知道。<br>
2. 面向对象构造函数，解决工厂方式缺陷
>混合的构造函数原型方式：<br>
构造函数的命名习惯--->首字母大写，用于区别普通的函数。<br>
```javascript
function CreatePerson(name, qq){
    //构造函数，类似于行间样式
    this.name = name;
    this.qq = qq;
}

CreatePerson.prototype.showName = function (){
    //原型，类似于class
    alert('我的名字叫：' + this.name);
}

CreatePerson.prototype.showQQ = function (){
    alert('我的QQ号：' + this.qq);
};

var obj = new CreatePerson('blue', '258248832');
var obj2 = new CreatePerson('张三', '45648979879');

/*obj.showName();
obj.showQQ();
obj2.showName();
obj2.showQQ();*/
alert(obj.showName == obj2.showName);   //这时候的值是true了！！
```
### 过程函数转变为对象函数过程
* **过程函数**
    * winddow.onload（初始化整个程序）
    * 变量
    * 函数
* **对象函数**
    * 初始化整个对象（给onload取名）
    * 变成属性
    * 变成方法，函数没有嵌套
>过程函数（普通选项卡）：
```javascript
window.onload = function(){
    var oDiv = document.getElementById('div1');
    var aBtn = oDiv.getElementsByTagName('input');
    var aDiv = oDiv.getElementsByTagName('div');
    for(var i = 0;i < aBtn.length;i++){
	aBtn[i].index = i;
	aBtn[i].onclick = function(){
	    for(var i = 0;i < aBtn.length;i++){
		aBtn[i].className = '';
		aDiv[i].style.display = 'none';
	    }
	    this.className = 'active';
	    aDiv[this.index].style.display = 'block';
	};
    }
}
```
>对象函数（会有很多this，在大型软件才看得出优势）：
```javascript
window.onload = function(){
    new TabSwitch('div1');
};

function TabSwitch(id){
    //构造函数，行间样式
    var _this = this;      //存下div1这个this
    var oDiv = document.getElementById(id);
    this.aBtn = oDiv.getElementsByTagName('input');
    this.aDiv = oDiv.getElementsByTagName('div');
    for(var i = 0;i < this.aBtn.length;i++){
	this.aBtn[i].index = i;
	this.aBtn[i].onclick = function(){
	    _this.fnClick(this);    //_this是div1，而此时的this是aBtn
	};
    }
}

TabSwitch.prototype.fnClick = function (oBtn){
    //原型，方法，类
    for(var i = 0;i < this.aBtn.length;i++){
	this.aBtn[i].className = '';
	this.aDiv[i].style.display = 'none';
    }
    oBtn.className = 'active';
    this.aDiv[oBtn.index].style.display = 'block';
};
```
### JS小问题（以解决）
自定义函数没有参数传递的话，使用时是否需要带括号（什么时候需要带？）
```javascript
aBtn[i].onclick = fnClick();  //在这里我测试到带括号会错

function show(){
};
show();            //这种情况又需要带？
```

>结论：<br>
不加括号代表把这个函数的值给变量，加括号代表运行这个函数。<br>
### 学习地址
[过程函数转化为对象函数](http://study.163.com/course/courseLearn.htm?courseId=224014#/learn/video?lessonId=368112&courseId=224014)<br>
