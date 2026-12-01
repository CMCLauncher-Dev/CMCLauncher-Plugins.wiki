# Native UI and Lifecycle

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Lifecycle) · **English**

## Implement the page factory

Start with a counter page from the template. Put the state update in Core, then add text and a button in the UI class. Use `Avalonia.Controls.UserControl` for Avalonia or `Microsoft.UI.Xaml.Controls.UserControl` for WinUI. Return the native control so the host can place it in its content area. Text hints use `Watermark` in Avalonia and `PlaceholderText` in WinUI.

## Manage resources across the lifecycle

| Stage | Plugin action |
| --- | --- |
| `InitializeAsync` | Retain the host-provided data path, plugin version and logger |
| `EnableAsync` | Set up enabled state and check cancellation |
| `CreatePage` | Return the frontend's native control and bind page events |
| `EnterAsync` | Load persisted state and refresh text and buttons |
| `LeaveAsync` | Cancel and await page work, then stop updating the departed page |
| `DisableAsync` and `DisposeAsync` | Release subscriptions, timers, temporary state and cancellation sources |

Use the template's `PageSession` to handle repeat clicks and cancellation. Pass the token through to disk and network operations, and await in-flight work when leaving. Update controls on the correct UI context. Pair subscriptions to any host theme or language events with cleanup.

## Verify the page

Open the page, change a setting and save it. Start work and cancel immediately. Confirm that the page remains responsive. Start work again and leave during the operation. On return, verify that the setting is present and the old task has stopped updating the page.

[Previous chapter](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Host-EN) · [Development Guide](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide-EN) · [Next chapter](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Data-EN)
