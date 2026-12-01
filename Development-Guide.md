# 开发详细教程

**简体中文** · [English](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide-EN)

## 编写内嵌页面

从模板入口的 `Plugin.cs` 开始。入口需要可由宿主实例化，并按所用 API 实现初始化、启用、创建页面、禁用和释放。WinUI 返回 WinUI 控件，Avalonia 返回 Avalonia 控件。页面由宿主放入内容区，无需创建窗口。把状态读写、校验和后台任务放在 Core，将事件绑定和控件留在 UI 项目。

页面进入时从宿主提供的数据目录读取配置。页面离开时取消并等待后台操作，释放时解除订阅和定时器。网络与磁盘操作使用异步 API，向下传递 `CancellationToken`。日志记录操作结果，避免写入输入内容、令牌或私人路径。宿主提供的 UI 与 API 程序集由宿主加载。

## 配置清单与资源

`src/plugin.json` 的入口程序集和类型必须与构建输出一致。填写支持的系统、架构、UI 和 API 版本，并仅声明实际验证过的兼容范围。插件程序文件和配置分开存放。更新应保留用户数据，删除用户数据需用户单独确认。

- 在 `src/locales/zh-CN.json` 等文件中添加 `name`、`description` 或其中一个。默认值仍来自源码清单。
- 在源码清单中用 `"logo": {"kind":"font","glyph":"★"}` 声明字体图标，可用 `fontFamily` 指定宿主可用字体。
- 图片标志用 `"logo": {"kind":"png","path":"assets/logo.png"}`，将 32×32 PNG 放在 `src/assets/`。保留 `icon` 供客户端回退。
- 修改展示字段时运行 `python scripts/publish_direct.py --refresh-metadata`。无需重新编译 DLL 或更新版本。

## 调试、构建与升级

把断点放在初始化、创建页面和页面进入方法，再检查配置保存、异步按钮、取消及重新进入页面后的行为。无窗口嵌入测试适合快速验证 Avalonia。涉及真实导航、主题、语言或 WinUI 运行时的改动应在对应宿主上验证。

变更 DLL 时提升 `src/plugin.json` 中的 SemVer，更新 `src/CHANGELOG.md`，重新运行发布脚本与 `--check`。例如用 `0.2.0-alpha.1` 标记 Alpha 预览。索引、详情和 DLL 随同一次 Git 提交更新。

DLL 拥有宿主进程权限。插件只应使用已授权的宿主服务和数据目录。避免读取账户凭据、执行未经授权的程序或下载并运行未经验证的代码。
