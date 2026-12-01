<!--
name: "Data: Ship commit contents mismatch refusal"
description: "Explains why /ship didn't push after it found unexpected committed files or couldn't verify the commit"
ccVersion: "2.1.333"
variables:
  - "ACTUAL_PARENT_COMMIT"
  - "EXPECTED_PARENT_COMMIT"
  - "UNEXPECTED_COMMITTED_FILES"
  - "BRANCH_NAME"
  - "PLURALIZE_FN"
  - "FORMAT_FILE_LIST_FN"
-->
Nothing pushed. ${ACTUAL_PARENT_COMMIT===EXPECTED_PARENT_COMMIT&&UNEXPECTED_COMMITTED_FILES?`The new commit on ${BRANCH_NAME} holds ${PLURALIZE_FN(UNEXPECTED_COMMITTED_FILES.length,"a file","files")} that /ship didn't mean to commit: ${FORMAT_FILE_LIST_FN(UNEXPECTED_COMMITTED_FILES)}. Something that git ran during the commit put ${PLURALIZE_FN(UNEXPECTED_COMMITTED_FILES.length,"it","them")} in.`:`/ship couldn't confirm that the new commit on ${BRANCH_NAME} holds only the files that it listed.`} /ship sent it nowhere. Stop any commands Claude is still running here, in any session. Then, to look at it, run git log --stat ${EXPECTED_PARENT_COMMIT}..${BRANCH_NAME}. If all that it shows is new, git reset ${EXPECTED_PARENT_COMMIT} on that branch takes it back and keeps your files. Do that before you run /ship or /steward again: either may push it.
