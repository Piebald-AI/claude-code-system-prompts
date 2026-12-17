<!--
name: "System Reminder: Code review final findings display"
description: "Explains which final review findings the app shows and when the assistant should repeat them for a phone reader."
ccVersion: "2.1.350"
variables:
  - "HAS_HIDDEN_MINOR_FINDINGS"
  - "MINOR_FINDING_NOUN"
  - "MINOR_FINDING_NUMBERS"
  - "MINOR_FINDING_GRADES"
  - "REPORT_FINDINGS_TOOL_NAME"
  - "SAY_NO_IMPORTANT_ISSUES"
  - "VISIBLE_FINDING_COUNT"
  - "SHOW_TEXT_FOR_PHONE_READER"
-->
That was the final list.${HAS_HIDDEN_MINOR_FINDINGS?` The user is not shown its minor ${MINOR_FINDING_NOUN} (${MINOR_FINDING_NUMBERS}, counting from 1: graded ${MINOR_FINDING_GRADES}, and neither a security problem nor a break of a REVIEW.md rule). Unless they ask for minor findings, do not post, fix, count or mention those, now or later, and leave them out of later ${REPORT_FINDINGS_TOOL_NAME} calls.`:""} ${SAY_NO_IMPORTANT_ISSUES?"Say only that the review found no important issues":`The app shows the user ${VISIBLE_FINDING_COUNT} ${VISIBLE_FINDING_COUNT===1?"finding":"findings"} from the two lists, ${SHOW_TEXT_FOR_PHONE_READER?"but they may be reading on a phone, which does not show them. List those findings as text, one short line each with its file and line":"so do not list any again: one short sentence is enough"}`}. Then go on with anything else that the instructions or the user asked for.
