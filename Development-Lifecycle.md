# 原生界面与生命周期

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Lifecycle-EN)

## 实现页面工厂

从模板建一个计数页。先在 Core 实现计数或状态更新，再在 UI 类里增加文本和按钮。Avalonia 页可使用 `Avalonia.Controls.UserControl`，WinUI 页可使用 `Microsoft.UI.Xaml.Controls.UserControl`。工厂返回原生控件，由宿主插入内容区。输入提示在 Avalonia 用 `Watermark`，在 WinUI 用 `PlaceholderText`。

## 按阶段管理资源

| 阶段 | 插件操作 |
| --- | --- |
| `InitializeAsync` | 保存宿主提供的数据目录、插件版本、日志服务 |
| `EnableAsync` | 初始化启用状态并检查取消 |
| `CreatePage` | 返回当前 UI 的控件，绑定页面内事件 |
| `EnterAsync` | 读取上次状态，刷新文本和按钮 |
| `LeaveAsync` | 取消页面操作，等待完成，停止更新离开的页面 |
| `DisableAsync` 与 `DisposeAsync` | 清理订阅、计时器、临时状态和取消令牌 |

使用模板里的 `PageSession` 处理重复点击和取消。每次操作将 `CancellationToken` 传给磁盘或网络调用，在页面离开时等待仍在运行的任务。每次更新控件前确保仍在正确的 UI 上下文中。宿主若提供主题或语言事件，订阅和解绑要成对。

## 验收一个页面

打开页面，修改配置并保存。启动异步操作后立即点击取消，确认页面仍可交互。再从操作进行中离开页面，重新打开并确认配置仍在、旧任务没有继续更新页面。

[上一章](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Host) · [教程目录](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide) · [下一章](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Data)
