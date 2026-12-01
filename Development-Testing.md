# 调试、测试与排错

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Testing-EN)

## 本地验证顺序

```powershell
python scripts/validate.py
python scripts/publish_direct.py --check
dotnet run --project tests/ExamplePlugin.Tests -c Release
dotnet run --project tests/ExamplePlugin.Avalonia.Tests -c Release
python -m unittest discover -s tests -v
```

Core 测试覆盖配置读写和取消。Avalonia 无窗口测试可检查动态加载与嵌入；仓库的测试默认针对示例插件。改动你自己的插件时，应把相同用例跑在你的插件上。使用实际宿主验证导航、主题、语言、关闭、重开，以及 WinUI 原生界面。

| 现象 | 先检查 |
| --- | --- |
| 有 DLL 但创建页面失败 | 清单的完整类型名、宿主共享 API、控件类型与前端是否一致 |
| `Stale info.json` 或索引陈旧 | 用生成脚本重新生成；仅显示项改动可用 `--refresh-metadata` |
| 构建提示 API DLL 缺失 | 检查 `--api` 参数和 DLL 是否来自目标宿主 |
| 关闭页面后仍继续工作 | 在离开时取消令牌并等待任务，解除外部事件订阅 |
| 下载后 SHA256 不一致 | 固定同一提交读取索引、详情与 DLL，检查缓存和实际响应内容 |

记录复现数据、系统与进程架构、宿主和插件版本、构建方式、预期与实际行为。日志先脱敏再附到问题或 PR。

[上一章](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Data) · [教程目录](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide) · [下一章](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Publishing)
