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
### 完美拖拽函数
>主要原理：<br>
1.距离不变<br>
鼠标离窗口的距离x,y是固定的，然后窗口的坐标是鼠标移动的坐标加上鼠标离窗口的距离。<br>
2.需要运用onmousemove,onmousedown,onmouseup三个事件,down事件绑定在窗口，up,move绑定给document。<br>
```javascript
window.onload = function (){
    var oDiv = document.getElementById('div1');
    var disX = 0;
    var disY = 0;
    oDiv.onmousedown = function (ev){
        //IE、FF、Chrome的down都是绑定在Div上
        var oEvent = ev || event;
        disX = oEvent.clientX - oDiv.offsetLeft;
        disY = oEvent.clientY - oDiv.offsetTop;		
        if(oDiv.setCapture){
            //IE专用事件捕获
            oDiv.onmousemove = mouseMove;             //IE事件绑定在Div上
            oDiv.onmouseup = mouseUp;
            oDiv.setCapture();
        }else{
	    //Chrome、FF
	    document.onmousemove = mouseMove;      //事件绑在document上
	    document.onmouseup = mouseUp;
        }
		
        function mouseMove(ev){
            //通用函数，鼠标move
            var oEvent = ev || event;
            var l = oEvent.clientX - disX;
            var t = oEvent.clientY - disY;
            if(l<0){
                //限制窗口位置，不能脱离可视区
                l=0;
            }else if(l>document.documentElement.clientWidth-oDiv.offsetWidth){
                l=document.documentElement.clientWidth-oDiv.offsetWidth;
            }
            if(t<0){
                t=0;
            }else if(t>document.documentElement.clientHeight-oDiv.offsetHeight){
	       t=document.documentElement.clientHeight-oDiv.offsetHeight;
            }
            oDiv.style.left = l + 'px';
            oDiv.style.top = t + 'px';
        }
		
        function mouseUp(){
            //通用函数，鼠标松开
            this.onmousemove = null;
            this.onmouseup = null;
            if(oDiv.releaseCapture){
                //假如有事件捕获函数
                oDiv.releaseCapture();        //就解除事件捕获
            }
        }	
        return false;	//chrome、ff、IE9阻止默认事件
    }
}
```
>磁性吸附（简单但有用的修改）<br>
仅修改限制窗口位置部分<br>
```javascript
if(l < 50){
    //当距离小于50时吸附
    l = 0;
}else if(l > document.documentElement.clientWidth - oDiv.offsetWidth - 50){
    l = document.documentElement.clientWidth - oDiv.offsetWidth;
}
if(t < 50){
    t = 0;
}else if(t > document.documentElement.clientHeight - oDiv.offsetHeight - 50){
    t = document.documentElement.clientHeight - oDiv.offsetHeight;
}
```
