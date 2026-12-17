<!--
name: "Skill: Code Review named target diff instructions"
description: "Supplies a review target's diff command and limits local context and fixes to files that already contain the target's added lines"
ccVersion: "2.1.350"
variables:
  - "REVIEW_TARGET_NAME"
  - "REVIEW_DIFF_COMMAND"
  - "IS_REVIEW_TARGET_URL"
  - "APPLY_FIXES"
  - "GITHUB_REST_DIFF_COMMAND"
  - "REPORT_FINDINGS_TOOL_NAME"
  - "POST_REVIEW_COMMENTS"
  - "REPORT_IN_FINAL_REPLY"
  - "REVIEW_TARGET_KIND"
-->
That target is ${REVIEW_TARGET_NAME}, and its own diff is this review's scope. Get the diff with this command, run alone, with nothing chained, piped or redirected:

```
${REVIEW_DIFF_COMMAND}
```

It replaces every `git diff` command that the instructions below give for gathering the diff. This checkout may be on another branch${IS_REVIEW_TARGET_URL?", or of another repository":""}, and must stay as it is: before you lean on a file here for context, check that it already has the diff's added lines, and where it does not, judge from the diff alone and report nothing from that file. If you start subagents, give each one the diff itself and this warning: they see none of this.${APPLY_FIXES?" Apply a fix only to a file that already has the diff's added lines, and list every other finding as skipped.":""}
${GITHUB_REST_DIFF_COMMAND?`
Some sessions have a gh with no \`pr diff\` command, or refuse the GraphQL request that it makes. Only if the command fails with an error that says so, run this in its place, alone too:

\`\`\`
${GITHUB_REST_DIFF_COMMAND}
\`\`\`
`:""}
${APPLY_FIXES||IS_REVIEW_TARGET_URL?`If that leaves you without the diff, because a command was refused or failed, stop: post nothing, change no file, make no ${REPORT_FINDINGS_TOOL_NAME} call, and reply with only this sentence, word for word, and no list of findings, not even an empty one: "Could not read ${REVIEW_TARGET_NAME}: \`${REVIEW_DIFF_COMMAND}\` was refused or failed, so nothing was reviewed."`:POST_REVIEW_COMMENTS?`If that leaves you without the diff, because a command was refused or failed, go on as if this section were not here: follow the instructions below, and post the findings as they say. ${REPORT_IN_FINAL_REPLY?"Then open your final reply with this sentence, word for word":`Then write this sentence, word for word, before the ${REPORT_FINDINGS_TOOL_NAME} call`}: "Could not read ${REVIEW_TARGET_NAME}: \`${REVIEW_DIFF_COMMAND}\` was refused or failed, so this review and its comments are of the checked-out code."`:`If that leaves you without the diff, because a command was refused or failed, run the \`git diff\` commands below as if no target had been passed, and review the checked-out branch instead. ${REPORT_IN_FINAL_REPLY?"Then open your final reply with these two sentences, word for word, above the findings, and keep the json fence where the output below shows one":`Then write these two sentences, word for word, before the ${REPORT_FINDINGS_TOOL_NAME} call`}: "Could not read ${REVIEW_TARGET_NAME}: \`${REVIEW_DIFF_COMMAND}\` was refused or failed. This review is of the checked-out branch instead, which may not be that ${REVIEW_TARGET_KIND}."

Two cases end the review instead: the command answers that there is no such ${REVIEW_TARGET_KIND}, or, falling back, you find that the checked-out branch has no diff. Then reply with only one sentence that says which, and no list of findings, not even an empty one, and make no ${REPORT_FINDINGS_TOOL_NAME} call.`}

Use the quoted words only where you could not read the diff. Where you did read it, leave them out altogether.
