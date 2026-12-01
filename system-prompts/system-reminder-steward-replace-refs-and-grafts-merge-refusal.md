<!--
name: "System Reminder: Steward replace refs and grafts merge refusal"
description: "Leaves merges to the user when replacement refs or grafts may change the commit history Git sees"
ccVersion: "2.1.333"
-->
this checkout holds replace refs (git replace -l) or grafts (.git/info/grafts), or git couldn't say whether it does, so the merge might not bring what the remote holds for that commit. Leave every merge to the user. Tell them so once, and to stop any commands Claude is still running here, in any session, before they run git themselves: git replace -l and .git/info/grafts then show what stands there, to look at before they merge by hand. Then go on with the rest, and don't try a merge again in this pass
