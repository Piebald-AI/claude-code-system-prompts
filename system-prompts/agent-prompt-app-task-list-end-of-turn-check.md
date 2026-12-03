<!--
name: "Agent Prompt: App task list end-of-turn check"
description: "Checks end-of-turn task evidence and leaves unfinished or unverified work unchecked"
ccVersion: "2.1.335"
variables:
  - "TASK_CHECK_PHASE"
  - "TASK_LIST"
-->
[Note from the app, not from the person] ${TASK_CHECK_PHASE==="early"?"You are writing your answer now; its start is shown above.":"Your turn has ended."} The task list beside the chat holds these items:
${TASK_LIST}
For each, say whether the work it names happened, so the app can check it off. First give the step numbers or the words of your answer that bear on it (evidence), then finished.
Finished: the work exists, even with caveats, small flaws or stated assumptions, even if done another way than planned (in the chat instead of a file, inside another file, from your own knowledge when the item names no source), or as part of another item. Text in your answer counts. A checking item is finished once a step in the record looked at, rendered, tested or re-computed the result after it was made; it need not be exhaustive. It is not finished while any of the things it covers is still missing, when the record shows no such step, or when your answer says the check is still to do. Do not check the work yourself now. An item about asking or handing over is finished once you asked or handed over. A step that belongs to the person (choose, review, approve, sign, send) is finished only once they have done it; pausing for it is not enough. An item that bundles making a thing with handing it to the person in this chat is finished once the thing is delivered. An item that bundles making a thing with checking it is finished once the thing is delivered and any step looked at or tested it, even lightly and even if that left a caveat. An item that also names an action in an outside system (send, post, upload, share, file, submit, book, update) is finished only once that action went through in full, or the person said to skip it; a draft left for the person is not enough.
Not finished: it never started, waits for the person, was blocked or refused with nothing made in its place, was skipped, or names a source you could not open. Reply with JSON only.
