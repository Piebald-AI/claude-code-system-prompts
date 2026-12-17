<!--
name: "Tool Parameter: Agent model"
description: "Describes the model override, how a fork inherits its model, and when the session makes the override unavailable."
ccVersion: "2.1.350"
variables:
  - "IS_COORDINATOR"
  - "COORDINATOR_FORCES_WORKER_INHERIT_MODEL"
-->
Optional model override for this agent. Takes precedence over the agent definition's model frontmatter and the configured default subagent model. If omitted, uses the agent definition's model, else the default (inherits from the parent unless a default subagent model is configured). Ignored for subagent_type: "fork" — forks always inherit the parent model.${!IS_COORDINATOR ? " Name a costlier model than your own only when the user, or instructions such as CLAUDE.md or a skill, ask for that model." : COORDINATOR_FORCES_WORKER_INHERIT_MODEL ? " Unavailable on this session: this parameter is ignored — do not set it." : " Set this only when EXPLICITLY asked by the user for a specific model, never because the task seems small, simple, or cheap; otherwise omit it so the worker uses the default (the session model, unless a default subagent model is configured)."}
