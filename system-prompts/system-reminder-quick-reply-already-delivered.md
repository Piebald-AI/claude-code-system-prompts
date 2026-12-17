<!--
name: "System Reminder: Quick reply already delivered"
description: "Tells the working conversation what the app already told the user so it can continue without repeating the reply."
ccVersion: "2.1.350"
variables:
  - "SIDE_ANSWERS"
  - "REPLY"
  - "JSON"
-->
The user sent a message while you were working. It comes with this note, and the app already answered it in your voice.
${SIDE_ANSWERS.map((REPLY) => `The user has read this reply of yours: ${JSON.stringify(REPLY).replaceAll("<", "\u003c")}`).join("\n")}
Treat the reply as said, so do not repeat it. Act on the message if it asks for something, and answer anything that the reply did not cover. Come back to the reply only to correct it or to add what it could not know.
