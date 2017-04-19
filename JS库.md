### 获取样式
```javascript
/*     
    获取对应元素样式。
*/
function getStyle(obj,name){
    if(obj.currentStyle){
        //适用于IE
	return(obj.currentStyle[name]);
    }else{
	//适用于火狐、谷歌、IE8以上
	return getComputedStyle(obj,false)[name];
    }
}
```
在CSS中有两种样式，上述函数只能取单一样式的内容，如需要，请写成background-color。<br>
复合样式：background、border这些里面有多种样式的。<br>
单一（简单）样式：font-size、width这些只有一种样式的。<br>