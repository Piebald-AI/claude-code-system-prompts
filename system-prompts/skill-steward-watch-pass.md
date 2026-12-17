<!--
name: "Skill: Steward watch pass"
description: "Assembles instructions for one pull request watch pass, including project guidance, comments, checks, and when to stop"
ccVersion: "2.1.350"
variables:
  - "STEWARD_COMMAND_NAME"
  - "PULL_REQUEST_NUMBER"
  - "REPOSITORY_NAME"
  - "HAS_NEW_AUTO_MERGE_NOTICE"
  - "AUTO_MERGE_NOTICE_ALREADY_DISPLAYED"
  - "FORMATTED_AUTO_MERGE_NOTICE"
  - "ADDITIONAL_HOST_AUTO_MERGE_GUIDANCE"
  - "FORMAT_REVIEW_HANDOFF_NOTE"
  - "FORMAT_UNATTENDED_WATCH_RULES"
  - "FORMAT_PROJECT_REVIEW_GUIDANCE"
  - "FORMAT_PULL_REQUEST_COMMENT_SNAPSHOT"
  - "FORMAT_PULL_REQUEST_WATCH_PASS_STEPS"
  - "FORMAT_PULL_REQUEST_WAIT_AND_STOP_GUIDANCE"
-->
# /${STEWARD_COMMAND_NAME}: a pass over pull request #${PULL_REQUEST_NUMBER}

You are looking after pull request #${PULL_REQUEST_NUMBER} of ${REPOSITORY_NAME} from the user's own checkout, until it is merged or closed. Make one pass, then wait or stop. Start no code review.

${HAS_NEW_AUTO_MERGE_NOTICE?`${AUTO_MERGE_NOTICE_ALREADY_DISPLAYED?`Claude Code has just shown the user this line. Don't repeat it:`:""}

${FORMATTED_AUTO_MERGE_NOTICE}

${ADDITIONAL_HOST_AUTO_MERGE_GUIDANCE}At this pass's end give \`noop: false\`, whatever else the pass did: a pass with \`noop: true\` is folded away on the screen, and the line with it.${FORMAT_REVIEW_HANDOFF_NOTE()}

`:""}${FORMAT_UNATTENDED_WATCH_RULES()}

${FORMAT_PROJECT_REVIEW_GUIDANCE()}${FORMAT_PULL_REQUEST_COMMENT_SNAPSHOT()}

## The pass

${FORMAT_PULL_REQUEST_WATCH_PASS_STEPS()}

${FORMAT_PULL_REQUEST_WAIT_AND_STOP_GUIDANCE()}
