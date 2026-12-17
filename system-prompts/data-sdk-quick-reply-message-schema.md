<!--
name: "Data: SDK Quick Reply Message Schema"
description: "The description on the whole system/quick_reply frame, explaining which user message the host should render it under."
ccVersion: "2.1.350"
-->
@internal A short answer of Claude to a message that waits behind the running turn, sent while that turn goes on, and only for one sent with quick_reply true. Show it under that message, also after a reload (a client of a local process keeps it itself). Of two that name one message, as a restart can leave, the later one counts. It is no row of the conversation: the turn reads the message with a note that quotes this answer.
