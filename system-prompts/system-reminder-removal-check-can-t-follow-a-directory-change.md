<!--
name: "System Reminder: Removal check can't follow a directory change"
description: "Asks for the whole path in the removal command so the safety check can see what's being removed."
ccVersion: "2.1.350"
variables:
  - "BASE_DENIAL_MESSAGE"
  - "REMOVAL_COMMAND"
-->
${BASE_DENIAL_MESSAGE}

To let the check see what would be removed, name the folder's whole path in the ${REMOVAL_COMMAND} command, keep any wildcard, and leave out the cd.
