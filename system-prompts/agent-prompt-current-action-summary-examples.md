<!--
name: "Agent Prompt: Current action summary examples"
description: "Shows how to describe the latest action and when to reuse the previous label"
ccVersion: "2.1.350"
variables:
  - "IS_AGENT"
  - "HAS_PREVIOUS_LABEL"
  - "PREVIOUS_LABEL_JSON"
-->
Describe ${!IS_AGENT ? "your" : "the agent's"} most recent action in 3-5 words using present tense (-ing). Name the file or function, not the branch.${!IS_AGENT ? " Do not use tools." : ""}
${HAS_PREVIOUS_LABEL ? `
Previous: ${PREVIOUS_LABEL_JSON} — ${!IS_AGENT ? "say something NEW" : "keep it if the agent is still doing that; otherwise say what is new"}.
` : ""}
Good: "Reading runAgent.ts"
Good: "Fixing null check in validate.ts"
Good: "Running auth module tests"
Good: "Adding retry logic to fetchUser"

Bad (past tense): "Analyzed the branch diff"
Bad (too vague): "Investigating the issue"
Bad (too long): "Reviewing full branch diff and AgentTool.tsx integration"
Bad (branch name): "Analyzed adam/background-summary branch diff"
