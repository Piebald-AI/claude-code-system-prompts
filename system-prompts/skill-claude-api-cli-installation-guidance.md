<!--
name: "Skill: Claude API CLI installation guidance"
description: "Claude API skill section giving Anthropic CLI installation routes and requiring its full path when Apache Ant shares the ant command name"
ccVersion: "2.1.354"
-->
- **`ant` is missing, or is Apache Ant** (it answers about `build.xml`): the sign-in still comes first. Offer to install Anthropic's CLI: `curl -fsSL https://platform.claude.com/install/ant.sh | sh` (Linux, WSL or macOS, not Git Bash; no `sudo`), `brew install anthropics/tap/ant` (macOS with Homebrew), or `go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest` (with Go). They type it after `!`, or you run it once they have said yes to that line; if the sandbox blocks it, they type it. Beside Apache Ant, or when the install folder is not on `PATH`, never use the bare name: each command you run, and each you give them (the login too), takes the full path of Anthropic's `ant`, as the script printed it (usually `! ~/.local/bin/ant auth login`) or `$(go env GOPATH)/bin/ant` after `go install`; `which -a ant` lists every `ant` on `PATH`.
