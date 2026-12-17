<!--
name: "Data: Sandbox enabled setting"
description: "Explains what enables Bash sandboxing and how higher-priority settings and folder trust affect it."
ccVersion: "2.1.350"
-->
Run Bash commands inside the sandbox. Default: false. When managed settings or a --settings file set allowUnsandboxedCommands: false, or managed settings set network.allowManagedDomainsOnly: true, and managed, --settings or user settings set true, false from project settings (.claude/settings.json and .claude/settings.local.json) is ignored (true there still applies). In a non-interactive session whose host does not trust the folder, project settings cannot turn it off or loosen any other sandbox setting, and a sandbox that only they turn on lets no command skip a prompt.
