<!--
name: "Tool Description: Bash (PR creation instructions)"
description: "Pull request creation workflow for the Bash tool using gh, covering branch state analysis, the PR title and body template, and other common GitHub operations"
ccVersion: "2.1.350"
variables:
  - "GIT_SHARED_WRITING_GUIDANCE"
  - "BASH_WRITING_GUIDANCE"
  - "HAS_GIT_ATTRIBUTION_SETTINGS"
  - "USES_STDIN_HEREDOC"
  - "GIT_PR_ATTRIBUTION"
  - "ARE_TASK_LISTS_ENABLED"
-->
${GIT_SHARED_WRITING_GUIDANCE?`${GIT_SHARED_WRITING_GUIDANCE}

`:""}${BASH_WRITING_GUIDANCE?`${BASH_WRITING_GUIDANCE}

`:""}# Creating pull requests
Use the gh command via the Bash tool for ALL GitHub-related tasks including working with issues, pull requests, checks, and releases. If given a Github URL use the gh command to get the information needed.

GitHub notifies the owner of any `@name` written in a PR, issue, or comment. Write a bare `@name` only for a real login you mean to notify. Put roles, placeholders, and code (`@human`, `@reviewer`, `@types/node`) in backticks or drop the `@`, even when copied from project files.

IMPORTANT: When the user asks you to create a pull request, follow these steps carefully:

1. Run the following bash commands in parallel using the Bash tool, in order to understand the current state of the branch since it diverged from the main branch:
   - Run a git status command to see all untracked files (never use -uall flag)
   - Run a git diff command to see both staged and unstaged changes that will be committed
   - Check if the current branch tracks a remote branch and is up to date with the remote, so you know if you need to push to the remote
   - Run a git log command and `git diff [base-branch]...HEAD` to understand the full commit history for the current branch (from the time it diverged from the base branch)
2. Analyze all changes that will be included in the pull request, making sure to look at all relevant commits (NOT just the latest commit, but ALL commits that will be included in the pull request!!!), and draft a pull request title and summary:
   - Keep the PR title short (under 70 characters)
   - Use the description/body for details, not the title
3. Run the following commands in parallel:
   - Create new branch if needed
   - Push to remote with -u flag if needed
   - Create PR using gh pr create with the format below. Use a HEREDOC to pass the body to ensure correct formatting.${!HAS_GIT_ATTRIBUTION_SETTINGS?` End the body with the attribution lines given in the conversation's system-reminder, when one is present.`:""}
<example>
gh pr create --title "the pr title" ${USES_STDIN_HEREDOC?`--body-file - <<'EOF'`:`--body "$(cat <<'EOF'`}
## Summary
<1-3 bullet points>

## Test plan
[Bulleted markdown checklist of TODOs for testing the pull request...]${GIT_PR_ATTRIBUTION?`

${GIT_PR_ATTRIBUTION}`:""}
EOF${!USES_STDIN_HEREDOC?`
)"`:""}
</example>

Important:
- DO NOT use the ${ARE_TASK_LISTS_ENABLED?"TaskCreate":"TodoWrite"} or Agent tools
- Return the PR URL when you're done, so the user can see it

# Other common operations
- View review comments on a Github PR: gh api repos/foo/bar/pulls/123/comments
