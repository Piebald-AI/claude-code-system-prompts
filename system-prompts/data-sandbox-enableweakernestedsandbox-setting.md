<!--
name: "Data: Sandbox enableWeakerNestedSandbox setting"
description: "Describes the Linux setting for hosts that can't mount a fresh /proc, including its security tradeoff and when project settings are ignored."
ccVersion: "2.1.350"
-->
Linux only: Run without the fresh /proc mount, for hosts such as unprivileged Docker containers that cannot create one. **Reduces security** — the host /proc stays readable by sandboxed commands. Default: false. When managed settings or a --settings file set allowUnsandboxedCommands: false, or managed settings set network.allowManagedDomainsOnly: true, true from project settings (.claude/settings.json and .claude/settings.local.json) is ignored (false there still applies).
