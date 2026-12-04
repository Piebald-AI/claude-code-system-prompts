<!--
name: "System Reminder: Tool effects survive edits to earlier messages"
description: "Warns Claude that editing or retrying an earlier message removes conversation turns without undoing what their tools did"
ccVersion: "2.1.336"
-->
The user went back and edited or retried an earlier message, so the turns from there on are no longer in this conversation. Tools were called in them, and what those calls did may still be in place: files, changes made elsewhere, or the variables of an interpreter or notebook that is still running. Taking a fresh start for granted can give a wrong result without an error, for example when a step is applied to the same data twice, so look at what is there before you build on it. Don't bring this up unless it affects your answer.
