# Debugging, Testing, and Troubleshooting

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Testing) · **English**

## Run the local checks in order

```powershell
python scripts/validate.py
python scripts/publish_direct.py --check
dotnet run --project tests/ExamplePlugin.Tests -c Release
dotnet run --project tests/ExamplePlugin.Avalonia.Tests -c Release
python -m unittest discover -s tests -v
```

Core tests cover configuration I/O and cancellation. Headless Avalonia tests exercise dynamic loading and embedding; the repository's tests normally target the example plugin. Adapt the same scenarios to your plugin. Verify navigation, theme, language, leaving and re-entering a page, and native WinUI behavior in the corresponding host.

| Symptom | Check first |
| --- | --- |
| The DLL exists but no page opens | Manifest type name, shared API and frontend control type |
| `Stale info.json` or stale index | Regenerate files with the publishing script; use `--refresh-metadata` for display-only changes |
| The build cannot find the API assembly | Check `--api` and confirm the assembly came from the intended host |
| Work continues after navigation | Cancel and await the operation on leave; remove external subscriptions |
| The downloaded SHA256 does not match | Pin the index, details and DLL to one commit; inspect caches and the downloaded bytes |

Record the OS and process architecture, launcher and plugin versions, build method, reproduction steps, expected behavior and actual behavior. Redact logs before attaching them to an issue or PR.

[Previous chapter](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Data-EN) · [Development Guide](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide-EN) · [Next chapter](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Publishing-EN)
