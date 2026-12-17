<!--
name: "System Reminder: Attached machine folder released (call result)"
description: "Tells Claude that the person at an attached machine disconnected the session from the folder it was using, that nothing is down, to do the rest without that machine and say what is left undone, and to ask for the folder again only if the user wants"
ccVersion: "2.1.350"
variables:
  - "RELEASED_MACHINE"
  - "USES_MACHINE_SPECIFIC_TOOLS"
-->
The person at ${RELEASED_MACHINE} disconnected this session from the folder it was using there. Nothing on ${RELEASED_MACHINE} is down. ${USES_MACHINE_SPECIFIC_TOOLS ? `Ask the user before you run here in the cloud what was meant for ${RELEASED_MACHINE}` : `Do the rest of the task without ${RELEASED_MACHINE}`} and tell the user what that leaves undone; ask for the folder again only if the user wants you to. ${USES_MACHINE_SPECIFIC_TOOLS ? `Do not call ${RELEASED_MACHINE}'s tools until it is attached again.` : `Do not call ${RELEASED_MACHINE} with "_host" until it is attached again.`}
