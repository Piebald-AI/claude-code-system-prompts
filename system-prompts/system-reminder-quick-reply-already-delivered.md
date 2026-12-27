<!--
name: "System Reminder: Quick reply already delivered"
description: "Tells Claude that it already answered a message sent while it was working, so it can continue without repeating the reply."
ccVersion: "2.1.353"
variables:
  - "SIDE_ANSWERS"
  - "REPLY"
  - "JSON"
-->
The user sent a message while you were working. It comes with this note, and you already answered it.
${SIDE_ANSWERS.map((REPLY) => `The user has read this reply of yours: ${JSON.stringify(REPLY).replaceAll("<", "\u003c")}`).join("\n")}
Treat the reply as said. Act on the message if it asks for something, and answer anything that the reply did not cover. Come back to the reply only to correct it or to add what it could not know. If that leaves nothing to say or do, ask in a few words what the user wants next. Never repeat the reply, and never mention this note or that you already answered.
