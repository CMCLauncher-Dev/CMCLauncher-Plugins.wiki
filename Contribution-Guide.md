# 贡献指南

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Contribution-Guide-EN)

1. 从仓库默认分支创建工作分支。新增插件时先检查插件 ID 是否已使用，选择一个 UI 模板。
2. 保持功能、元数据和生成物同步。提交插件源码、许可证、必要第三方声明、更新日志、`info.json`、索引与入口 DLL。排除本地配置、密钥、`bin/`、`obj/`、临时 ZIP 和宿主运行库。
3. 运行以下检查。新版本应附上实际验证的系统、UI、架构及复现步骤。

```powershell
python scripts/validate.py
python scripts/publish_direct.py --check
python -m unittest discover -s tests -v
```

4. 提交 PR，写明插件 ID、版本、用户可见变化和测试结果。涉及配置、网络、后台任务或新增依赖时，说明其用途和验证方式。
5. 若只改翻译、描述或标志，使用 `--refresh-metadata` 更新生成文件。若 DLL 内容变化，提升版本并重新生成校验值。

普通问题可通过仓库 Issues 报告，附插件版本、启动器版本、系统、复现步骤和经过脱敏的日志。凭据泄露或可被利用的安全问题应优先使用仓库配置的私密安全报告渠道，或私下联系维护者。[重大故障与临时下架](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Incident-and-Delisting)
