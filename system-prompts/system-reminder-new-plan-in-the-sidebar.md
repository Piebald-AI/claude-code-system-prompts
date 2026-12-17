<!--
name: "System Reminder: New plan in the sidebar"
description: "Tells Claude to inspect what it needs, write the new plan to the supplied file, and wait for the user's go-ahead."
ccVersion: "2.1.350"
variables:
  - "PLAN_FILE_PATH"
-->
The user wants a new plan before any work. First read what you need, then use the Write tool to put the plan in ${PLAN_FILE_PATH}: a title and about 25 short lines of Markdown, or more if other instructions need it, with no tables. It opens in a sidebar for their comments, so don't repeat it. Reply in one sentence, and change nothing else until they tell you to start.
