### JS中DOM的节点
1. childNodes（一代子节点）
>获取节点，但是是获取所有节点类型（IE6-8只获取元素节点），所有节点有：<br>
元素节点        1<br>
属性节点        2<br>
文本节点        3<br>
注释节点        8<br>
文档节点        9<br>
另有firstChild和firstElementChild<br>
lastChild和lastElementChild<br>
nextSilbling和nextElementSibling（兄弟节点）<br>
previousSibling和previousElementSibling<br>
2. nodeType
>用于识别节点类型
3. childern
>获取节点，但是只获取元素节点，可用于为元素添加式样，有用！
4. parentNode
>获取当前元素的父节点。
5. offsetParent
>获取当前元素的可定位（position）父元素节点。
### DOM获取元素属性
>获取：getAttribute（名称）<br>
设置：setAttribute（名称，值）<br>
删除：removeAttribute（名称）<br>
### DOM创建元素
>创建元素：`document.createElement();`<br>
创建好的元素只是在内存存在了，但还没有连上HTML里面的位置，所以要用一个函数连接上去。<br>
父节点.appendChild(子节点,连接元素);<br>
父节点insertBefore(子节点，哪个子节点之前);<br>
```javascript
var oBtn = document.getElementById('btn1');
    var oUl = document.getElementById('ul1');
    var oTxt = document.getElementById('txt1');
    oBtn.onclick = function(){
	var oLi = document.createElement('li');
	oLi.innerHTML = oTxt.value;	
	oUl.appendChild(oLi);
        //oUl.insertBefore(oLi,aLi[0]);
    }
```
>创建好的元素可以用innerHTML来为它添加内容。
### DOM文档碎片
```javascript
var oUl = document.getElementById('ul1');
var oFrag = document.createDocumentFragment();
for(var i = 0;i<10000;i++){
    var oLi=document.createElement('li');
    oFrag.appendChild(oLi);
    }
oUl.appendChild(oFrag);
```
>把要创建的元素先放到文档碎片，最后再一次性放到HTML中，免得HTML一次一次的插入造成卡（在最新的浏览器中其实这种方法没啥优点了，了解一下就好，对于老浏览器还是有用的）。