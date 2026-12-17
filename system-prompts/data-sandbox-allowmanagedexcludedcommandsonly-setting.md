<!--
name: "Data: Sandbox allowManagedExcludedCommandsOnly setting"
description: "Describes the managed sandbox setting that takes command exclusions only from managed settings."
ccVersion: "2.1.350"
-->
When true (and set in managed settings), only excludedCommands entries from managed settings count. Entries in user, project, local and --settings sources are ignored, and /sandbox exclude is refused. It neither turns the sandbox on nor closes dangerouslyDisableSandbox. To require the sandbox, set enabled and failIfUnavailable to true and allowUnsandboxedCommands to false beside this setting.
