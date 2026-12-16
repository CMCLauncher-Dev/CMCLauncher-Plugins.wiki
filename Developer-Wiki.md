# 插件来源与发布指南

[English](Developer-Wiki-EN) · [快速开始](Quick-Start) · [贡献指南](Contribution-Guide)

> **官方仓库也不保证插件安全，请仅运行可信的插件。** 插件拥有与启动器相同的权限。

以下规则适用于[启动器 #119](https://github.com/CMCLauncher-Dev/CMCLauncher/pull/119) 与[插件仓库 #6](https://github.com/CMCLauncher-Dev/CMCLauncher-Plugins/pull/6) 对应的版本。

## 如何判断插件来源

启动器和插件中心仅在以下两项同时满足时显示 **官方插件**。

1. `info.json` 中的 `author` 与 `CMCLauncher-Dev` 完全一致，区分大小写。
2. 入口 DLL 的 SHA-512 与 `plugins/official-sha512.json` 中该插件 ID 对应的摘要一致。

市场检查仓库中的 DLL，已安装页面检查本地 DLL。其他情况均显示 **社区插件**，包括清单不可用、ID 未收录或旧版本摘要已被替换。来源标识不影响加载。安装时仍校验文件大小和 SHA-256。

## 提交插件

在 `src/plugin.json` 中填写实际作者。按[构建与发布指南](Development-Publishing)生成 DLL 和元数据，在仓库根目录运行以下检查，再提交 PR。

```sh
python scripts/validate.py
python scripts/publish_direct.py --check
```

## 维护官方清单

维护者审核发布物后，将示例 ID 换成目标插件 ID，执行第一条命令更新该条目。第二条命令只检查清单，CI 也会执行此检查。

```sh
python scripts/official_hashes.py example-plugin
python scripts/official_hashes.py
```

每个 ID 对应一个 128 位小写十六进制摘要。更新 DLL 后需重新审查，将清单差异和发布物放在同一个 PR 中。移除条目只会取消官方标识。停止分发请参阅[下架与申诉流程](Incident-and-Delisting)。
