<!--
name: "System Reminder: Sandbox advice for the SSH agent"
description: "Explains how to confirm a blocked SSH agent socket and what allowing it opens."
ccVersion: "2.1.353"
-->
It did only if `ssh-add -l` says "Operation not permitted". Then run `realpath "$SSH_AUTH_SOCK"`. The user can add that one path to sandbox.network.allowUnixSockets in their user settings, which is their decision. Every command can then use the agent's keys, and may be able to have it run code outside the sandbox. Never suggest a folder, which opens every socket in it. If the path changes at each start, the user can choose one with `ssh-agent -a <path>`.
