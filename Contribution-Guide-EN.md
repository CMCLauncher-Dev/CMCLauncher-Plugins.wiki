# Contribution Guide

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Contribution-Guide) · **English**

1. Create a branch from the repository's default branch. For new plugins, pick an unused plugin ID and a UI template.
2. Keep source, metadata and generated files in sync. Include source, the license, required third-party notices, the changelog, `info.json`, the index and the entry DLL. Exclude local settings, credentials, `bin/`, `obj/`, temporary ZIPs and host runtime files.
3. Run the checks below and record the systems, UI frameworks, CPU architectures and steps you actually tested.

```powershell
python scripts/validate.py
python scripts/publish_direct.py --check
python -m unittest discover -s tests -v
```

4. Open a PR with the plugin ID, version, user-visible changes and test results. Explain how you verified changes involving settings, networking, background tasks or new dependencies.
5. Use `--refresh-metadata` for edits limited to translation, description or logo. Bump the version and regenerate checksums when the DLL changes.

Report ordinary bugs through repository Issues with the plugin and launcher versions, OS, reproduction steps and redacted logs. For credential exposure or exploitable security issues, use the repository's private reporting channel when available or contact a maintainer privately. [Major incidents and temporary delisting](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Incident-and-Delisting-EN)
