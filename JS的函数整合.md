## 数字相关
### paseInt(x)——获取整数，碰到字母结束
### paseFloat(x)——获取小数
### isNaN(x)——判断是否是“非数字”，单纯(NaN==NaN)结果为false
### x.toFixed(x)——截取小数的位数
### x.toLowerCase()——转小写
## 数学对象属性
### Math.E——返回算术常量e，约2.718
### Math.LN2——返回2的自然对数，约0.693
### Math.LN10——返回10的自然对数，约2.302
### Math.LOG2E——返回以2为底的e的对数，约1.442
### Math.LOG10E——返回以10为底的E的对数，约0.434
### Math.PI——返回圆周率，约3.14159
### Math.SORT_2——返回2的平方根的倒数，约0.707
### Math.SORT2——返回2的平方根，约1.414

## 数学方法
### Math.ceil(3.5)——向上取整
### Math.floor(2.2222);——向下取整
### Math.abs(2);——绝对值
### Math.round(3.4)——四舍五入
>计算机存小数的方式不完整，例如：<br>
10/3  计算机会存成多少？<br>
典型例子`alert(0.07*100);`答案会是7.000000001<br>
*******
## 搜索
### x.search('a')——模糊搜索，找到并返回字符串出现的位置，如果没找到返回-1
### x.split('string')——多关键字搜索，中间的string一般用" "或者"/"等之类的写
>实质是拆分，如下有一json<br>
json={a:12,b:13,c:22}<br>
那么`arr=json.split(',');`就是以json的逗号（,）为分隔，拆成新的数组arr，其中arr[0]为a:12<br>
*******
## 节点
### x.appendChild(子节点)
>1.先把元素从原有父节点中删除<br>
2.添加到新的父节点之上
*******
## 字符串操作
### indexOf——检索字符串
```javascript
//语法：
stringObject.indexOf(substring, startpos)
//检索首次出现所求的字符串
//substring：必需。规定要检索的字符串值
//startpos：可选的整数参数。规定字符串的开始检索位置

//结果：
//假如找到，则返回第一个字符串出现的位置，否则返回-1
var str = "I love JavaScript!"
document.write(str.indexOf("I") + "<br />");
document.write(str.indexOf("v") + "<br />");
document.write(str.indexOf("v",8));
```
### search
```javascript
var str = 'abcdef';
alert(str.search('b'));       //查找到就返回位置，找不到返回-1
```
### substring——提取字符串
```javascript
//语法：
stringObject.substring(startPos,stopPos)
//startPos：必需。一个非负整数，开始位置（包含该位置）
//stopPos：可选。结束的位置

var mystr = "I love JavaScript";
document.write(mystr.substring(7));
document.write(mystr.substring(2,6));
```
### charAt
```javascript
alert(str.charAt(3));          //返回字符串的某一位
```
### split——分割字符串
```javascript
//语法：
stringObject.split(separator,limit)
//separator：必需。选择分割的标准字符，如果选择""空字符，则会分割每个字符。
//limit：可选，选择分割的次数，不填则全部分割完

var mystr = "www.imooc.com";
document.write(mystr.split(".")+"<br>");
document.write(mystr.split(".", 2)+"<br>");
```
### substr——提取指定数目字符串
```javascript
//语法：
stringObject.substr(startPos,length)
//startPos：必需。要提取字符串的起始位置。假如是-1，则代表最后一个字符，-2为倒数第二个字符
//length：可选。要提取字符串的长度

var mystr = "I love JavaScript!";
document.write(mystr.substr(7));
document.write(mystr.substr(2,4));
```