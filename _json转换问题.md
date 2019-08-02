
json解析在整个项目中应该也只有在配置文件导入的时候用到，不想因为这个额外在引用一个组件

所以就考虑使用浏览器的能力去解析

```csharp
// Browser 为 ChromiumWebBrowser 类型额
// configJson 就是从配置文件中读出配置文件json文本
Browser.EvaluateScriptAsync("JSON.parse", configJson);
```

这种方式一开始没啥问题，后来发现解析不了带注释的json，如：
```js
{
  //"title": "百度",
  "height": 800,
  "width": 1200,
  "min_width": 350,
  "min_height": 800,
  //"disable_history": false
  "url": "https://www.baidu.com/"
}
```
> Uncaught SyntaxError: Unexpected token / in JSON at position 5@ undefined:2:2

当然这个问题在于，这并非标准的json，不过如果不让使用者注释就太不友好啦，所以就想办法解决

改为如下写法问题解决：

```csharp
Browser.EvaluateScriptAsync("(function(){return " + configJson + ";})()");
```