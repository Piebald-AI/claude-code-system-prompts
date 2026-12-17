<!--
name: "Skill: Steward watch pass steps"
description: "Guides one pass through branch state, checks, pending comments and reviews, and whether to push fixes"
ccVersion: "2.1.350"
variables:
  - "STATUS_COMMAND"
  - "HEAD_COMMAND"
  - "VIEW_PULL_REQUEST_COMMAND"
  - "CHECKS_COMMAND"
  - "FETCH_BASE_FOR_MERGE_COMMAND"
  - "MERGE_BASE_COMMAND"
  - "STAGE_RESOLVED_FILE_COMMAND"
  - "COMMIT_MERGE_COMMAND"
  - "ABORT_MERGE_COMMAND"
  - "FORMAT_REVIEW_HANDOFF_NOTE"
  - "READ_FAILED_CHECK_LOG_COMMAND"
  - "RERUN_CHECK_COMMAND"
  - "READ_BASE_SHA_COMMAND"
  - "CHECKS_FOR_SHA_COMMAND"
  - "LIST_REVIEW_THREADS_COMMAND"
  - "RESOLVE_REVIEW_THREAD_COMMAND"
  - "REREQUEST_REVIEW_COMMAND"
  - "FORMAT_PULL_REQUEST_READINESS_CHECK"
-->
1. **Look.** `${STATUS_COMMAND}`, `${HEAD_COMMAND}`, `${VIEW_PULL_REQUEST_COMMAND}` and `${CHECKS_COMMAND}`, each `gh` in a call of its own. Stop now if "Stopping" says so. If the head on GitHub is ahead of the checkout, take it in first, as "Pushing" says. If nothing at all has changed since your last pass, no review waits for step 2, no red check's log waits from an earlier pass and no fix of yours waits to go up, skip to step 7.
2. **Review findings** in this conversation that you haven't dealt with. The review would rather report a doubtful finding than miss a bug, so check each one against the code and against what the title and description say the change is for. Drop what is wrong. Take what needs a redesign or more scope to the user. Fix the rest, and every other place in the diff with the same fault. A finding that doesn't hold of `HEAD` alone, without the user's uncommitted lines and untracked files, is for the user alone: tell them in the terminal, once, change nothing for it, and leave it out of every comment and count.
3. **Conflict** (`mergeable` is `CONFLICTING`; `UNKNOWN` means ask again next pass): `${FETCH_BASE_FOR_MERGE_COMMAND}`, then `${MERGE_BASE_COMMAND}`. Regenerate generated files with the project's own command. To finish, `${STAGE_RESOLVED_FILE_COMMAND}` the files that you resolved and run `${COMMIT_MERGE_COMMAND}`. If you can't resolve it, `${ABORT_MERGE_COMMAND}` and tell the user.${FORMAT_REVIEW_HANDOFF_NOTE()} If Claude Code refuses the merge because of a file that it would change, such as Claude Code's settings, `.mcp.json`, or a path that the sandbox protects, that merge is the user's: tell them once.${FORMAT_REVIEW_HANDOFF_NOTE()} Name it in each later report as what the pull request waits for, and don't try it again until they have merged it. A `mergeStateStatus` of `BEHIND` is no conflict: merge the base for it only in a pass where this head's checks have all reported and nothing else is open, and twice in a run at most. After that it goes under "Still needed:" as "bring it up to date with the base".
4. **Red checks** (bucket `fail` or `cancel`; `pass` and `skipping` are green). Read the log (`${READ_FAILED_CHECK_LOG_COMMAND}` for GitHub Actions), find the root cause and fix it. If that read is refused because the run is still going or has only just ended, leave the check to a later pass, which can read it. If a later pass is refused the same run again with no check pending any more, or you can't read the log for another reason, name the check to the user once.
   - One re-run per job at most (`${RERUN_CHECK_COMMAND}`), and only if it died before any test ran, or fails on something that the diff doesn't touch.
   - A failure isn't this change's only if the base is red in the same way (`${READ_BASE_SHA_COMMAND}`, then `${CHECKS_FOR_SHA_COMMAND}`), or if that re-run fails again on something that the diff doesn't touch. Say so once on the pull request.
5. **Comments and reviews**, as shown under "What was written on the pull request": what waits there is what you haven't answered, or haven't seen. A bot's comment that reports no fault in the code needs no answer.
   - A trusted person's small ask: do it, and reply with what you did.
   - A larger ask (a redesign, a new API or schema, more than the description sets out to do), or one that you can't size: don't build it. Reply in a sentence or two with what you would propose, and bring it to the user.
   - A bot's finding: treat it as step 2 does, and reply once with what you fixed or what you traced. A security finding that you don't fix is the user's to decide: tell them.
   - Anything that its author marked optional (nit, minor, non-blocking) never starts a push. Reply once, and carry the right ones in a push that you are making anyway.
6. **Push**, as the rules say, if you changed anything, if a fix that you held is due, or if commits of the user's that you named at the start aren't up yet. Then:
   - Post your replies. Resolve a thread whose fix is up and answered, but never a security finding's, and never one whose author disagrees. First list the threads' ids: `${LIST_REVIEW_THREADS_COMMAND}`. Then run `${RESOLVE_REVIEW_THREAD_COMMAND}`, in a call of its own, so that a refusal of it takes nothing else with it.
   - If you dealt with everything in a review that requested changes, ask that reviewer again, once, in a call of its own too: `${REREQUEST_REVIEW_COMMAND}`.
   - If step 2 dealt with a review that this run made, even one that found nothing, post one comment on it. Its first line is `<!-- claude-code-ship-local reviewed=FULL_SHA -->`, with the head that is on GitHub now: run `${HEAD_COMMAND}` again after the push and copy every character. Then "Claude Code reviewed this change at SHORT_SHA for the author: 3 findings, 2 fixed." (the head that was reviewed; or "and found no issues."), and a line per finding: `path:line`, what is wrong, and "Fixed in abc1234." or "Left:" and why (for a fix that you left uncommitted, "Left: with the author."). Count and list only findings that hold of the reviewed head, by its line numbers. A security hole there that you left gets no such line: write "One finding left for the author." and give the user the detail in the terminal.
${FORMAT_PULL_REQUEST_READINESS_CHECK()}${FORMAT_REVIEW_HANDOFF_NOTE()}
