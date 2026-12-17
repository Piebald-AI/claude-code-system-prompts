<!--
name: "Tool Description: Code review command"
description: "Describes the code review command, its effort levels, PR comment mode, fix mode, and --max-findings limit, with optional ultra cloud review and post-flag notes"
ccVersion: "2.1.350"
variables:
  - "REVIEW_EFFORT_LEVELS"
  - "IS_ULTRA_REVIEW_AVAILABLE"
  - "IS_ULTRA_REVIEW_BRIDGE_ENABLED"
  - "USES_REVIEW_CONFIDENCE_FILTER"
-->
Review the current diff, or a PR number/branch/path target, for correctness bugs (plus, from medium up on most models, broken CLAUDE.md rules; for cleanups, see /simplify) at the effort level given first, before any target (${REVIEW_EFFORT_LEVELS.join("|")}: from few high-confidence findings to many, some uncertain${IS_ULTRA_REVIEW_AVAILABLE?`; ultra: deep multi-agent review in the cloud${IS_ULTRA_REVIEW_BRIDGE_ENABLED?"":" (requires claude.ai account access)"}`:""}); with no level given, it reuses the level you typed last. Pass --comment to post findings as inline PR comments, or --fix to apply them to the working tree after the review. Pass --max-findings <n> to report up to n findings, or --max-findings all for every finding. The choice stays until you pass --max-findings default.${USES_REVIEW_CONFIDENCE_FILTER?` On Fable and on Opus 5.5 or later, at every level but max, nits and bugs that predate the change are left out unless you pass --include-nits or --include-pre-existing.`:""}${IS_ULTRA_REVIEW_AVAILABLE?` For ultra on a GitHub.com PR target, --post asks to post the finished review’s findings to the PR as a single comment from the user’s GitHub account (not a review; the launch dialog still confirms in interactive sessions, while non-interactive mode posts on the flag alone) and --no-post hides that option.`:""}
