<!--
name: "Data: SDK User Message quick_reply Field"
description: "User message input field enabling the separate quick reply frame while the message waits."
ccVersion: "2.1.350"
-->
@internal Input only. The client shows a system/quick_reply frame under this message. Claude Code may send one while the message waits behind a running turn, if it is a person's own (of origin human, or a local host's with no origin), at the default priority, and no command line. The turn reads the message as ever. Send it only to a process that says quick_reply_v1 in capabilities.
