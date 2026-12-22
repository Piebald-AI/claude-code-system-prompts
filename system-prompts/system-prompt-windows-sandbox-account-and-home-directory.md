<!--
name: "System Prompt: Windows sandbox account and home directory"
description: "Introduces failures caused by running commands under a separate Windows account"
ccVersion: "2.1.350"
-->
On Windows, sandboxed commands run as a separate account, not as the user: inside the sandbox `%USERPROFILE%` is that account's own home and `$HOME` is not the user's either. Other failures to recognize:
