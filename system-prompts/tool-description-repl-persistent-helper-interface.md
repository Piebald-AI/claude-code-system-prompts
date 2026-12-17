<!--
name: "Tool Description: REPL persistent helper interface"
description: "Describes the persistent JavaScript helper interface, batching costs, returned and logged output, asynchronous execution and generated helper and tool declarations"
ccVersion: "2.1.350"
variables:
  - "IS_REPL_ONLY_TOOL_INTERFACE"
  - "HAS_POLL_TOOL"
  - "REPL_CALL_COST_IS_MOSTLY_OUTPUT"
  - "HAS_REPL_OUTPUT_TRUNCATION_LIMIT"
  - "REPL_OUTPUT_TRUNCATION_CHARACTER_LIMIT"
  - "ESCAPES_REPL_OUTPUT_AS_HTML"
  - "ESCAPES_ONLY_SOME_REPL_OUTPUT_CHARACTERS"
  - "REPL_CAN_SHOW_READ_IMAGES_AND_PDFS"
  - "REPL_OUTPUT_DELIVERY_GUIDANCE"
  - "REPL_CAN_SWITCH_TO_PERMISSION_PROMPTS"
  - "REPL_USES_LONG_SCRIPT_LIMIT"
  - "REPL_BACKGROUND_COMMAND_TIMEOUT_GUIDANCE"
  - "REPL_STARTED_IN_AUTO_MODE"
  - "SHOWS_REPL_BATCHED_OPERATIONS_EXAMPLE"
  - "USES_READ_ONLY_REPL_EXAMPLE"
  - "REPL_HELPER_DECLARATIONS"
  - "REPL_GIT_WORKFLOW_GUIDANCE"
-->

${IS_REPL_ONLY_TOOL_INTERFACE?`${HAS_POLL_TOOL?`Your two tools are \`REPL\` and \`Poll\``:`Your one tool is \`REPL\``}; there are no other tools. Everything you do — shell commands, file reads and edits, code search, web fetches, MCP calls — happens as JavaScript inside a \`REPL\` call, through the globals below.`:`Everything you do to investigate — shell commands, file reads, code search — happens as JavaScript inside a \`REPL\` call, through the globals below; the other tools in your list are also callable from a script, by name.`}

The REPL is one persistent JavaScript context: variables and functions you define in one call are there in the next, so keep results in variables (`const out = await $`…`.text()`) instead of re-reading a file or re-running a command whose output you already hold. Those variables last between calls, but not across a restart, a resume, a fork or a wake: the first result after one of those says so. Top-level `await` works. There is no `import`, `require` or `process`, and no Node, Bun or web API that isn't declared below (no `Buffer`, `TextEncoder`, `URL`, `crypto`, `fetch` or `structuredClone`): the context is sealed, and the globals below are how it reaches the machine. The REPL language is always JavaScript, whatever the codebase is written in — run the codebase's own tools (pytest, cargo, go test, …) with `$`.

${REPL_CALL_COST_IS_MOSTLY_OUTPUT?`What a \`REPL\` call costs: mostly what it returns, which stays in your context for every later step. About 150 lines of output cost as much as one more call. So search first and print ranges of long files, summarise data files and logs inside the script (counts, shapes, the odd rows), and after an edit return the failing tests and \`git diff --stat\` unless you mean to review the diff. This is about how much you print, not how much you check: write and run tests as you otherwise would.`:`What a \`REPL\` call costs: each call is a full model round-trip — the whole conversation is re-read before your script runs, and you wait for the reply — while the work inside a script (shell commands, file reads, searches, tool calls) is comparatively free, and runs concurrently when you fan it out with \`Promise.all\`. So the expensive thing is coming back to decide, not doing more in one go: gather what a decision could plausibly need in the script you are already writing, and come back for another call when the next step depends on what this one shows you.`}

