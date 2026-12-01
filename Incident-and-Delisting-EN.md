# Major Incidents and Temporary Delisting

[简体中文](/CMCLauncher-Dev/CMCLauncher-Plugins/wiki/Incident-and-Delisting) · **English**

If a plugin can repeatedly crash the launcher, corrupt data, expose credentials, transfer data without authorization or cause similarly serious harm, **the repository owner may temporarily remove the affected plugin or distribution files from the default branch and update the index until a fix is available**. In an emergency, the owner may remove the plugin before notifying the author and documenting the incident.

## Response and reinstatement

1. Confirm the affected plugin IDs, versions, platforms and risk. Record triggers and expected impact.
2. When containment is needed, remove the affected plugin from the current distribution directory and index in the same commit. Post an advisory or issue stating the known impact, actions users can take and the conditions for reinstatement. Share sensitive details privately until the fix is available.
3. Notify the plugin author and coordinate the fix. Submit the corrected source, DLL, metadata and index under a new version. Include reproduction steps, regression tests and compatibility results.
4. Reinstate the plugin after the owner or an authorized maintainer confirms that the risk has been addressed.

Removing a plugin from the current index makes it undiscoverable there for new users. Already installed copies still need to be disabled or uninstalled through the host. Older commits and caches may retain the files. Preserve local user data during delisting. For an affected installed version, publish instructions for temporary disablement or identify a suitable replacement version.
