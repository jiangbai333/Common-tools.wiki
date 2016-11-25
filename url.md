**url** 方法为无参数方法，只通过原型链接收字面量参数。这是一个url解构方法，可以返回url的各个组成部分。

字面量参数可选值：

|参数     |        返回值                    |
|:--------|:-------------------------------:|
|hash     | URL的锚(从"#"开始之后的内容)      |
|protocol | 协议http、https、ftp... 等       |
|hostname | 域名                            |
|port     | 端口号                          |
|host     | 完整的主机名，包含域名和端口号     |
|origin   | 完整的主机路径，包含协议、域名、端口|
|pathname | 主机名之后的部分                 |
|search   | 查询字符串                      |
|query    | 查询字符串构成对象               |
|href     | URL全名                        |

#####示例
```javascript
//假设当前页的url为 https://localhost:8080/index?a=1&b=2#c

/** 以下调用返回字符串 */
"hash".url()     // #c
"protocal".url() // https:
"hostname".url() // localhost
"port".url()     // 8080
"host".url()     // localhost:8080
"origin".url()   // https://localhost:8080
"pathname".url() // /index
"search".url()   // ?a=1&b=2
"href".url()     // https://localhost:8080/index?a=1&b=2#c


/** 以下调用返回Object */
"query".url()    // {a : 1， b : 2}
```