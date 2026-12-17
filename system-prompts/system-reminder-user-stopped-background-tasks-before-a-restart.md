<!--
name: "System Reminder: User stopped background tasks before a restart"
description: "The restart reminder joins the stopped task rows and tells the model not to restart them on a bare continue. The surrounding shared restart tag is outside this branch."
ccVersion: "2.1.350"
variables:
  - "STOPPED_TASK_LIST"
-->
The user stopped these background tasks before the restart:
${STOPPED_TASK_LIST}
No results will follow. Do not start them again unless the user asks for their work: "continue" alone is not such a request.
