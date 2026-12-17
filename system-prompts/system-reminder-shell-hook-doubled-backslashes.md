<!--
name: "System Reminder: Shell hook doubled backslashes"
description: "Explains a shell tool refusal and asks the assistant to tell the user to remove an obsolete hook workaround."
ccVersion: "2.1.350"
-->
This didn't run, because a hook doubles backslashes. Ask the user to remove that workaround. Claude Code no longer needs it, and the doubled command could change or delete the wrong files. Commands without backslashes still run.
