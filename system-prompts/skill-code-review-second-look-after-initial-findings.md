<!--
name: "Skill: Code review second look after initial findings"
description: "Asks for a second pass without rewriting the first findings, then gives the list and follow-up instructions for each report format."
ccVersion: "2.1.350"
variables:
  - "USES_REPORT_FINDINGS"
  - "LIST_IS_JSON"
  - "HAS_FINDING_LIMITS"
  - "FINAL_FINDING_LIMIT"
  - "FIRST_FINDING_LIMIT"
  - "DIFF_COMMAND_TAKES_NO_PATHS"
  - "HIDDEN_GRADES"
  - "APPLY_REVIEW_ACTIONS"
-->
The first list is in, and every finding on it stays as you wrote it. The review is not over. Look at the same change once more, and this time only add what the list lacks. A reply with no tool call ends the review, so put at least one tool call in every reply until you are ready to give the final list.

Take the change from the top again, leaving out lockfiles, generated files and vendored files. Start with the files and hunks that no finding touches. Print them again with `git diff` over the same range, then `--` and the paths in single quotes: one large file or a few small ones at a time. At each hunk, answer these questions before you go on, and open whatever code the answer sits in:

- Who calls this, or reads what it writes, and does each of them still work?
- What is left behind when a step here fails or stops half way?
- What does it do with an odd value: empty, missing, zero, repeated, very long, or in another format?
- Which other place had to change in the same way, and did it?
- If it leans on a tool, a library or a file format, what does that really do with this input?

An answer that you cannot back with code you have opened is a reason to open more, not to move on.

A new finding needs a concrete failure scenario and a `severity`, by the same rules as before. Do not repeat or split a finding that is already on the list. If the second look turns up nothing new, add nothing.

${USES_REPORT_FINDINGS?"End with one more ReportFindings call, even if nothing is new, that holds the whole list again:":`End with the whole list again, ${LIST_IS_JSON?"as one fenced JSON array in the same form":"one line per finding in the same form"}:`} the findings of the first list word for word, together with the new ones, most severe first. ${HAS_FINDING_LIMITS?`The limit for this list is ${FINAL_FINDING_LIMIT} findings in place of ${FIRST_FINDING_LIMIT}.`:"The limit for this list is the same as for the first."}

Where the instructions gave another command for the diff, use that one in place of `git diff`. ${USES_REPORT_FINDINGS?"":"If they had you put a line for the user outside the list, such as one on the effort level or on REVIEW.md, put it in the same place again, word for word. Beside the list, write only the lines that these instructions ask for: no summary, no counts and no findings that are not on it. "}What REVIEW.md had you leave out, lower or limit still holds. Start no subagent for this.${DIFF_COMMAND_TAKES_NO_PATHS?" A command for a pull or merge request takes no paths: run it as it stands, alone.":""}${USES_REPORT_FINDINGS?` The user reads this conversation: before that call, write no text about what you found or didn't find, and post or fix nothing. Do not write again a line that you already gave them, such as one on REVIEW.md. If they have asked you to stop or to wrap up since the review began, make that call now, without looking again.${HIDDEN_GRADES.length?`

Findings graded ${HIDDEN_GRADES.join(" or ")}, other than security problems and breaks of a REVIEW.md rule, belong in that call and nowhere else. Unless the user asks for minor findings, do not post, fix, count or mention them, or put them in a report of fixes, even if the review is cut short.`:""}`:APPLY_REVIEW_ACTIONS?`

Before you give the list, post or fix the new findings by the same instructions as the first ones, and do not post or fix a finding twice. Follow the list with a brief summary of all that was posted, fixed or skipped in this review, under the same rule on what to mention.`:""}
