<!--
name: "Data: SDK set_message_waiting messages field"
description: "Describes the list of held user messages for which the host wants a quick reply."
ccVersion: "2.1.350"
-->
Every message that the host holds now and wants a quick reply to, each with the uuid that its user frame will have and the person's own words. Claude Code answers each as if its user frame, marked quick_reply, had come, and stops for one that a later list leaves out or whose own frame comes unmarked or at a priority other than next; the turn's end empties the list. Omitted: the list stays. Sent only to a CLI that lists quick_reply_held_v1 in its answer to initialize.
