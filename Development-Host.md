# 项目结构与宿主接口

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Host-EN)

## 从模板定位代码

| 文件 | 放什么 |
| --- | --- |
| `src/<项目>.Core/` | 业务状态、校验、配置读写和异步操作 |
| `src/<项目>.Avalonia/` 或 `src/<项目>.WinUI/` | 原生控件、入口类型和事件绑定 |
| `src/plugin.json` | 插件 ID、版本、平台、依赖和入口 |
| `src/build.json` | UI 项目路径和兼容 ZIP 的文件清单 |
| `info.json` 与入口 DLL | 由直发脚本生成，和源码一起提交 |

用模板生成 `my-plugin` 后，先定位 UI 项目里的 `Plugin.cs`。把功能方法放进 Core，再从按钮事件调用。用相同插件 ID 进行升级，避免宿主把新版本当作另一个插件。每个直发目录只支持一个 UI，双前端各用一个插件 ID 和构建目录。

## 引用宿主契约

发布前取得目标宿主所用的 `CMCLauncher.Plugin.Abstractions.dll`。在模板中指定 `PluginApiAssembly` 会启用宿主契约编译，入口实现 `IPluginPageFactory<Control>`。这里的 `Control` 是当前前端的控件类型。宿主提供 API 和 UI 程序集，直发 DLL 将此插件的 Core 源码编入同一程序集。

| 校验项 | 示例 |
| --- | --- |
| `entryPoints[0].assembly` | `MyPlugin.Avalonia.dll` |
| `entryPoints[0].type` | `MyPlugin.Avalonia.Plugin` |
| `entryPoints[0].uiFramework` | `avalonia` 或 `winui` |
| `apiVersion` 和 `minLauncherVersion` | 根据目标宿主实际支持情况填写 |

入口需要可由宿主创建。若加载失败，先核对 DLL 文件名、完整类型名和契约程序集版本，再看宿主实际运行的 UI 和进程架构。用于开发的预览适配器可以跑无窗口测试。要验证宿主加载，用引用了目标契约的直发 DLL。

## 插件 API 速查

表中的 `token` 指 `CancellationToken`。`IPluginHost` 下方列出的接口是可选宿主能力。调用前用 `is` 检查，未提供时执行回退逻辑。

| 接口 | 成员 |
| --- | --- |
| `IPlugin` | `InitializeAsync(host, token)` · `EnableAsync(token)` · `DisableAsync(token)` · `DisposeAsync()` |
| `IPluginPageFactory<TControl>` | 继承 `IPlugin`，`CreatePage(token)` 返回当前前端的原生控件。 |
| `IPluginPage` | `EnterAsync(token)` · `LeaveAsync(token)`。`DisposeAsync()` 继承自 `IAsyncDisposable`。 |
| `IPluginHost` | `PluginId` · `PluginVersion` · `DataDirectory` · `LauncherVersion` · `Language` · `Theme` · `AppearanceChanged` · `Log(message)` · `GoBack()` · `Notify(message)` · `ConfirmAsync(title, message, token)` |
| `IPluginPlatform` | `ApiVersion` · `OperatingSystem` · `ProcessArchitecture` · `UiFramework` |
| `IPluginStorage` | `ConfigurationDirectory` 用于持久配置，`CacheDirectory` 用于缓存。 |
| `IPluginLogger` | `WriteLog(level, message, exception)`。级别为 `Debug`、`Information`、`Warning`、`Error`。`exception` 可选。 |
| `IPluginUiDispatcher` | `HasUiThreadAccess` · `InvokeOnUiThreadAsync(action, token)`。 |
| `IPluginClipboard` | `CopyTextAsync(text, token)` 将文本写入系统剪贴板。 |
| `IPluginFilePicker` | `PickFileAsync(token)` 返回所选文件的本地路径。关闭选择器时返回 `null`。 |
| `IPluginInstances` | `GetInstancesAsync(token)` 返回只读实例快照。每项包含 `Id`、`Name`、`GameVersion`、`Loader`、`IsSelected`。 |

```csharp
if (host is IPluginClipboard clipboard)
    await clipboard.CopyTextAsync(text, token);
else
    host.Notify("当前宿主不提供剪贴板功能。");
```


[教程目录](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide) · [下一章](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Lifecycle)
