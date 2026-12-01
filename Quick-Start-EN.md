# Quick Start

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Quick-Start) · **English**

## Download a plugin

1. Find the plugin by name or ID in the [direct distribution index](https://raw.githubusercontent.com/CMCLauncher-Dev/CMCLauncher-Plugins/main/plugins/index.json).
2. Resolve its `metadata` path relative to the index to open `info.json`. Check the UI framework, OS, CPU architecture, Plugin API and launcher version.
3. Resolve `download.path` relative to `info.json`. Read the index, metadata and DLL from the same Git commit and verify the downloaded file against `download.size` and `download.sha256`.

On Windows, use `Get-FileHash -Algorithm SHA256 .\Plugin.dll` to check the hash. Before installing manually, confirm that your launcher supports direct distribution and the declared Plugin API.

## Run the local checks

Install Git, .NET 8 SDK and Python 3.12 or later. WinUI builds require x64 Windows.

```powershell
git clone https://github.com/CMCLauncher-Dev/CMCLauncher-Plugins.git
cd CMCLauncher-Plugins
python -m pip install -r scripts/requirements.txt
python scripts/validate.py
python scripts/publish_direct.py --check
dotnet run --project tests/ExamplePlugin.Avalonia.Tests -c Release
```

The final command runs the headless Avalonia embedding test. Continue with [Develop from a Template](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Develop-From-Template-EN).
