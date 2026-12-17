<!--
name: "Data: SDK hook matcher judgesSaves field"
description: "Documents how a host PreToolUse matcher can also judge an Artifact save outside the session scratchpad."
ccVersion: "2.1.350"
-->
@internal PreToolUse only, and only from the process that owns the CLI's stdin. On a matcher that covers Write, true says that these callbacks are also asked before the CLI's own artifact tools save a file, about each folder outside the session's scratchpad, as about a Write in it; any answer but an allow or no opinion refuses the save (docs/desktop-host-contract.md D160b). Ignored by a CLI that predates the field.
