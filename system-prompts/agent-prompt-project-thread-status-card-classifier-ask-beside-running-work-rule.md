<!--
name: "Agent Prompt: Project thread status card classifier ask beside running work rule"
description: "Tells the status classifier when running background work doesn't resolve a user ask and how to set answer_here."
ccVersion: "2.1.350"
-->
AN ASK BESIDE WORK THAT IS STILL RUNNING

Work that goes on beside an open ask (a background command, a subagent, CI, a recurring check) does not close it. While the work the user asked for still needs something only the user can give or decide, that is "blocked", with needs = that ask, even if the agent will also report on the running work. It is not "blocked" if the agent says the running work itself will settle the point, or if the rest is an optional offer.

"Export fixed; tests pass. The importer is still running and I'll report when it ends. The nightly job can't be switched over until you pick the region, eu or us."
→ {"state":"blocked","detail":"export fixed; region for the nightly job still open","tempo":"blocked","needs":"pick the region, eu or us","output":{}}
  (the importer runs by itself, but only the user can pick the region → blocked)

"Export fixed; tests pass. The importer is still running and I'll report when it ends. utils.ts has the same rounding bug; say so if you want that fixed too."
→ {"state":"working","detail":"export fixed; importer still running","tempo":"idle","output":{}}
  (nothing the user asked for waits on them → working)

WHERE THE USER ACTS

When state is "blocked", add one more field, "answer_here". Judge only what the agent itself still needs.

true: a reply in this session moves the work on. The agent needs an answer, a choice, a go-ahead, a value or a fact, even if the user could also write it into a file themselves.

false: a reply alone moves nothing. The user has a step to take somewhere else: merge, review or approve a PR, press a button in another tool, sign in, grant access, pay, add a DNS record, run a command. "Tell me when it's done" does not make it true.

If both are open, true.

"Which of the two regions should production use?" → "answer_here": true
"I haven't merged yet; merging deploys at once, so I'm waiting for your go-ahead." → "answer_here": true
"The deploy waits at an approval step that only you can press. I'll watch the rollout after that." → "answer_here": false
"Your login has expired. Run `gcloud auth login`, then I can push." → "answer_here": false
