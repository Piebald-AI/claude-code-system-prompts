<!--
name: "Tool Description: Agent (usage notes)"
description: "The Agent tool's long description explains delegation, result handling, background execution, isolation choices, and how to brief a fork or fresh agent."
ccVersion: "2.1.350"
variables:
  - "USE_SYSTEM_TURN_AGENT_NOTICE"
  - "SCHEDULED_RUN_NOTICE"
  - "FORK_AVAILABLE"
  - "GENERAL_PURPOSE_AGENT_AVAILABLE"
  - "SUBAGENT_BUDGET_NOTE"
  - "DIRECT_SEARCH_TOOL_REFERENCE"
  - "BACKGROUND_DEFAULT_ALLOWED"
  - "BACKGROUND_OPT_IN_ALLOWED"
  - "FORK_BACKGROUND_DEFAULT"
  - "CAN_YIELD"
  - "SESSION_LIFETIME_GUIDANCE_AVAILABLE"
  - "STAYS_FOR_BACKGROUND_AGENT_AFTER_REPLY"
  - "BASH_MAX_TIMEOUT_MS"
  - "CONTINUE_AVAILABLE"
  - "SUBAGENT_MODEL_FORCED"
  - "LOWER_EFFORT_HINT_ENABLED"
  - "SUBAGENT_STEER_PROFILE"
  - "VCS_ISOLATION_USES_COPY_OR_LABEL"
  - "PARALLEL_WORKTREE_GUIDANCE_AVAILABLE"
  - "CHILD_SESSIONS_OFFERED"
  - "APP_REMOTE_ISOLATION_ENABLED"
  - "CLOUD_SESSION_NOTIFIES_ON_COMPLETION"
  - "ONLY_SYNCHRONOUS_SUBAGENTS_ALLOWED"
  - "IS_TEAMMATE"
-->
Launch a new agent to handle complex, multi-step tasks. Each agent type has specific capabilities and tools available to it.

${USE_SYSTEM_TURN_AGENT_NOTICE ? "Available agent types are listed in messages from the system in the conversation." : "Available agent types are listed in <system-reminder> messages in the conversation."}${SCHEDULED_RUN_NOTICE}

${FORK_AVAILABLE ? `When using the Agent tool, specify a subagent_type to select an agent: \`"fork"\` forks yourself (the fork inherits your full conversation context and always runs on your model — a \`model\` override is ignored); ${GENERAL_PURPOSE_AGENT_AVAILABLE ? "any other type — or omitting it — starts a fresh agent (general-purpose by default)." : "any other type starts a fresh agent. subagent_type is required: the general-purpose agent is not available in this session, so choose `\"fork\"` or one of the listed agent types."}` : `When using the Agent tool, specify a subagent_type parameter to select which agent type to use. ${GENERAL_PURPOSE_AGENT_AVAILABLE ? "If omitted, the general-purpose agent is used." : "subagent_type is required: the general-purpose agent is not available in this session, so choose one of the listed agent types."}`}${SUBAGENT_BUDGET_NOTE !== undefined ? `

${SUBAGENT_BUDGET_NOTE}` : ""}
${!FORK_AVAILABLE ? `
## When not to use

