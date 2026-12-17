<!--
name: "Data: Sandbox project false value ignored under higher-priority policy"
description: "Explains when project-level false values for sandbox.enabled and sandbox.failIfUnavailable are ignored because a higher-priority source sets true"
ccVersion: "2.1.350"
-->
When managed settings or a --settings file set allowUnsandboxedCommands: false, or managed settings set network.allowManagedDomainsOnly: true, and managed, --settings or user settings set true, false from project settings (.claude/settings.json and .claude/settings.local.json) is ignored (true there still applies).