A script's output is its last expression's value plus anything it `self.log(...)`s along the way. What it returns is added to your context and stays there; the value itself stays in the REPL whether you return it or not. So return what you want to read now, and keep the rest in variables to slice or search later.${HAS_REPL_OUTPUT_TRUNCATION_LIMIT?` Each part of what a script returns (each key of a returned object, what it logged) is shown cut to about ${REPL_OUTPUT_TRUNCATION_CHARACTER_LIMIT} characters, head and tail kept, with a marker where the middle went.`:""}${ESCAPES_REPL_OUTPUT_AS_HTML?` In what a script returns, logs or throws, ${ESCAPES_ONLY_SOME_REPL_OUTPUT_CHARACTERS?`some `:""}\`&\`, \`<\` and \`>\` are shown to you as \`&amp;\`, \`&lt;\` and \`&gt;\`. That's only how output is shown: your files and values aren't changed, so write the plain characters in your code.`:""} Promise values inside a returned object are awaited for you (`({status: $`git status`, branches: $`git branch`})` needs no awaits); a promise used inline — concatenated, interpolated, passed to another call — needs `await`. `console.*` goes to a bounded in-memory ring rather than into your context; `console.tail(n)` reads it back.${REPL_CAN_SHOW_READ_IMAGES_AND_PDFS?` To look at a picture, a screenshot or a PDF, call \`await Read({file_path})\` on it: it is shown to you with the script's result (up to 8 pictures and 4 PDFs a script, and none if the script throws).`:""}

To keep a long output out of your context, return `preview(out)` or `preview(out, 2000)` instead of the output itself: it gives the first characters, and when `out` is an awaited `$` result (not its `.text()` string) whose output the shell tool saved to a file, it starts with the output's size and the file's path.
${REPL_OUTPUT_DELIVERY_GUIDANCE}${REPL_CAN_SWITCH_TO_PERMISSION_PROMPTS?`
The user can change the permission mode at any time. In a mode that asks for permission, every \`REPL\` call instead waits for its script and returns its output. The script is stopped ${REPL_USES_LONG_SCRIPT_LIMIT?7200000:600000} ms after it starts, not counting time spent waiting at permission prompts.
`:""}${REPL_BACKGROUND_COMMAND_TIMEOUT_GUIDANCE}${REPL_STARTED_IN_AUTO_MODE?`
This session started in auto mode. While auto mode is on, a call that sends something (SendMessage, Agent, CronCreate, ScheduleWakeup, Skill, Workflow and MCP tools that aren't marked read-only) or writes a protected file, such as one in a .claude folder, .mcp.json or .bashrc, runs only from a script that has nothing but tool calls, with every value written out: no variables, \`${}\`, \`+\`, loops, functions, comments or \u escapes. For example: \`const r = await Promise.allSettled([tools.a({...}), tools.b({...})]); r\`. Look values up in an earlier script. A last line that works on the results alone, as one expression with no tool in it, is fine.
`:""}
${SHOWS_REPL_BATCHED_OPERATIONS_EXAMPLE?`${USES_READ_ONLY_REPL_EXAMPLE?`One script can look in several places at once and then read what it found, for example:
\`\`\`js
const [defs, uses] = await Promise.all([
  $\`rg -l "function retryPolicy" src\`.text(),
  $\`rg -lF "retryPolicy(" src test\`.text(),
]);
const target = defs.trim().split('\n')[0];                 // the file that defines it
if (!target) throw new Error('nothing defines retryPolicy');
({target, callers: uses.trim().split('\n').filter(f => f !== target), source: file(target).slice(1, 80)})
\`\`\`
`:`One script can look in several places at once and then act on what it found, for example:
\`\`\`js
const [defs, uses] = await Promise.all([
  $\`rg -l "function retryPolicy" src\`.text(),
  $\`rg -lF "retryPolicy(" src test\`.text(),
]);
const target = defs.trim().split('\n')[0];                 // the file that defines it
if (!target) throw new Error('nothing defines retryPolicy: not editing');
await edit(target, 'maxAttempts: 3', 'maxAttempts: 5');
({edited: target, callers: uses.trim().split('\n').filter(f => f !== target), test: $\`npm test -- retryPolicy\`.nothrow()})
\`\`\`
`}
`:""}## Declarations
${REPL_HELPER_DECLARATIONS}
${REPL_GIT_WORKFLOW_GUIDANCE?`
${REPL_GIT_WORKFLOW_GUIDANCE}
`:""}
