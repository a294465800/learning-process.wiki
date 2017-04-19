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
>在CSS中有两种样式，上述函数只能取单一样式的内容，如需要，请写成background-color。<br>
复合样式：background、border这些里面有多种样式的。<br>
单一（简单）样式：font-size、width这些只有一种样式的。<br>
### 获取所有同一class元素
```javascript
/*
    适合单个类名
*/
function getElementsByClassName(node, classname) {
    if(node.getElementsByClassName){
        //使用现有方法
        return node.getElementsByClassName(classname);
    }else{
        var results = new Array();
        var elems = node.getElementsByName("*");
        for(var i = 0;i<elems.length;i++){
            if(elems[i].clasName.indexOf(classname) != -1){
                results[results.length] = elems[i];
            }
        }
        return results;
    }
}
```
### 通过Json来扩展的完美运动框架（多体同步运动版）
```javascript
function getStyle(obj,name){
    if(obj.currentStyle){
	//适用于IE
	return(obj.currentStyle[name]);
    }else{
	//适用于火狐、谷歌、IE8以上
	return getComputedStyle(obj,false)[name];
    }
}

//json={width:300,height:300};

function startMove(obj,json,fnEnd){
    clearInterval(obj.timer);
    obj.timer = setInterval(function(){
	var bStop=true;            //假设：所有值都已经到终点了
	for(var attr in json) {     
            //attr相当于编号i,json[attr]就是要变成的样式iTarget了
	    var cur = 0;
	    if(attr == 'opacity'){
	        cur = Math.round(parseFloat(getStyle(obj,attr))*100);   //取整求四舍五入式样
	    }else{
	        cur = parseInt(getStyle(obj,attr));   //取整式样
	    }
	    var speed = (json[attr]-cur) / 6;
	    speed = speed > 0 ? Math.ceil(speed) : Math.floor(speed);   //调整速度，防止元素左右晃动
	    if(cur != json[attr]) bStop = false; /*如果元素没到终点,false,当所有样式都到终点，就不存在 flase,开头会赋值true，此定时器就关闭*/
	    if(attr == 'opacity'){
	        obj.style.filter = 'alpha(opacity:' + (cur+speed) + ')';
	        obj.style.opacity=(cur+speed)/100;
	    }else{
	        obj.style[attr] = cur + speed + 'px';
	    }
        }
        if(bStop){
        //防止由于不同式样速度不同而导致的提前关闭定时器
	    clearInterval(obj.timer);
	    if(fnEnd) fnEnd();
        };
    },30);
}
```
>该函数的调用形式如下：<br>
```javascript
startMove(oDiv,{width:300,height:300,opacity:100}，function());
```
### 获取鼠标位置
```javascript
function getPos(ev){
    var scrollTop = document.documentElement.scrollTop || document.body.scrollTop;
    var scrollLeft = document.documentElement.scrollLeft || document.body.scrollLeft;
    return {x: ev.clientX + scrollLeft, y: ev.clientY + scrollTop}; //通过json返回,用json.x引用
}
```
### 绑定事件函数
```javascript
function myAddEvent(obj, ev, fn){
    if(obj.attachEvent){
        obj.attachEvent('on'+ev, fn);   //attachEvent适合IE，事件需加on
    }else{
	obj.addEventListener(ev, fn, false);   //addEventListener适合火狐、谷歌，事件不加on
    }
}
```