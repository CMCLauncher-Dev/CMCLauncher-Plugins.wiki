# Development Guide

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide) · **English**

## Build an embedded page

Start with the template's `Plugin.cs`. The host must be able to instantiate the entry type and call initialization, enablement, page creation, disablement and disposal through the chosen API. Return a native control for the target UI framework. The host places the control inside its content area. Keep state, validation and background work in Core. Keep control creation and event binding in the UI project.

Read settings from the host-provided data directory when the page opens. Cancel and await background work when the page closes, and dispose subscriptions and timers. Use asynchronous I/O and pass `CancellationToken` through to dependencies. Log outcomes while keeping user input, credentials and private paths out of logs. The host supplies the UI and Plugin API assemblies.

## Configure the manifest and resources

In `src/plugin.json`, keep the entry assembly and type aligned with the build output. Declare the tested OS, architecture, UI framework and Plugin API compatibility. Store settings separately from program files. Keep user data on upgrade and request separate confirmation before deleting it.

- Add localized `name`, `description` or both in files such as `src/locales/zh-CN.json`. The source manifest supplies defaults.
- For a font logo, use `"logo": {"kind":"font","glyph":"★"}`. Supply `fontFamily` if the glyph requires a font available to the host.
- For an image logo, use `"logo": {"kind":"png","path":"assets/logo.png"}` and put the 32×32 PNG under `src/assets/`. Keep `icon` as a fallback.
- Run `python scripts/publish_direct.py --refresh-metadata` for display metadata changes. These edits need no DLL rebuild or version bump.

## Debug, build and upgrade

Set breakpoints in initialization, page creation and page entry. Check settings persistence, asynchronous buttons, cancellation and re-entry. Use the headless Avalonia test for quick embedding checks. Verify real navigation, theme, language and WinUI runtime changes in the corresponding host.

For changes to the DLL, increment the SemVer in `src/plugin.json`, update `src/CHANGELOG.md`, and rerun the publishing script and `--check`. Use a version such as `0.2.0-alpha.1` for an alpha preview. Commit the index, metadata and DLL together.

DLLs run with the host process's privileges. Use authorized host services and data directories. Avoid reading account credentials, running unauthorized programs, or downloading and executing unverified code.
