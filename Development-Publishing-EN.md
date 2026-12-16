# Direct Publishing, Updates, and Rollback

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Publishing) · **English**

## Build and submit a new version

1. Bump the version in `src/plugin.json`, for example to `0.2.0-alpha.1`. Document changes, compatibility and required migrations in `src/CHANGELOG.md`. DLL changes require a version bump.
2. Build against the target host's API assembly and validate the output.

```powershell
python scripts/publish_direct.py my-plugin --api "C:/path/CMCLauncher.Plugin.Abstractions.dll"
python scripts/publish_direct.py --check
```

3. Review source, the entry DLL, `info.json` and `plugins/index.json`, then open a PR. Merging into the default branch updates direct distribution. Use `--refresh-metadata` for display-only changes.

## Verify remote files and handle a failed update

Read `plugins/index.json`, the plugin details and the DLL from one Git commit. Verify the downloaded bytes against `download.size` and `download.sha256`. Test an upgrade from the previous version in the target host and verify that settings survive. SHA-256 checks file integrity. See [plugin source and publishing](Developer-Wiki-EN) for the author and SHA-512 checks.

If a new version fails, record its version and reproduction conditions, then follow the incident procedure to delist it temporarily or ship a fix. To restore an earlier implementation, build the verified revision as a new version and document its compatibility. Older Git commits can be used to inspect historical files. Avoid reinstalling known unsafe versions.

[Previous chapter](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Testing-EN) · [Development Guide](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Development-Guide-EN) · [Incident and delisting policy](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Incident-and-Delisting-EN)