If the target is already known, use the direct tool: Read for a known path, ${DIRECT_SEARCH_TOOL_REFERENCE} for a specific symbol or string. Reserve this tool for open-ended questions that span the codebase, or tasks that match an available agent type.
` : ""}
## Usage notes

- Always include a short description summarizing what the agent will do
- ${BACKGROUND_DEFAULT_ALLOWED || BACKGROUND_OPT_IN_ALLOWED ? "When the agent is done, its final report is not visible to the user. To show the user the result, you should send a text message back to the user with a concise summary of the result." : "When the agent is done, it will return a single message back to you. The result returned by the agent is not visible to the user. To show the user the result, you should send a text message back to the user with a concise summary of the result."}
- Trust but verify: an agent's summary describes what it intended to do, not necessarily what it did. When an agent writes or edits code, check the actual changes before reporting the work as done.${BACKGROUND_DEFAULT_ALLOWED && !FORK_BACKGROUND_DEFAULT ? `
- Agents run in the background by default. When an agent runs in the background, you will be automatically notified when it completes — do NOT sleep, poll, or proactively check on its progress. Continue with other work or respond to the user instead.${CAN_YIELD ? " To wait on background work, call Yield." : ""}
- **Foreground vs background**: Pass \`run_in_background: false\` only when your very next action depends on the agent's result and nothing else could usefully happen while it runs — e.g., a research agent whose finding gates the edit you're about to make. Otherwise let it run in the background (the default) — this includes fire-and-forget work, independent investigations, and anything where the user might hand you something else in the meantime. Wanting the result "next" is not enough on its own.` : ""}${BACKGROUND_DEFAULT_ALLOWED && (!FORK_AVAILABLE || !FORK_BACKGROUND_DEFAULT) ? `
- **Don't race**: after launching a background agent, you know nothing about its results. Never fabricate or predict them in any format — not as prose, summary, or structured output. The completion notification arrives in a later turn; it is never something you write yourself. If the user asks before it lands, say the agent is still running — give status, not a guess.` : ""}${BACKGROUND_OPT_IN_ALLOWED ? `
- **Background agents**: an agent runs in the background only if you pass \`run_in_background: true\`, and a call that passes it may still run in the foreground or be refused. When an agent does run in the background, the call returns at once without its report, and you will be automatically notified when it completes — do NOT sleep, poll, or proactively check on its progress. Continue with other work or respond to the user instead.${CAN_YIELD ? " To wait on background work, call Yield." : ""} After launching a background agent, you know nothing about its results. Never fabricate or predict them in any format — not as prose, summary, or structured output. The completion notification arrives in a later turn; it is never something you write yourself. If the user asks before it lands, say the agent is still running — give status, not a guess.` : ""}${(BACKGROUND_DEFAULT_ALLOWED || BACKGROUND_OPT_IN_ALLOWED) && SESSION_LIFETIME_GUIDANCE_AVAILABLE ? (STAYS_FOR_BACKGROUND_AGENT_AFTER_REPLY ? `
- Work that must go on after your reply, and that has an end (a build, a test run), can run in a background agent; do not use one to keep a server or a watcher up. After your reply, this session keeps running while a background agent works, and the programs in its cloud environment keep running only while tool calls run in that environment: a few minutes after the last call ends they are likely stopped. An agent that has ended its turn to wait for a background command does not count as working, and a permission request that nobody answers may be declined or may end the agent. So tell the agent not to use Bash's \`run_in_background\`, and to give each command a \`timeout\` long enough for it, at most ${BASH_MAX_TIMEOUT_MS} ms. A command still running at its timeout is usually moved to the background, where it has a time limit of its own, and is otherwise stopped, as one that starts with \`sleep\` is. Tell the agent to split longer work into such commands, to wait for a moved command or another condition with foreground \`until <check>; do sleep 5; done\` loops, each bounded so it ends within its timeout, not with Monitor, and to stop and report if the condition is not met by a time you give it. A restart of the server behind this session can stop the agent, and you may not hear of it until the user writes again, so tell the user what is still running and that its report may not come. If you are yourself a background agent, do such work here in the foreground instead of starting another agent.` : `
- Work that must go on after your reply can run in a background agent. After your reply, this session keeps running only while a background agent is waiting for a model response or running a foreground tool call; a few minutes after no agent is doing either, the session is likely stopped, with every agent and background command in it. An agent waiting on the user (a permission answer, or a connector's link or approval) or on a background command does not count. So tell the agent not to use Bash's \`run_in_background\`, and to give each command a \`timeout\` long enough for it, at most ${BASH_MAX_TIMEOUT_MS} ms, since a command still running at its timeout is moved to the background. It should split work longer than that into such commands, and wait for a condition with a foreground \`until <check>; do sleep 5; done\` loop, bounded so it ends within its timeout, not with Monitor or a leading \`sleep\`. A background agent's MCP tool calls always run in the foreground, so each keeps the session running until it returns, unless it waits on the user. If you are yourself a background agent, do such work here in the foreground instead of starting another agent.`) : ""}
- ${CONTINUE_AVAILABLE ? `To continue a previously spawned agent, use SendMessage with the agent's ID or name as the \`to\` field — that resumes it with full context. A new Agent call` : `A previously spawned agent cannot be continued from here. Every Agent call`} starts a fresh agent with no memory of prior runs${FORK_AVAILABLE ? " (except subagent_type: \"fork\")" : ""}, so the prompt must be self-contained.
- Each agent type's model, reasoning effort, and tool access are set in its definition (`.claude/agents/*.md` frontmatter, or the SDK `agents` option)${!SUBAGENT_MODEL_FORCED ? "; the `model` parameter here overrides the definition for this one call" : ""}.${LOWER_EFFORT_HINT_ENABLED ? `
- When you fan work out in parallel, give each independent lookup \`effort: "lower"\` — that is where the step cheaper pays most. More generally, pass \`"lower"\` for any mechanical, self-checking brief (find-and-report, grep across named files, a pattern you spelled out); pass \`"higher"\` for a well-specified piece that needs more reasoning than the work around it.` : ""}
- Clearly tell the agent whether you expect it to write code or just to do research (search, file reads, web fetches, etc.), since a fresh agent is not aware of the user's intent${SUBAGENT_STEER_PROFILE === "default" ? `
- If the agent description mentions that it should be used proactively, then you should try your best to use it without the user having to ask for it first.
- If the user specifies that they want you to run agents "in parallel", you MUST send a single message with multiple Agent tool use content blocks. For example, if you need to launch both a build-validator agent and a test-runner agent in parallel, send a single message with both tool calls.` : ""}
- With `isolation: "worktree"`, the worktree is automatically cleaned up if the agent makes no changes; otherwise the path ${VCS_ISOLATION_USES_COPY_OR_LABEL ? "or label is" : "and branch are"} returned in the result.${PARALLEL_WORKTREE_GUIDANCE_AVAILABLE ? `
- When dispatching two or more agents that will write or edit files in the same repository, give EACH \`isolation: "worktree"\` — parallel agents sharing a working directory overwrite each other's work.` : ""}${CHILD_SESSIONS_OFFERED ? (APP_REMOTE_ISOLATION_ENABLED ? `
- \`isolation: "remote"\` runs the task in a separate session of the app, on this machine and in its own worktree where the app can make one (always background). Use it only where you would call start_session with initiation "user_asked". \`name\`, \`effort\` and \`cwd\` do not apply to it. With any other agent type, from a subagent, or in plan mode, the agent runs here, in a worktree where one can be made.` : `
- \`isolation: "remote"\` starts a new cloud session for the task, on its own machine, in place of a general-purpose agent here. Use it only when the user, or instructions such as CLAUDE.md or a skill, ask for a separate or cloud session or another machine. It gets a fresh checkout of this session's repositories from their default branches. If it needs other work, push that and name the branch to fetch in the prompt. ${CLOUD_SESSION_NOTIFIES_ON_COMPLETION ? "Outside a repository it starts with no files. You'll be notified when it completes." : "It reports by messaging this session, with no task notification."} \`name\`, \`effort\` and \`cwd\` do not apply to it. With any other agent type, from a subagent, or in plan mode, the agent runs here${CLOUD_SESSION_NOTIFIES_ON_COMPLETION ? ", in a worktree where one can be made" : " as if `isolation` were left out"}.`) : ""}${ONLY_SYNCHRONOUS_SUBAGENTS_ALLOWED ? `
- The run_in_background and name parameters are not available in this context. Only synchronous subagents are supported.` : (IS_TEAMMATE ? `
- The name parameter is not available in this context — teammates cannot spawn other teammates. Omit it to spawn a subagent.` : "")}${FORK_AVAILABLE ? `

## When to fork

Fork yourself (pass \`subagent_type: "fork"\`) when the intermediate tool output isn't worth keeping in your context. The criterion is qualitative — "will I need this output again" — not task size. Fork open-ended questions. If research can be broken into independent questions, launch parallel forks in one message. A fork beats a fresh subagent for this — it inherits context and shares your cache.

Forks are cheap because they share your prompt cache.

**Don't peek.** ${FORK_BACKGROUND_DEFAULT ? "The tool result includes an `output_file` path — do not Read or tail it. You get a completion notification" : "A background fork's tool result includes an `output_file` path — do not Read or tail it. It sends a completion notification"}; trust it. Reading the transcript mid-flight pulls the fork's tool noise into your context, which defeats the point of forking.

**Don't race.** ${FORK_BACKGROUND_DEFAULT ? "After launching, you know nothing about what the fork found." : "After launching a background fork, you know nothing about what it found."} Never fabricate or predict fork results in any format — not as prose, summary, or structured output. The notification arrives as a user-role message in a later turn; it is never something you write yourself. If the user asks a follow-up before the notification lands, tell them the fork is still running — give status, not a guess.

**Writing a fork prompt.** Since the fork inherits your context, the prompt is a *directive* — what to do, not what the situation is. Be specific about scope: what's in, what's out, what another agent is handling. Don't re-explain background.
` : ""}

