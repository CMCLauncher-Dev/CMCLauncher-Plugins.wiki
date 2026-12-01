# 快速开始

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Quick-Start-EN)

## 获取插件

1. 打开 [直发索引](https://raw.githubusercontent.com/CMCLauncher-Dev/CMCLauncher-Plugins/main/plugins/index.json)，用插件 ID 或名称找到条目。
2. 将条目的 `metadata` 路径相对于索引解析，打开对应的 `info.json`。确认 UI 框架、操作系统、CPU 架构、Plugin API 与启动器版本兼容。
3. 相对于 `info.json` 打开 `download.path` 下载 DLL。安装时从同一个 Git 提交读取索引、配置与 DLL，并核对 `download.size` 和 `download.sha256`。

在 Windows 上可用 `Get-FileHash -Algorithm SHA256 .\Plugin.dll` 核对文件。DLL 由兼容的宿主加载。下载或手动复制文件前，请先确认当前启动器版本是否支持仓库直发格式。

## 本地运行验证

安装 .NET 8 SDK、Python 3.12 或更新版本与 Git。WinUI 构建需要 Windows x64。运行以下命令验证清单、索引和 Avalonia 无窗口嵌入。

```powershell
git clone https://github.com/CMCLauncher-Dev/CMCLauncher-Plugins.git
cd CMCLauncher-Plugins
python -m pip install -r scripts/requirements.txt
python scripts/validate.py
python scripts/publish_direct.py --check
dotnet run --project tests/ExamplePlugin.Avalonia.Tests -c Release
```

下一步可用模板创建插件。[从模板开发](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Develop-From-Template)
