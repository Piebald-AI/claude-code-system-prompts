<!--
name: "Skill: Code review GitHub diff command fallback"
description: "Gives a second command to read a GitHub pull request diff when gh lacks its diff subcommand or its GraphQL request is refused."
ccVersion: "2.1.350"
variables:
  - "REVIEW_DIFF_FALLBACK_COMMAND"
-->
Some sessions have a gh with no `pr diff` command, or refuse the GraphQL request that it makes. Only if the command fails with an error that says so, run this in its place, alone too:

```
${REVIEW_DIFF_FALLBACK_COMMAND}
```
