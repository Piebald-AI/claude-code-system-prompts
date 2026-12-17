<!--
name: "Data: SDK set_cwd control request"
description: "Documents how an SDK host changes the working directory and handles the trust prompt."
ccVersion: "2.1.350"
-->
@internal Moves the session to a new working directory — the headless twin of /cd, for SDK hosts like Claude Desktop. Runs the same validation, Cd(...) permission rules, and relocation path as the interactive command, with the trust prompt delegated to the host via the needs_trust response arm. Before the first turn the move re-anchors start-of-session state (the first request is built as for a start in the new directory, no move notice); after a turn, or where a host-kept project configuration stays behind, the prefix is preserved and the move arrives as an appended notice. SessionStart hooks are never re-run by set_cwd (those of the launch directory already ran and their output stays in the session); a host that starts the process before its directory is known should use --await-claim and claim_session, which run them in the bound directory instead. Rejected while a turn is in flight, and, on a Remote Control session, when it comes from a remote client rather than from the process that owns the CLI's stdin.
