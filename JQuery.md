## JQuery 解析
1. [jQuery对象生成](https://github.com/allen-lichuanren/study/wiki/jQuery%E5%AF%B9%E8%B1%A1%E7%94%9F%E6%88%90)


[jQuery包下载地址](https://github.com/jquery/jquery)

jQuery 是模块化开发的

jQuery.js:

define( [
	"./core",
	"./selector",
	"./traversing",
	"./callbacks",
	"./deferred",
	"./deferred/exceptionHook",
	"./core/ready",
	"./data",
	"./queue",
	"./queue/delay",
	"./attributes",
	"./event",
	"./manipulation",
	"./manipulation/_evalUrl",
	"./wrap",
	"./css",
	"./css/hiddenVisibleSelectors",
	"./serialize",
	"./ajax",
	"./ajax/xhr",
	"./ajax/script",
	"./ajax/jsonp",
	"./ajax/load",
	"./event/ajax",
	"./effects",
	"./effects/animatedSelector",
	"./offset",
	"./dimensions",
	"./deprecated",
	"./exports/amd",
	"./exports/global"
], function( jQuery ) {

"use strict";

return jQuery;

} );
### 需求向分析
假设需求：“写一个js库，提供比原生javascript更好的元素选择器和更好的功能方法集”;

根据需求 初步设计这个库 主要包含两个模块
* 元素选择器
* 功能方法集
最简单的实现方式 我们直接定义全局定义方法 如下：

function select(selector){
   //元素选择器方法
   //假设：return document.document.getElementById(selector)
}
function html(domEl){
   //获取元素节点内容方法
   //假设：return  domEl.innerHTML
}
这样编写虽然也能够实现功能，但是有明显的缺点：
我们的方法全部都是定义在全局里面的，在实际开发中，如果还需要引入其他js库，很容易发生变量名冲突的问题;
在选出目标元素以后，每次实现功能都要把目标元素作为参数传入到相应的方法内，这样操作起来很繁琐;

改进方案：
1. 尽量把所有变量及方法都封装起来
2. 使用更简便的函数调用方式

封装变量：把变量定义在一个函数内或者把变量作为对象的属性来存储数据
函数调用：最简单的函数调用方式--使用点操作符
综上选择通过对象的属性来存储数据,如果将选择器方法改造成一个构造函数，构造函数内定义生成对象的属性，在这些属性上存储功能方法 如下所示：

var jQuery = function(selector){
    this.find = function(selector){
        //选择器方法
        return document.getElementsByTagName(selector) //假设
    }
    this.elements = this.find(selector);
    for(var i=0;i<this.elements.length;i++){
        this[i] = this.elements[i]
    }
    this.length = this.elements.length
    ...
}

上述代码 我们实现 库内部变量、函数的封装，也实现了用点操作符来调用，但是它依然存在不容忽视的缺陷：当jQuery 构造函数被多次调用时，每次调用终端都将为其内部的属性分别分配存储内存，




