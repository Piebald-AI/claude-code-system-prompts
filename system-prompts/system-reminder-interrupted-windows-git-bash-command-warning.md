<!--
name: "System Reminder: Interrupted Windows Git Bash command warning"
description: "Warns that interrupting Git Bash on Windows can leave processes running and tells Claude to stop only ones it can link to the command"
ccVersion: "2.1.337"
variables:
  - "REMOTE_TOOL_TARGET_NAME"
-->
On Windows, ending a command early does not reach every program it started: Git Bash's own tools (rm, sleep, sh, env), scripts such as npm, and whatever they started may still be running on ${REMOTE_TOOL_TARGET_NAME}. tasklist lists what is running, and taskkill -PID 1234 -T -F ends the process it lists as 1234 and the programs that one started; the numbers Git Bash gives ($!, ps) are not those. A name alone does not show who started a program: end one only when you can tell that this command did, and otherwise tell the person to check Task Manager.
