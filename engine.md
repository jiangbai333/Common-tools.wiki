**engine** 方法接收一个**Object类型**或**Array类型**实参，并依据字面量中的替换规则，对字符串模板进行替换。

###### 利用engine方法解析一级模板变量
```javascript
/** 示例1 数组参数 引用方式:{$索引编号}，例如{$0}代表数组第一个位置的数据*/
var tempArray1 = [
	"www.baidu.com",
	"百度",
	"red",
	"未引用的模板变量不被解析"
];

var str1 = "<a href='{$0}'>{$1}</a><span style='color:{$2}'>{$1}的网址是{$0}</span>";

console.log(str1.engine(tempArray1))
//输出： <a href='www.baidu.com'>百度</a><style='color:red'>百度的网址是www.baidu.com</span>


/** 示例2 对象参数 引用方式:{$键名}，例如{$value}代表Object的value键对应的数据*/
var tempArray2 = {
	url : "www.baidu.com", 
	name : "百度",
	color ： "red"
};

var str2 = "<a href='{$url}'>{$name}</a><span style='color:{$color}'>{$name}的网址是{$url}</span>";

console.log(str2.engine(tempArray2))
//输出： <a href='www.baidu.com'>百度</a><style='color:red'>百度的网址是www.baidu.com</span>
``` 

###### 利用engine方法循环解析模板变量(可以很方便的处理接口返回的json数据)
```javascript
/** 示例1 内层结构为数组时 */
var tempArray1 = [
	["www.baidu.com", "百度"],
	["www.google.com", "谷歌"],
]

var str1 = "<a href='{$0}'>{$1}</a>";

console.log(str1.engine(tempArray1))
//输出： <a href='www.baidu.com'>百度</a><a href='www.google.com'>谷歌</a>



/** 示例2 内层结构为对象时 */
var tempArray2 = [
	{url : "www.baidu.com", name : "百度"],
	[url : "www.google.com", name : "谷歌"],
]

var str2 = "<a href='{$url}'>{$name}</a>";

console.log(str2.engine(tempArray2))
//输出： <a href='www.baidu.com'>百度</a><a href='www.google.com'>谷歌</a>
```

## 解析规则
目前不支持复杂的数据结构，例如：
```javascript
["一个非Array、Object数据", {}, []] //这"三种"数据，在同一级别时，不能同时存在

/** 也就是说 以下组合均为无法解析的数据 */
["一个非Array、Object数据", {}] 
["一个非Array、Object数据", []] 
[[], {}] 
``` 

我会尽快完善、增加更多的功能！