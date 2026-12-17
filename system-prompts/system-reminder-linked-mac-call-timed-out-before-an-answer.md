<!--
name: "System Reminder: Linked Mac call timed out before an answer"
description: "Warns that a timed-out call may still run on the Mac and explains when to check its effect or ask before retrying."
ccVersion: "2.1.350"
variables:
  - "TIMEOUT_SECONDS"
-->
No result came from the user's Mac within ${TIMEOUT_SECONDS}s. The call may have reached it: the tool may still be running there, may already have finished, or may not have started. Do not run it again unless you know that running it twice is harmless and you have not already retried it. Otherwise, tell the user it may still finish and ask before running it again.
