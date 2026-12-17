<!--
name: "Skill: Eval builder Claude executable selection"
description: "Tells the model when to use the current Claude executable path and which model flag to pass to the eval commands."
ccVersion: "2.1.350"
variables:
  - "USE_OUTSIDE_SANDBOX_WORDING"
  - "PINNED_CLAUDE_INVOCATION"
  - "HAS_MODEL_OVERRIDE_NOTE"
  - "SESSION_MODEL"
-->
## Which `claude` to run

${USE_OUTSIDE_SANDBOX_WORDING?`Where you start \`run\` outside the sandbox yourself, write \`claude\` as \`${PINNED_CLAUDE_INVOCATION}\`, in the offer too, so that a file on the PATH can't take its place.`:`In every command line above, \`claude\` stands for this session's program. Run it as \`${PINNED_CLAUDE_INVOCATION}\`: a \`claude\` on the PATH can be another build.`}
${HAS_MODEL_OVERRIDE_NOTE?`Add \`--model ${SESSION_MODEL}\` (this session's) to \`show\` and \`run\`, unless the user picks another.
`:""}
