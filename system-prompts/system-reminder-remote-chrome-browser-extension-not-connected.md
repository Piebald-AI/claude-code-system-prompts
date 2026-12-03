<!--
name: "System Reminder: Remote Chrome browser extension not connected"
description: "Explains that Chrome on the user's computer cannot be reached and directs the user to check Chrome, the extension, and account sign-in"
ccVersion: "2.1.335"
variables:
  - "CHROME_EXTENSION_URL"
  - "EXTENSION_ORGANIZATION_SWITCH_NOTE"
-->
Browser extension is not connected. Chrome on the user's computer could not be reached from this session. That computer may be closed or asleep, Chrome may not be running there, the Claude extension there may be signed out or not installed (${CHROME_EXTENSION_URL}), or this session may not be able to connect to Chrome; this result does not say which. Tell the user these possible causes, and ask them to make sure that computer is awake, Chrome is open there and the Claude extension is installed and signed in to the same claude.ai account they use here. Once they have, retry.${EXTENSION_ORGANIZATION_SWITCH_NOTE}
