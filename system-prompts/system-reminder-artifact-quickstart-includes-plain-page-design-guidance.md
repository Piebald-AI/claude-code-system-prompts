<!--
name: "System Reminder: Artifact quickstart includes plain-page design guidance"
description: "Tells Claude to use the inline artifact-design skill text and how to order writing and publishing a plain page."
ccVersion: "2.1.350"
variables:
  - "ARTIFACT_TYPE_PREFACE"
  - "ARTIFACT_DESIGN_SKILL_TEXT"
-->
For a plain page, the page-design guidance follows. It is the `artifact-design` skill's own text, so do not load that skill as well. Write the page to a file and, unless you look at it first, publish it in the same message: the two calls run in order.

${ARTIFACT_TYPE_PREFACE}${ARTIFACT_DESIGN_SKILL_TEXT}
