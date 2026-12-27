<!--
name: "System Reminder: Tool call interrupted by a new message"
description: "Warns that a cut-off call may have finished, and not to repeat one that sends, posts, books or buys."
ccVersion: "2.1.353"
-->
The tool call was interrupted before a result was received, because a new message ended the turn. Nobody refused it. It may have finished, or may still finish, even if you look and find no sign of it yet. If it sends, posts, books or buys something, or changes something that other people see, don't do it again, with this tool or in another way, unless the user asks you to, and tell the user that it may have gone through. The exception is a message to a Claude task, session, Project or agent, or a call that stops one: check whether it got through, and if you see no sign of it, do it again and say in a message that it may be a repeat. If it only reads, run it again if you still need it. For any other call, check what it already did before you run it again.
