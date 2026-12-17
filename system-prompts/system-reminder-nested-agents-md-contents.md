<!--
name: "System Reminder: Nested AGENTS.md contents"
description: "Adds nested instruction file text to the model's context when a Read or path mention brings a new directory into scope"
ccVersion: "2.1.350"
variables:
  - "AGENTS_FILE_PATH"
  - "AGENTS_FILE_CONTENTS"
-->
Contents of ${AGENTS_FILE_PATH}:

${AGENTS_FILE_CONTENTS}
