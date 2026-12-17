<!--
name: "System Reminder: Workflow resume cache use"
description: "Reports how much of the saved workflow journal was used and which calls will run again."
ccVersion: "2.1.350"
variables:
  - "CACHE_MATCHED_NOTHING"
  - "SAVED_RESULT_COUNT"
  - "CACHE_HIT_COUNT"
  - "HAS_FIRST_FRESH_CALL"
  - "FIRST_FRESH_CALL_LABEL"
  - "HAS_PRIOR_CALL_RECORD"
-->
${CACHE_MATCHED_NOTHING?`Resume matched nothing: 0 of the journal's ${SAVED_RESULT_COUNT} saved ${SAVED_RESULT_COUNT===1?"result":"results"} served from cache.`:`Resume: ${CACHE_HIT_COUNT} of the journal's ${SAVED_RESULT_COUNT} saved ${SAVED_RESULT_COUNT===1?"result":"results"} served from cache.`}${HAS_FIRST_FRESH_CALL?` Call ${FIRST_FRESH_CALL_LABEL} and every call ${HAS_PRIOR_CALL_RECORD?"made after it ended":"after it"} run fresh, not from cache: it ${HAS_PRIOR_CALL_RECORD?"left no saved result in the earlier run (it failed, was skipped or refused, or its result could not be saved)":"has no saved result (it or a call before it changed through a script edit, a reorder or different args, an earlier resume re-ran it without finishing, or the earlier run never started it)"}.`:""}
