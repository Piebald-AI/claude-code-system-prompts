<!--
name: "Data: Sandbox autoAllowBashIfSandboxed setting"
description: "Describes when a sandboxed Bash call can proceed without a permission prompt."
ccVersion: "2.1.350"
-->
macOS and Linux/WSL only: approve a Bash command that will run inside the sandbox without a permission prompt, unless a deny rule, a command-specific ask rule or a safety check stops it. Default: false, so sandboxed commands go through the same permission flow as any other command. Approves nothing in auto mode, and has no effect on native Windows.
