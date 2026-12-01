# 用户数据、资源与多语言

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Data-EN)

## 保存可恢复的配置

从宿主提供的 `DataDirectory` 获取基目录。用 `Path.Combine` 构建固定文件名，例如 `config.json`。首次启动给缺失文件提供默认值。保存时先写同目录临时文件，完成后再替换正式文件。并发写入应串行化，取消或失败时清理临时文件。模板的 Core `Session` 提供这种写法。

读到较早的配置格式时，在读取阶段处理缺失字段和必要迁移。遇到损坏配置请提供清楚的提示，保留可用于恢复的原文件。升级和临时下架不应自动清除用户数据。日志记录失败类型和操作名，避免记录用户输入、凭据和私有路径。

## 加入翻译和标志

例如在 `src/locales/zh-CN.json` 写入：

```json
{
  "name": "实例工具",
  "description": "查看当前实例的状态。"
}
```

可以只翻译一个字段。若客户端支持，字段按语言标签逐级回退到源码清单的默认值。此处只翻译索引中的名称和描述，页面里的按钮等字符串仍由插件自行本地化。

`src/plugin.json` 的 `logo` 可设为 `{"kind":"font","glyph":"★"}`，也可用 `{"kind":"png","path":"assets/logo.png"}`。PNG 必须为 32×32，放在 `src/assets/`。保留 `icon` 作为回退。直发时 PNG 路径相对详情 `info.json`。

只变更展示元数据时，运行 `python scripts/publish_direct.py --refresh-metadata`，随后运行 `--check`。提交源文件和生成的 JSON，无需重编 DLL。

[上一章](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Lifecycle) · [教程目录](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide) · [下一章](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Testing)
