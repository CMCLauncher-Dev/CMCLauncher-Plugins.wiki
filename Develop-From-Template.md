# 从模板开发

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Develop-From-Template-EN)

先完成 [快速开始](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Quick-Start) 中的环境准备。用 Avalonia 模板覆盖受支持的 Windows、Linux 和 macOS 宿主。用 WinUI 模板面向 Windows x64。

```powershell
python scripts/new_plugin.py Avalonia my-plugin MyPlugin --name "My Plugin" --author "Your Name"
```

`my-plugin` 是全局唯一且应保持稳定的插件 ID。`MyPlugin` 是 PascalCase 项目名和目录名。WinUI 插件将第一个参数换成 `WinUI`。两种 UI 各用独立项目和分发目录。

模板创建 `plugins/MyPlugin/src/`，其中包含 Core、UI 项目、源码清单、构建配置、许可证和更新日志。先改业务逻辑和 UI，再填写 `src/plugin.json` 的描述、版本、兼容性、依赖、分类和图标。

取得与目标宿主匹配的 `CMCLauncher.Plugin.Abstractions.dll`，再在仓库根目录执行。

```powershell
python scripts/publish_direct.py my-plugin --api "C:/path/CMCLauncher.Plugin.Abstractions.dll"
python scripts/publish_direct.py --check
```

构建后的入口 DLL 和 `info.json` 位于 `src/` 同级。脚本将 Core 编入同一 DLL，并更新 `plugins/index.json`。提交这些文件与源码前，按 [开发详细教程](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide) 检查接口和资源，再按 [贡献指南](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Contribution-Guide) 提交 PR。
