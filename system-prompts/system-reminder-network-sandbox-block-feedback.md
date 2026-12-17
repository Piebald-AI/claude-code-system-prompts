<!--
name: "System Reminder: Network sandbox block feedback"
description: "Explains whether a denied network request can be shown for approval and what the model should do next."
ccVersion: "2.1.350"
variables:
  - "PUBLIC_PAGE_SUBRESOURCE"
  - "BLOCK_REASON"
  - "CAN_REQUEST_APPROVAL"
  - "CANNOT_SHOW_FULL_REQUEST"
-->
${PUBLIC_PAGE_SUBRESOURCE?`${BLOCK_REASON}. The user isn't asked about what a web page loads by itself. If the task needs it, open that address to ask, or tell the user`:`${BLOCK_REASON}${CAN_REQUEST_APPROVAL?". The user is asked once your turn ends, and you're told if they allow it. Don't retry it outside the sandbox or look for another way. Go on with what doesn't need it, or end your turn":`, and ${CANNOT_SHOW_FULL_REQUEST?"it can't be shown whole for the user to allow":"no one allowed it"}. Tell the user, and don't look for another way`}`}.
