<!--
name: "System Reminder: McpEvents subscription approval line too long"
description: "Explains why a subscription whose full approval text won’t fit in the dialog can’t be approved."
ccVersion: "2.1.350"
-->
The approval dialog cannot show this call in full, so nobody can approve it. The server, the event, the arguments as JSON and the description must fit one line of 2000 characters, in which a character that would not draw takes six, with no long run of combining marks on a letter and no text like "… [+1 graphemes]", the dialog's own sign of a cut.
