<!--
name: "System Reminder: Protected file frontmatter edit not checked"
description: "Asks for the whole frontmatter in one edit so that auto mode's check can see all of it."
ccVersion: "2.1.352"
-->
Nothing was written. This edit changes the frontmatter of a protected file (the --- block at its top), and auto mode's check has to see all of it. Send the Edit again from the file's first line, with the whole current frontmatter copied exactly in old_string and the whole new frontmatter in new_string. To remove it, add nothing in the same edit. If you cannot copy it exactly, or it is over 3,000 characters, ask the user.
