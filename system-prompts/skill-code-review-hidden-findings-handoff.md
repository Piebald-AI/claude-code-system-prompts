<!--
name: "Skill: Code review hidden findings handoff"
description: "Tells the model to act only on shown findings and report briefly what it posted or fixed."
ccVersion: "2.1.350"
variables:
  - "HIDDEN_GRADES"
-->
The user is not shown the findings graded ${HIDDEN_GRADES.join(" or ")}, other than those whose category is `security` or `review-md`. Act only on the findings that are shown. Do not post, fix, count or mention the others beside the list, not even as skipped. After the list, say briefly what you posted or fixed.
