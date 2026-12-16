# Plugin Delisting Policy and Incident Response

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Incident-and-Delisting) · **English**

## CMCLauncher-Dev plugin delisting policy

Even plugins in the official repository carry no safety guarantee. Badges identify the source only. Plugins run with the launcher's permissions.

CMCLauncher-Dev may delist a plugin or an affected version on any of the following grounds. The same rules apply to official plugins and verified publishers. Review covers the plugin, updates, listing and promotional links.

1. **Malicious content** includes stealing credentials, installing malware or damaging user files.
2. **Abusive promotion** includes forced advertising, redirected links, deceptive download prompts and unwanted bundled software.
3. **Illegal or criminal activity** includes content that violates applicable law or encourages or facilitates crimes such as fraud.
4. **Harmful messaging or values** includes promoting hatred, discrimination or bullying, inciting violence or encouraging minors to engage in dangerous activities. Context and actual use matter.
5. **Excessive access** includes requesting permissions or reading, collecting, changing or uploading data beyond the stated feature’s needs. Examples include a skin viewer scanning browser credentials or uploading full game logs without consent.
6. **Security vulnerabilities**. If a vulnerability in a plugin or its dependencies could expose credentials, corrupt data or allow unauthorized actions, affected versions may be temporarily delisted until a fix is verified. Report undisclosed vulnerabilities privately to support@acmcdev.top.
7. **Receipt of a DMCA notice**. If a DMCA takedown notice identifies a plugin, its source code or bundled assets, distribution of the affected content may be suspended during review. Receiving a notice does not establish infringement.

Withdrawing certification removes a badge only. Delisting stops distribution through the current marketplace. Neither action disables or removes installed copies. If you suspect harm, disable or uninstall the plugin and report the ID, version, time and behavior to [support@acmcdev.top](mailto:support@acmcdev.top). Redact personal information, passwords and tokens.

## Appeals and reinstatement

[Choose a GitHub Issue form](https://github.com/CMCLauncher-Dev/CMCLauncher-Plugins/issues/new/choose) or open a form directly.

- [Appeal a delisting](https://github.com/CMCLauncher-Dev/CMCLauncher-Plugins/issues/new/?template=01-delisting.yml) if you dispute the facts or the decision.
- [Request reinstatement after a fix](https://github.com/CMCLauncher-Dev/CMCLauncher-Plugins/issues/new/?template=02-reinstatement.yml) with the corrected version, changes and regression results.
- [Appeal withdrawal of publisher certification](https://github.com/CMCLauncher-Dev/CMCLauncher-Plugins/issues/new/?template=03-certification.yml) for a previously certified publisher. First-time applications must go to support@acmcdev.top.

Issues are public. Send sensitive evidence privately by email with the issue number. Never share credentials. Filing an appeal does not automatically restore a listing or certification.

## Major incidents and emergency delisting

If a plugin can repeatedly crash the launcher, corrupt data, expose credentials, transfer data without authorization or cause similarly serious harm, **the repository owner may temporarily remove the affected plugin or distribution files from the default branch and update the index until a fix is available**. In an emergency, the owner may remove the plugin before notifying the author and documenting the incident.

## Response and reinstatement

1. Confirm the affected plugin IDs, versions, platforms and risk. Record triggers and expected impact.
2. When containment is needed, remove the affected plugin from the current distribution directory and index in the same commit. Post an advisory or issue stating the known impact, actions users can take and the conditions for reinstatement. Share sensitive details privately until the fix is available.
3. Notify the plugin author and coordinate the fix. Submit the corrected source, DLL, metadata and index under a new version. Include reproduction steps, regression tests and compatibility results.
4. Reinstate the plugin after the owner or an authorized maintainer confirms that the risk has been addressed.

Removing a plugin from the current index makes it undiscoverable there for new users. Already installed copies still need to be disabled or uninstalled through the host. Older commits and caches may retain the files. Preserve local user data during delisting. For an affected installed version, publish instructions for temporary disablement or identify a suitable replacement version.
