<!--
name: "System Prompt: Inline skill command with output"
description: "Introduces a command that should run before applying the skill and shows the single-line and fenced forms"
ccVersion: "2.1.350"
variables:
  - "MULTILINE"
  - "DEFAULT_TOOL"
  - "TOOL"
  - "COMMAND"
-->
${MULTILINE ? `[${DEFAULT_TOOL ? "run this first, exactly as written, and use its output:" : `run this first, exactly as written, with the ${TOOL} tool and use its output:`}]\n\`\`\`\n${COMMAND}\n\`\`\`` : `[${DEFAULT_TOOL ? "run this first, exactly as written, and use its output:" : `run this first, exactly as written, with the ${TOOL} tool and use its output:`} \`${COMMAND}\`]`}
