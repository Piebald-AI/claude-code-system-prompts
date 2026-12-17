<!--
name: "Data: Sandbox project settings ignored under higher-priority policy"
description: "Appends the higher-priority sandbox-policy conditions under which project settings are ignored"
ccVersion: "2.1.350"
-->
When managed settings or a --settings file set allowUnsandboxedCommands: false, or managed settings set network.allowManagedDomainsOnly: true, values from project settings (.claude/settings.json and .claude/settings.local.json) are ignored. 
