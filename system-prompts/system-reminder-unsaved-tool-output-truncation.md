<!--
name: "System Reminder: Unsaved tool output truncation"
description: "Reports that output too large to save is shown only in part, giving the original and shown sizes and a caller-supplied sentence on how to see more"
ccVersion: "2.1.350"
variables:
  - "ORIGINAL_OUTPUT_SIZE"
  - "SHOWN_OUTPUT_SIZE"
  - "SHARES_UNSAVED_OUTPUT_LIMIT"
-->
Output too large (${ORIGINAL_OUTPUT_SIZE}). It could not be saved, so only the first ${SHOWN_OUTPUT_SIZE} are shown; the rest was dropped. ${SHARES_UNSAVED_OUTPUT_LIMIT ? "This part is short because other tool calls in the same reply also gave results that were too large and could not be saved, and such results share one limit. To see more: if the tool can page or filter, ask for the part you need; or, if this call is safe to repeat, run it again with fewer calls in the same reply." : "If the tool can page or filter its results, call it again for the part you need."}
