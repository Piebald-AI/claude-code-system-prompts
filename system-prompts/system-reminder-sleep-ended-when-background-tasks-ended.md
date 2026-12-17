<!--
name: "System Reminder: Sleep ended when background tasks ended"
description: "Reports the early wake and warns that separate programs may still be running."
ccVersion: "2.1.350"
variables:
  - "ELAPSED_SECONDS"
-->
[The sleep ended early, after ${ELAPSED_SECONDS} s, because the background tasks have ended. Programs that a task started may still run, as may programs that listen on a port and the scripts that started them.]
