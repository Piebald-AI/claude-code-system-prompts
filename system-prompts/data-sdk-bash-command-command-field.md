<!--
name: "Data: SDK bash_command command field"
description: "Describes where the SDK's user-issued shell command runs and when its output joins the conversation."
ccVersion: "2.1.350"
-->
Shell command run verbatim, without the model and without permission checks. Trust model matches the local TUI `!cmd` path (no sandbox, no per-command prompt). By default it runs in a one-shot `/bin/sh -c` (Git Bash on Windows, or PowerShell) beside the conversation, which never sees it. On a cloud worker with tengu_cloud_session_shell on, or a worker started over SSH by the CLI, it runs as a turn of its own, so the model sees the command and its output, and its working directory carries over to later commands and to the model's Bash calls: through the Bash tool, as the TUI's `!cmd` does, or, where the session's tools run on another machine, in the model's shell on that machine. The worker refuses some commands with a row saying why (for example a stale one, one over 65,536 characters, one containing control characters, or one sent to a host that does not run them) and skips a duplicate silently (cli/headlessHost/bashCommand.ts).
