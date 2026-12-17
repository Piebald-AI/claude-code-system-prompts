<!--
name: "Skill: Code review instructions for one layer of a branch stack"
description: "Defines the diff range, rules for reviewing a single layer, and the context to pass to reviewer agents."
ccVersion: "2.1.350"
variables:
  - "STACKED_REVIEW_OPENING"
  - "STACK_PARENT_COMMIT"
  - "COMMENT_TARGET_OVERRIDE"
  - "STACK_LOWER_DIFF_START"
  - "STACK_LOWER_DIFF_END"
  - "BLOCKING_LOWER_DEFECT_NOTE"
  - "STACK_LAYERS_ABOVE_NOTE"
-->
${STACKED_REVIEW_OPENING}Review target: `${STACK_PARENT_COMMIT}...HEAD plus uncommitted changes`

The checked-out branch is one layer of a stack of branches. Review this layer alone. Its diff is `git diff ${STACK_PARENT_COMMIT}...HEAD`: ${STACK_PARENT_COMMIT} is the commit at the tip of the branch beneath. In the instructions after this section, that range takes the place of any other range and of `HEAD~1` in a `git diff` command: do not fall back to one of those, even if this range's diff is empty. `git diff HEAD`, for uncommitted changes, stays as it is.${COMMENT_TARGET_OVERRIDE}

The layers below this one are each reviewed on their own. Read their code for context, but report no problem on a line that they introduced, not even as pre-existing: `git diff ${STACK_LOWER_DIFF_START}...${STACK_LOWER_DIFF_END}` shows those lines. A defect that lives in a lower layer's code stays out even where this layer calls that code: do not move it onto the calling line. Do report, on this layer's line, where this layer itself misuses lower code that is right as written: a wrong unit or argument, an ignored error, a broken contract.${BLOCKING_LOWER_DEFECT_NOTE}
${STACK_LAYERS_ABOVE_NOTE}
If you start subagents, give each one everything from the `Review target:` line down to this sentence, word for word: they see none of it.
