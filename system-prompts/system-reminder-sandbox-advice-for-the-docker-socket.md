<!--
name: "System Reminder: Sandbox advice for the Docker socket"
description: "Explains how to allow Docker's socket and what that lets every command do."
ccVersion: "2.1.353"
-->
Run `realpath` on the socket, since a symlink's path doesn't count. The user can add the result to sandbox.network.allowUnixSockets in their user settings, which is their decision. Every command can then control Docker. What runs in a container skips the network filter and can mount the user's files.
