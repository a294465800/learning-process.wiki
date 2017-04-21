### DOM节点层次图
![DOM节点层次图](http://upload-images.jianshu.io/upload_images/2448752-5bc99ed1341a4fcf.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)<br>
**HTML文档可以说由节点构成的集合，DOM节点有：**<br>
1. 元素节点：图中的<html>、<body>、<p>等都是元素节点，即标签。
2. 文本节点：向用户展示的内容，如<li>...</li>中的JavaScript、DOM、CSS等文本。
3. 属性节点：元素属性，如<a>标签的链接属性href=“”；
#### 节点属性
* nodeName——返回一个字符串，内容是给定节点的名字
* nodeType——返回一个整数，内容代表给定节点的类型
* nodeValue——返回给定节点的当前值
#### 遍历节点树
* childNodes——返回一个数组，这个数组由给定节点的子节点构成
* firstChild——返回第一个子节点
* lastChild——返回最后一个子节点
* parentNode——返回一个给定节点的父节点
* nextSibling——返回给定节点的下一个兄弟节点
* previousSibling——返回给定节点的上一个兄弟节点
#### DOM操作
* createElement(element)——创建一个新的元素节点
* createTextNode()——创建一个包含着给定文本的新文本节点
* appendChild()——指定节点末端添加新节点
* insertBefore()——在给定节点前端插入新节点
* removeChild()——删除一个子节点
* replaceChild()——替换子节点
### JS中的可视区
1. 可视区窗口大小
```javascript
// 可以用：
window.innerHeight // 浏览器窗口的内部高度
window.innerWidth  // 浏览器窗口的内部宽度

// 或者：
document.documentElement.clientHeight  //表示HTML文档所在窗口的当前高度。
document.documentElement.clientWidth  //表示HTML文档所在窗口的当前宽度。

//经过检验，二者一样且所有浏览器均兼容。
```
2. body大小
```javascript
document.body.clientHeight
document.body.clientWidth
```
是单纯的body的大小。
### JS中网页的实际尺寸
scrollHeight和scrollWidth，获取网页内容高度和宽度。
1. 针对IE、Opera:
>scrollHeight 是网页内容实际高度，可以小于 clientHeight。
2. 针对NS、FF:
>scrollHeight 是网页内容高度，不过最小值是 clientHeight。也就是说网页内容实际高度小于 clientHeight 时，scrollHeight 返回 clientHeight 。
3. 浏览器兼容性
```javascript
var w = document.documentElement.scrollWidth || document.body.scrollWidth;
var h = document.documentElement.scrollHeight || document.body.scrollHeight;
```
**注意:区分大小写**<br>
>scrollHeight和scrollWidth还可获取Dom元素中内容实际占用的高度和宽度。