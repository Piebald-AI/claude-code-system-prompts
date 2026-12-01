<!--
name: "Data: Ship new pull request commit and push terms"
description: "Explains what /ship commits for a new pull request and when it asks before pushing"
ccVersion: "2.1.333"
-->
- Where your branch has no pull request yet, Claude Code first commits your changes, on a new branch where needed, pushes the branch, and opens one. It doesn't commit changed files that can run code or set rules elsewhere, such as CLAUDE.md or a GitHub Actions workflow: it leaves them out or stops, and tells you. Claude writes the commit message from this session's conversation, and the pull request shows it. In VS Code's panel or the desktop app with remote control on, the message names only the changed files. In a terminal, if the conversation doesn't cover your changes, Claude may write the pull request's title and description from the commit instead, and you see them before the push. Your git hooks run. For a public repository, commit your work yourself first.
