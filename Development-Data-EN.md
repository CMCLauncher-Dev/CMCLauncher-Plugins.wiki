# User Data, Resources, and Localization

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Data) · **English**

## Save recoverable settings

Use the host-provided `DataDirectory` as a base path. Use `Path.Combine` with a fixed filename such as `config.json`. Provide defaults when the file is absent on first run. Save to a temporary file in the same directory, then replace the final file after the write succeeds. Serialize competing writes and clean up temporary files on cancellation or failure. The template's Core `Session` demonstrates this pattern.

Handle missing fields and migrations when reading older settings. If the configuration is corrupt, surface a useful error and preserve the original for recovery. Keep user data during updates and temporary delisting. Log operation names and error types while excluding user input, credentials and private paths.

## Add translations and a logo

For example, add `src/locales/zh-CN.json`:

```json
{
  "name": "实例工具",
  "description": "查看当前实例的状态。"
}
```

Either field can be translated independently. A capable client falls back through language tags to the source manifest defaults. These files translate listing names and descriptions. Localize buttons and other in-page strings in the plugin UI.

Set `logo` in `src/plugin.json` to `{"kind":"font","glyph":"★"}` or `{"kind":"png","path":"assets/logo.png"}`. PNGs must be 32×32 and live under `src/assets/`. Keep `icon` as a fallback. The published PNG path is relative to `info.json`.

For display metadata changes, run `python scripts/publish_direct.py --refresh-metadata` followed by `--check`. Commit the source and generated JSON. These edits require no DLL rebuild.

[Previous chapter](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Lifecycle-EN) · [Development Guide](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide-EN) · [Next chapter](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Testing-EN)
