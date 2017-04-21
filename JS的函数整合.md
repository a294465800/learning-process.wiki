## 数字相关
### paseInt(x)——获取整数，碰到字母结束
### paseFloat(x)——获取小数
### isNaN(x)——判断是否是“非数字”，单纯(NaN==NaN)结果为false
### x.toFixed(x)——截取小数的位数
### x.toLowerCase()——转小写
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
### search
```javascript
var str = 'abcdef';
alert(str.search('b'));       //查找到就返回位置，找不到返回-1
```
### substring
```javascript
alert(str.substring(2,5));    //截取字符串（起点，终点），输出cde，不包括结束位置
alert(str.substring(1));      //截取从1开始的所有字符串（不给终点）
```
### charAt
```javascript
alert(str.charAt(3));          //返回字符串的某一位
```
### split
```javascript
var str = '12-56-aaa-89';
var arr = str.split('-');            //切分字符串
alert(arr);             //输出为12,56，aaa，89
```