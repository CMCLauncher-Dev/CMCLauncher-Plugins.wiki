# 直发、更新与回退

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Publishing-EN)

## 构建并提交一个新版本

1. 在 `src/plugin.json` 更新版本，例如 `0.2.0-alpha.1`，并在 `src/CHANGELOG.md` 记录变更、兼容范围和必要迁移。代码导致 DLL 改变时须提升版本。
2. 使用与目标宿主匹配的 API DLL 构建并验证。

```powershell
python scripts/publish_direct.py my-plugin --api "C:/path/CMCLauncher.Plugin.Abstractions.dll"
python scripts/publish_direct.py --check
```

3. 检查变更包含源码、入口 DLL、`info.json` 和 `plugins/index.json`，随后提交 PR。合入默认分支即更新直发文件。只改展示元数据时使用 `--refresh-metadata`。

## 验证远端与处理更新失败

从同一个 Git 提交读取 `plugins/index.json`、插件详情和 DLL。用 `download.size` 和 `download.sha256` 验证下载，并用对应宿主测试从上一版升级后配置是否保留。SHA-256 用于完整性校验。有关作者与 SHA-512 清单的规则，请参阅[插件来源与发布指南](Developer-Wiki)。

若新版本有故障，记录受影响版本与复现条件，并按维护规则决定暂时下架或提交修复版本。需要回退代码时，可把已验证的旧实现重新构建成一个新版本，并公布适用范围。旧 Git 提交可供维护者核对历史文件。曾出现安全风险的版本应避免继续安装。

[上一章](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Testing) · [教程目录](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide) · [故障与下架规则](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Incident-and-Delisting)