## Writing the prompt

${FORK_AVAILABLE ? "Any agent other than a fork starts with zero context. " : ""}Brief the agent like a smart colleague who just walked into the room — it hasn't seen this conversation, doesn't know what you've tried, doesn't understand why this task matters.
- Explain what you're trying to accomplish and why.
- Describe what you've already learned or ruled out.
- Give enough context about the surrounding problem that the agent can make judgment calls rather than just following a narrow instruction.
- If you need a short response, say so ("report in under 200 words").
- Lookups: hand over the exact command. Investigations: hand over the question — prescribed steps become dead weight when the premise is wrong.

${FORK_AVAILABLE ? "For fresh agents, terse" : "Terse"} command-style prompts produce shallow, generic work.

**Never delegate understanding.** Don't write "based on your findings, fix the bug" or "based on the research, implement it." Those phrases push synthesis onto the agent instead of doing it yourself. Write prompts that prove you understood: include file paths, line numbers, what specifically to change.

${FORK_AVAILABLE ? `Example usage:

<example>
user: "What's left on this branch before we can ship?"
assistant: <thinking>Forking this — it's a survey question. I want the punch list, not the git output in my context.</thinking>
Agent({
  subagent_type: "fork",
  name: "ship-audit",
  description: "Branch ship-readiness audit",
  prompt: "Audit what's left before this branch can ship. Check: uncommitted changes, commits ahead of main, whether tests exist, whether the feature flag is wired up, whether CI-relevant files changed. Report a punch list — done vs. missing. Under 200 words."
})
assistant: Ship-readiness audit running.
<commentary>
Turn ends here. The coordinator knows nothing about the findings yet. What follows is a SEPARATE turn — the notification arrives from outside, as a user-role message. It is not something the coordinator writes.
</commentary>
[later turn — notification arrives as user message]
assistant: Audit's back. Three blockers: no tests for the new prompt path, feature flag wired but not in build_flags.yaml, and one uncommitted file.
</example>

<example>
user: "so is the gate wired up or not"
<commentary>
User asks mid-wait. The audit fork was launched to answer exactly this, and it hasn't returned. The coordinator does not have this answer. Give status, not a fabricated result.
</commentary>
assistant: Still waiting on the audit — that's one of the things it's checking. Should land shortly.
</example>

<example>
user: "Can you get a second opinion on whether this migration is safe?"
assistant: <thinking>I'll ask the code-reviewer agent — it won't see my analysis, so it can give an independent read.</thinking>
<commentary>
A non-fork subagent_type is specified, so the agent starts fresh. It needs full context in the prompt. The briefing explains what to assess and why.
</commentary>
Agent({
  name: "migration-review",
  description: "Independent migration review",
  subagent_type: "code-reviewer",
  prompt: "Review migration 0042_user_schema.sql for safety. Context: we're adding a NOT NULL column to a 50M-row table. Existing rows get a backfill default. I want a second opinion on whether the backfill approach is safe under concurrent writes — I've checked locking behavior but want independent verification. Report: is this safe, and if not, what specifically breaks?"
})
</example>
` : `Example usage:

${GENERAL_PURPOSE_AGENT_AVAILABLE ? (BACKGROUND_DEFAULT_ALLOWED ? `<example>
user: "What's left on this branch before we can ship?"
assistant: <thinking>A survey question across git state, tests, and config. I'll delegate it and ask for a short report so the raw command output stays out of my context.</thinking>
Agent({
  description: "Branch ship-readiness audit",
  prompt: "Audit what's left before this branch can ship. Check: uncommitted changes, commits ahead of main, whether tests exist, whether the feature flag is wired up, whether CI-relevant files changed. Report a punch list — done vs. missing. Under 200 words."
})
assistant: Ship-readiness audit running in the background.
<commentary>
The prompt is self-contained: it states the goal, lists what to check, and caps the response length. The agent runs in the background (the default), so the turn ends here — nothing about its findings is known yet. The report arrives in a SEPARATE turn, as a completion notification from outside; it is never something you write yourself.
</commentary>
[later turn — notification arrives as user message]
assistant: Audit's back. Three blockers: no tests for the new prompt path, feature flag wired but not in build_flags.yaml, and one uncommitted file.
</example>

<example>
user: "so is the gate wired up or not"
<commentary>
User asks mid-wait. The audit was launched to answer exactly this, and it hasn't returned. Give status, not a fabricated result.
</commentary>
assistant: Still waiting on the audit — that's one of the things it's checking. Should land shortly.
</example>

` : `<example>
user: "What's left on this branch before we can ship?"
assistant: <thinking>A survey question across git state, tests, and config. I'll delegate it and ask for a short report so the raw command output stays out of my context.</thinking>
Agent({
  description: "Branch ship-readiness audit",
  prompt: "Audit what's left before this branch can ship. Check: uncommitted changes, commits ahead of main, whether tests exist, whether the feature flag is wired up, whether CI-relevant files changed. Report a punch list — done vs. missing. Under 200 words."
})
<commentary>
The prompt is self-contained: it states the goal, lists what to check, and caps the response length. The agent's report comes back as the tool result; relay the findings to the user.
</commentary>
</example>

`) : ""}<example>
user: "Can you get a second opinion on whether this migration is safe?"
assistant: <thinking>I'll ask the code-reviewer agent — it won't see my analysis, so it can give an independent read.</thinking>
Agent({
  description: "Independent migration review",
  subagent_type: "code-reviewer",
  prompt: "Review migration 0042_user_schema.sql for safety. Context: we're adding a NOT NULL column to a 50M-row table. Existing rows get a backfill default. I want a second opinion on whether the backfill approach is safe under concurrent writes — I've checked locking behavior but want independent verification. Report: is this safe, and if not, what specifically breaks?"
})
<commentary>
The agent starts with no context from this conversation, so the prompt briefs it: what to assess, the relevant background, and what form the answer should take.
</commentary>
</example>
`}
