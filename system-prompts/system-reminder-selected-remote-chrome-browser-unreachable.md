<!--
name: "System Reminder: Selected remote Chrome browser unreachable"
description: "Lists possible causes when a session's selected remote browser can't be reached and offers alternatives to a retry"
ccVersion: "2.1.335"
variables:
  - "EXTENSION_ORGANIZATION_SWITCH_NOTE"
  - "BROWSER_ALTERNATIVES_NOTE"
-->
Browser extension is not connected. The browser chosen for this session could not be reached. The computer running it may be closed or asleep, Chrome may not be running there, the Claude extension there may be signed out, or this session may not be able to connect to Chrome; this result does not say which. Tell the user these possible causes, and ask them to make sure that computer is awake, Chrome is open there and the extension is signed in to the same claude.ai account they use here. Once they have, retry.${EXTENSION_ORGANIZATION_SWITCH_NOTE} ${BROWSER_ALTERNATIVES_NOTE}
