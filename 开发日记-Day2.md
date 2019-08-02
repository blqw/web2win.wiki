以后这里记录一下开发中遇到的一些问题

### 目录

+ [AnyCPU兼容问题](#AnyCPU兼容问题)
+ [json转换问题](#json转换问题)
+ [禁用右键](#禁用右键)
+ [禁用返回](#禁用返回-禁用历史)

---
### AnyCPU兼容问题

这个问题在之前的开发中就遇到过，幸好当时也做了笔记，直接拿出来用就可以了

[Closed Feature Request - Add AnyCPU Support](https://github.com/cefsharp/CefSharp/issues/1714)   
连接中明确指出了Cef本身默认情况下对AnyCPU支持是存在缺陷的  
具体修改方式为, 初始化时增加以下代码
```c#
var settings = new CefSettings();
var basePath = AppDomain.CurrentDomain.SetupInformation.ApplicationBase;
var exe = "CefSharp.BrowserSubprocess.exe";
if (!File.Exists(Path.Combine(basePath, exe)))
{
    var perform = Environment.Is64BitProcess ? "x64" : "x86";
    settings.BrowserSubprocessPath = Path.Combine(basePath, perform, exe);
}
Cef.Initialize(settings);
```
另外在启动项目的`app.config`中需要增加
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <probing privatePath="x86;x64"/>
    </assemblyBinding>
  </runtime>
</configuration>
```
其中 `privatePath` 的值, 如果勾选了**首选 32 位**, 则填入"x86", 否则为"x64"

csproj文件中需要增加
```xml
<Project .... >
  <PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Debug|AnyCPU' ">
    <CefSharpAnyCpuSupport>true</CefSharpAnyCpuSupport>
    <PlatformTarget>AnyCPU</PlatformTarget>
    <DebugSymbols>true</DebugSymbols>
    <DebugType>full</DebugType>
    <Optimize>false</Optimize>
    <OutputPath>bin\Debug\</OutputPath>
    <DefineConstants>DEBUG;TRACE</DefineConstants>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <Prefer32Bit>true</Prefer32Bit>
  </PropertyGroup>
  <PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|AnyCPU' ">
    <PlatformTarget>AnyCPU</PlatformTarget>
    <DebugType>pdbonly</DebugType>
    <Optimize>true</Optimize>
    <OutputPath>bin\Release\</OutputPath>
    <DefineConstants>TRACE</DefineConstants>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'Debug|x86'">
    <DebugSymbols>true</DebugSymbols>
    <OutputPath>bin\x86\Debug\</OutputPath>
    <DefineConstants>DEBUG;TRACE</DefineConstants>
    <DebugType>full</DebugType>
    <PlatformTarget>x86</PlatformTarget>
    <ErrorReport>prompt</ErrorReport>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <Prefer32Bit>true</Prefer32Bit>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'Release|x86'">
    <OutputPath>bin\x86\Release\</OutputPath>
    <DefineConstants>TRACE</DefineConstants>
    <Optimize>true</Optimize>
    <DebugType>pdbonly</DebugType>
    <PlatformTarget>x86</PlatformTarget>
    <ErrorReport>prompt</ErrorReport>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <Prefer32Bit>true</Prefer32Bit>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'Debug|x64'">
    <DebugSymbols>true</DebugSymbols>
    <OutputPath>bin\x64\Debug\</OutputPath>
    <DefineConstants>DEBUG;TRACE</DefineConstants>
    <DebugType>full</DebugType>
    <PlatformTarget>x64</PlatformTarget>
    <ErrorReport>prompt</ErrorReport>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <Prefer32Bit>true</Prefer32Bit>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'Release|x64'">
    <OutputPath>bin\x64\Release\</OutputPath>
    <DefineConstants>TRACE</DefineConstants>
    <Optimize>true</Optimize>
    <DebugType>pdbonly</DebugType>
    <PlatformTarget>x64</PlatformTarget>
    <ErrorReport>prompt</ErrorReport>
    <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
    <Prefer32Bit>true</Prefer32Bit>
  </PropertyGroup>
</Project>
```

---
### json转换问题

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

---
### 禁用右键

这个在网上搜索清一色的都是 **要么全部禁用/要么全部启用** ，这个是很不合理的

一旦禁用右键，连复制粘贴全选之类的功能也没有了，对于用户来说不是很友好

希望保留`复制`，`粘贴`，`剪切`等功能和`分割线`

所以代码是这样的

```csharp
class MenuPlugin : PluginBase, IContextMenuHandler
{
    public override void Configuration(Config config) => Enabled = config.DisableRightClick;

    void IContextMenuHandler.OnBeforeContextMenu(IWebBrowser chromiumWebBrowser, IBrowser browser, IFrame frame,
        IContextMenuParams parameters, IMenuModel model)
    {
        for (var i = model.Count - 1; i >= 0; i--)
        {
            switch (model.GetCommandIdAt(i))
            {
                case CefMenuCommand.Undo:
                case CefMenuCommand.Redo:
                case CefMenuCommand.Cut:
                case CefMenuCommand.Copy:
                case CefMenuCommand.Paste:
                case CefMenuCommand.Delete:
                case CefMenuCommand.SelectAll:
                case CefMenuCommand.Find:
                    continue;
                case CefMenuCommand.NotFound:
                    switch (model.GetTypeAt(i))
                    {
                        case MenuItemType.Separator:
                            continue;
                        case MenuItemType.None:
                        case MenuItemType.Command:
                        case MenuItemType.Check:
                        case MenuItemType.Radio:
                        case MenuItemType.SubMenu:
                        default:
                            break;
                    }
                    break;
                default:
                    break;
            }
            model.RemoveAt(i);
        }
    }

    bool IContextMenuHandler.OnContextMenuCommand(IWebBrowser chromiumWebBrowser, IBrowser browser, IFrame frame,
        IContextMenuParams parameters, CefMenuCommand commandId, CefEventFlags eventFlags)
        => false;
    void IContextMenuHandler.OnContextMenuDismissed(IWebBrowser chromiumWebBrowser, IBrowser browser, IFrame frame) { }

    bool IContextMenuHandler.RunContextMenu(IWebBrowser chromiumWebBrowser, IBrowser browser, IFrame frame,
        IContextMenuParams parameters, IMenuModel model, IRunContextMenuCallback callback)
        => false;
}
```

> **这里有个坑，当所分割线上下没有按钮的时候需要隐藏分割线**

最终代码是这样的

```csharp
void IContextMenuHandler.OnBeforeContextMenu(IWebBrowser chromiumWebBrowser, IBrowser browser, IFrame frame,
    IContextMenuParams parameters, IMenuModel model)
{
    var flag = false;
    for (var i = model.Count - 1; i >= 0; i--)
    {
        switch (model.GetCommandIdAt(i))
        {
            case CefMenuCommand.Undo:
            case CefMenuCommand.Redo:
            case CefMenuCommand.Cut:
            case CefMenuCommand.Copy:
            case CefMenuCommand.Paste:
            case CefMenuCommand.Delete:
            case CefMenuCommand.SelectAll:
            case CefMenuCommand.Find:
                flag = true;
                continue;
            case CefMenuCommand.NotFound:
                switch (model.GetTypeAt(i))
                {
                    case MenuItemType.Separator:
                        if (flag && i != 0)
                        {
                            continue;
                        }
                        flag = false;
                        break;
                    case MenuItemType.None:
                    case MenuItemType.Command:
                    case MenuItemType.Check:
                    case MenuItemType.Radio:
                    case MenuItemType.SubMenu:
                    default:
                        break;
                }
                break;
            default:
                break;
        }
        model.RemoveAt(i);
    }
}
```

---
### 禁用返回 _(禁用历史)_

禁用返回功能没有什么可用的接口或者函数，需要依靠js注入来完成

百度得到以下js代码可以使浏览器的返回功能无效化

```js
history.pushState(null, null, document.URL);
window.addEventListener('popstate', function () {
    history.pushState(null, null, document.URL);
});
```

注入时机 选择使用`FrameLoadStart`事件

代码如下：

```csharp
class DisabledBackPlugin : PluginBase
{
    public override void Configuration(Config config) => Enabled = config.DisableHistory;

    public override void OnWindowLoad(Window window, ChromiumWebBrowser browser) => browser.FrameLoadStart += Browser_FrameLoadStart;
    private void Browser_FrameLoadStart(object sender, FrameLoadStartEventArgs e)
        => ((ChromiumWebBrowser)sender).ExecuteScriptAsync(@"
history.pushState(null, null, document.URL);
window.addEventListener('popstate', function () {
history.pushState(null, null, document.URL);
});
");
}
``


