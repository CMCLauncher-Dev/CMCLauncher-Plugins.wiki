# Develop from a Template

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Develop-From-Template) · **English**

Complete the setup in [Quick Start](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Quick-Start-EN). Use the Avalonia template for supported Windows, Linux and macOS hosts. Use the WinUI template for x64 Windows.

```powershell
python scripts/new_plugin.py Avalonia my-plugin MyPlugin --name "My Plugin" --author "Your Name"
```

`my-plugin` is the unique, stable plugin ID. `MyPlugin` is the PascalCase project and directory name. Substitute `WinUI` for `Avalonia` to use the WinUI template. Keep a separate project and distribution directory for each UI framework.

The template writes the Core and UI projects, source manifest, build settings, license and changelog under `plugins/MyPlugin/src/`. Update the business logic and UI, then fill in the description, version, compatibility, dependencies, category and icon in `src/plugin.json`.

Obtain `CMCLauncher.Plugin.Abstractions.dll` for the target host and run these commands from the repository root.

```powershell
python scripts/publish_direct.py my-plugin --api "C:/path/CMCLauncher.Plugin.Abstractions.dll"
python scripts/publish_direct.py --check
```

The script compiles Core into the entry DLL, writes the DLL and `info.json` beside `src/`, and updates `plugins/index.json`. Review the [Development Guide](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide-EN) and [Contribution Guide](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Contribution-Guide-EN) before opening a PR.
