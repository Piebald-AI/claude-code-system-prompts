<!--
name: "Data: Sandbox allowNewRepositories setting"
description: "Describes the macOS sandbox setting for cloning or creating repositories and its security tradeoff."
ccVersion: "2.1.350"
-->
macOS only: Let sandboxed commands clone or create a git repository in a new folder, in the working directory or one folder down. Folders whose name begins with a dot are not covered. The sandbox otherwise stops them, because it keeps git hooks and git config there read-only. Linux and WSL do not need this. Repositories that are already there, at most two folders down, stay protected, and sandboxed commands cannot move them, or folders in .claude. **Reduces security**: git hooks and config in deeper folders, and files such as .mcp.json and .vscode in folders with no repository, are protected less well. Default: false. Only honored from user, managed/policy, or CLI (--settings) settings. Project settings (.claude/settings.json and .claude/settings.local.json) are ignored.
