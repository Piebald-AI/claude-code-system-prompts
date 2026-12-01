<!--
name: "System Reminder: Nested AGENTS.md contents"
description: "Adds nested instruction file text to the model's context when a Read or path mention brings a new directory into scope"
ccVersion: "2.1.332"
variables:
  - "INSTRUCTION_FILE_PATH"
  - "INSTRUCTION_FILE_CONTENTS"
-->
Contents of ${INSTRUCTION_FILE_PATH}:

${INSTRUCTION_FILE_CONTENTS}
