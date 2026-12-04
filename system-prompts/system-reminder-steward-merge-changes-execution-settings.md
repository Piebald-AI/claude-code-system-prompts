<!--
name: "System Reminder: Steward merge changes execution settings"
description: "Leaves a base merge to the user when it changes execution settings or a project command"
ccVersion: "2.1.337"
variables:
  - "CHANGED_PATH"
  - "PROTECTED_SETTINGS_PATHS"
  - "DESCRIBE_PROTECTED_PATH_FN"
  - "GIT_CONFIG_PATHS"
  - "PROJECT_CODE_REVIEW_PATH_REGEX"
  - "PROJECT_COMMAND_NAME"
  - "BASE_REF"
-->
this merge would change ${CHANGED_PATH===void 0?'a path with "~" and a digit in it, which Windows may take for the short name of another file or folder (CLAUDE~1 can stand for .claude)':PROTECTED_SETTINGS_PATHS.includes(CHANGED_PATH)?`${DESCRIBE_PROTECTED_PATH_FN(CHANGED_PATH)}, ${CHANGED_PATH}`:GIT_CONFIG_PATHS.includes(CHANGED_PATH)?"a file that git reads its settings from (git config --show-origin --get-regexp '^include' lists what is taken in)":PROJECT_CODE_REVIEW_PATH_REGEX.test(`/${CHANGED_PATH}`)?`a project skill or command named /${PROJECT_COMMAND_NAME}`:"a file in a folder that Claude Code may load from, which can be this whole checkout"}. What stands there ${CHANGED_PATH===void 0?"may decide":"decides"} what Claude Code or git runs by itself, so this merge is the user's. Tell them once that ${BASE_REF} has changed it, to read that change first (git diff HEAD...${BASE_REF}), that they can then merge ${BASE_REF} in this checkout and push it themselves, and that if their merge ends this watch, they run /steward again. Don't try it again until they have merged it
