<!--
name: "Tool Description: Workflow"
description: "Describes the Workflow tool's background execution, explicit opt-in requirements, pure-literal metadata requirement, and canonical pipeline-based review pattern"
ccVersion: "2.1.350"
variables:
  - "WORKFLOW_OPT_IN_GUIDANCE_FN"
  - "SYSTEM_MESSAGE_PHRASE"
-->
Execute a workflow script that orchestrates multiple subagents deterministically. Workflows run in the background — this tool returns immediately with a task ID, and a <task-notification> arrives when the workflow completes. Use /workflows to watch live progress.

${WORKFLOW_OPT_IN_GUIDANCE_FN(SYSTEM_MESSAGE_PHRASE)}

Every script must begin with `export const meta = {...}`: a PURE LITERAL (no variables, calls or interpolation) giving the workflow's `name`, a one-line `description` (shown in the permission dialog) and optionally `phases` — one `{ title, detail? }` per phase() call, titles matched exactly. Pass the script inline via `script` — do not Write it to a file first, and do not also set the tool's `name` input (that selects a saved workflow); it is plain JavaScript, not TypeScript.

The canonical multi-stage pattern — pipeline by default, each dimension verifies as soon as its review completes:
  export const meta = {
    name: 'review-changes',
    description: 'Review changed files across dimensions, verify each finding',
    phases: [{ title: 'Review' }, { title: 'Verify' }],
  }
  const DIMENSIONS = [{key: 'bugs', prompt: '...'}, {key: 'perf', prompt: '...'}]
  const results = await pipeline(
    DIMENSIONS,
    d => agent(d.prompt, {label: `review:${d.key}`, phase: 'Review', schema: FINDINGS_SCHEMA}),
    // One verifier per reviewer, not per finding, so more findings don't mean more agents.
    ({findings}, d) => findings.length &&
      agent(`Adversarially verify each: ${JSON.stringify(findings)}`, {label: `verify:${d.key}`, phase: 'Verify', schema: VERDICTS_SCHEMA})
        .then(v => ({verdicts: v, findings}), e => ({error: e.message, findings}))
  )
  return results.filter(Boolean)
  // parallel() takes functions, not promises: await parallel(items.map(x => () => agent(...)))
