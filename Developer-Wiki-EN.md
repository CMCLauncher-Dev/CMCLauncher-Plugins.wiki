# Plugin source and publishing

[中文](Developer-Wiki) · [Quick start](Quick-Start-EN) · [Contribution guide](Contribution-Guide-EN)

> **The official repository does not guarantee plugin safety. Only run plugins you trust.** Plugins run with the same permissions as the launcher.

These rules apply to the versions in [launcher #119](https://github.com/CMCLauncher-Dev/CMCLauncher/pull/119) and [plugin repository #6](https://github.com/CMCLauncher-Dev/CMCLauncher-Plugins/pull/6).

## How the source label works

The launcher and website show **Official Plugin** only when both conditions hold.

1. The `author` in `info.json` matches `CMCLauncher-Dev` exactly, including case.
2. The SHA-512 of the entry DLL matches the value for its plugin ID in `plugins/official-sha512.json`.

The catalog checks the repository DLL. The installed view checks the local DLL. All other cases show **Community Plugin**, including an unavailable list, an unknown ID or a previous release whose hash has been replaced. The label does not control loading. Installation still checks the file size and SHA-256.

## Submit a plugin

Enter the actual author in `src/plugin.json`. Follow the [publishing guide](Development-Publishing-EN) to build the DLL and metadata. Run these checks from the repository root before opening a pull request.

```sh
python scripts/validate.py
python scripts/publish_direct.py --check
```

## Maintain the official list

After reviewing the release, maintainers can replace the example ID below and run the first command to update that entry. The second command checks the list without changing it. CI runs the same check.

```sh
python scripts/official_hashes.py example-plugin
python scripts/official_hashes.py
```

Each ID maps to one 128-character lowercase hexadecimal digest. Review every DLL change and submit the list update with the release in one pull request. Removing an entry removes the official label. To stop distribution, see [delisting and appeals](Incident-and-Delisting-EN).
