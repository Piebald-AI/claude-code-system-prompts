<!--
name: "Tool Description: Self-hosted runner spawn local"
description: "Describes starting a local self-hosted runner for the signed-in account and returning its health port and deployment command"
ccVersion: "2.1.337"
-->
Spawn a self-hosted runner as a detached background process on THIS machine using this binary's `self-hosted-runner` subcommand. Always passes `--base-dir` (the runner's default of /workspace is unwritable on operator laptops) and uses space-separated flags only. The runner takes only sessions started by the signed-in account, and exits after 60 minutes if none arrives. Returns {pid, log_path, health_port, command, locked_to_account} — `command` is the production shell line for the operator's cheat sheet, without those two limits. This is for the zero→aha proof; production deployment (k8s / docker-compose) is taught, not tooled.
