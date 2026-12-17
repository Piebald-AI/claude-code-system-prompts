<!--
name: "System Reminder: Steward merge changes execution settings"
description: "Leaves a base merge to the user when it changes execution settings or a project command"
ccVersion: "2.1.350"
variables:
  - "CHANGED_PATH"
  - "IS_PROTECTED_SETTINGS_PATH"
  - "PROTECTED_PATH_DESCRIPTION"
  - "IS_GIT_CONFIG_PATH"
  - "IS_PROJECT_COMMAND_PATH"
  - "PROJECT_COMMAND_NAME"
  - "BASE_REF"
  - "STEWARD_RESTART_COMMAND"
-->
this merge would change ${CHANGED_PATH === undefined ? 'a path with "~" and a digit in it, which Windows may take for the short name of another file or folder (CLAUDE~1 can stand for .claude)' : IS_PROTECTED_SETTINGS_PATH ? `${PROTECTED_PATH_DESCRIPTION}, ${CHANGED_PATH}` : IS_GIT_CONFIG_PATH ? "a file that git reads its settings from (git config --show-origin --get-regexp '^include' lists what is taken in)" : IS_PROJECT_COMMAND_PATH ? `a project skill or command named /${PROJECT_COMMAND_NAME}` : "a file in a folder that Claude Code may load from, which can be this whole checkout"}. What stands there ${CHANGED_PATH === undefined ? "may decide" : "decides"} what Claude Code or git runs by itself, so this merge is the user's. Tell them once that ${BASE_REF} has changed it, to read that change first (git diff HEAD...${BASE_REF}), that they can then merge ${BASE_REF} in this checkout and push it themselves, and that if their merge ends this watch, they run ${STEWARD_RESTART_COMMAND} again. Don't try it again until they have merged it
