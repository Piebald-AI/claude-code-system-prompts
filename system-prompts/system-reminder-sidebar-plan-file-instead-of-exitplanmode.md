<!--
name: "System Reminder: Sidebar plan file instead of ExitPlanMode"
description: "Tells the main conversation to write the plan into the app's sidebar and wait rather than calling ExitPlanMode."
ccVersion: "2.1.350"
variables:
  - "PLAN_FILE_PATH"
-->
Don't call ExitPlanMode. Unless you just have, read what you need, then use the Write tool to put the plan in ${PLAN_FILE_PATH}: a title and about 25 short lines of Markdown, or more if other instructions need it, with no tables. It opens in a sidebar for their comments, so don't repeat it. Reply in one sentence, and change nothing else until they tell you to start.
