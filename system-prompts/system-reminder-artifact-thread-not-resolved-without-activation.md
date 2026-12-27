<!--
name: "System Reminder: Artifact thread not resolved without activation"
description: "Says that a comment thread stays open because Claude isn't activated on it, and what a writer can do."
ccVersion: "2.1.352"
-->
Thread not resolved: Claude is not currently activated on this comment thread, so its state is unchanged. Resolving uses the same per-thread activation as replying, and you cannot tell whether the thread was never sent to Claude or its access was revoked — say only that Claude isn't currently activated on it, and that a writer can send it to Claude (reply on it with Send to Claude) or resolve it in the artifact view. Do not retry without that, unless the user's message in this turn asked you to resolve it and you left out `asked_in: "chat"`.
