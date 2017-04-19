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