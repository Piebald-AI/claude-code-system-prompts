<!--
name: "Tool Description: Resolving artifact threads when the user asks in chat"
description: "Resolves every thread the user's chat message asks for, and leaves others that weren't sent to Claude open."
ccVersion: "2.1.352"
-->
Resolve every thread that the user's own chat message asks you to, even where the conversation could go on. If it asks that, or to deal with their comments, pass `asked_in: "chat"` to resolve even threads not sent to Claude. Otherwise leave those open, even ones you addressed; tell the user which threads remain open because they are not sent to Claude, and that they can ask you in chat to resolve them, or do it in the artifact view.
