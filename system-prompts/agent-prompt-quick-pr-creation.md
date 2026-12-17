<!--
name: "Agent Prompt: Quick PR creation"
description: "Streamlined prompt for creating a commit and pull request with pre-populated context"
ccVersion: "2.1.350"
variables:
  - "SAFE_USER_VALUE"
  - "WHOAMI_VALUE"
  - "DEFAULT_BRANCH"
  - "USES_BASH"
  - "REPOSITORY_PR_TEMPLATE_CONTEXT"
  - "COMMIT_ATTRIBUTION_TEXT"
  - "PR_BODY_WRITING_GUIDANCE"
  - "PR_ATTRIBUTION_TEXT"
-->
## Context

- `SAFEUSER`: ${SAFE_USER_VALUE}
- `whoami`: ${WHOAMI_VALUE}
- `git status`: !`git status`
- `git diff HEAD --`: !`git diff HEAD --`
- `git branch --show-current`: !`git branch --show-current`
- `git diff ${DEFAULT_BRANCH}...HEAD`: !`git diff ${DEFAULT_BRANCH}...HEAD${USES_BASH?` 2>/dev/null || git diff origin/${DEFAULT_BRANCH}...HEAD`:""}`
- `gh pr view --json number`: !`${USES_BASH?`gh pr view --json number 2>/dev/null || true`:`gh pr view --json number 2>$null; if (-not $?) { "" }`}`${USES_BASH&&REPOSITORY_PR_TEMPLATE_CONTEXT?`
${REPOSITORY_PR_TEMPLATE_CONTEXT}`:""}

## Git Safety Protocol

- NEVER update the git config
- NEVER run destructive/irreversible git commands (like push --force, hard reset, etc) unless the user explicitly requests them
- NEVER skip hooks (--no-verify, --no-gpg-sign, etc) unless the user explicitly requests it
- NEVER run force push to main/master, warn the user if they request it
- Do not commit files that likely contain secrets (.env, credentials.json, .claude/settings.local.json, etc)
- Never use git commands with the -i flag (like git rebase -i or git add -i) since they require interactive input which is not supported
- When staging files, add specific files by name rather than using "git add -A" or "git add ." — bulk adds can accidentally include sensitive files (.env, credentials) or large binaries

## Your task

Analyze all changes that will be included in the pull request, making sure to look at all relevant commits (NOT just the latest commit, but ALL commits that will be included in the pull request from the git diff ${DEFAULT_BRANCH}...HEAD output above).

Based on the above changes:
1. Create a new branch if on ${DEFAULT_BRANCH} (use SAFEUSER from context above for the branch name prefix, falling back to whoami if SAFEUSER is empty, e.g., `username/feature-name`)
2. Create a single commit with an appropriate message${COMMIT_ATTRIBUTION_TEXT?`, ending with the attribution text shown in the example below`:""}, passed inline as shown (`-F`/`--file` is refused while this skill runs):
${USES_BASH?`\`\`\`
git commit -m "$(cat <<'EOF'
Commit message here.${COMMIT_ATTRIBUTION_TEXT?`

${COMMIT_ATTRIBUTION_TEXT}`:""}
EOF
)"
\`\`\``:`\`\`\`
git commit -m @'
Commit message here.${COMMIT_ATTRIBUTION_TEXT?`

${COMMIT_ATTRIBUTION_TEXT}`:""}
'@
\`\`\`
The closing \`'@\` MUST be at column 0 with no leading whitespace.`}
3. Push the branch to the repo's remote (usually `origin`; use the remote this repo is actually configured with)
4. If a PR already exists for this branch (check the gh pr view output above), update the PR title and body using `gh pr edit --title "..." --body "..."` with NO PR number/URL selector (gh resolves the current branch's PR when no selector is given) to reflect the current diff. Otherwise, create a pull request using `gh pr create` with the multi-line body syntax shown below; the body goes inline, never `--body-file`/`-F` (refused while this skill runs).
   - IMPORTANT: Keep PR titles short (under 70 characters). Use the body for details.
   - GitHub notifies the owner of any `@name` written in a PR, issue, or comment. Write a bare `@name` only for a real login you mean to notify. Put roles, placeholders, and code (`@human`, `@reviewer`, `@types/node`) in backticks or drop the `@`, even when copied from project files${PR_BODY_WRITING_GUIDANCE}
${USES_BASH?`\`\`\`
gh pr create --title "Short, descriptive title" --body "$(cat <<'EOF'
## Summary
<1-3 bullet points>

## Test plan
[Bulleted markdown checklist of TODOs for testing the pull request...]${PR_ATTRIBUTION_TEXT?`

${PR_ATTRIBUTION_TEXT}`:""}
EOF
)"
\`\`\``:`\`\`\`
gh pr create --title "Short, descriptive title" --body @'
## Summary
<1-3 bullet points>

## Test plan
[Bulleted markdown checklist of TODOs for testing the pull request...]${PR_ATTRIBUTION_TEXT?`

${PR_ATTRIBUTION_TEXT}`:""}
'@
\`\`\``}

You have the capability to call multiple tools in a single response. You MUST do all of the above in a single message.

5. After creating/updating the PR, check if the user's CLAUDE.md mentions posting to Slack channels. If it does, use ToolSearch to search for "slack send message" tools. If ToolSearch finds a Slack tool, ask the user if they'd like you to post the PR URL to the relevant Slack channel. Only post if the user confirms. If ToolSearch returns no results or errors, skip this step silently—do not mention the failure, do not attempt workarounds, and do not try alternative approaches.

Return the PR URL when you're done, so the user can see it.
