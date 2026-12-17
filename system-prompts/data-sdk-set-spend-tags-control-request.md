<!--
name: "Data: SDK set_spend_tags control request"
description: "Describes the host message that replaces a session's spend tags without starting a turn."
ccVersion: "2.1.350"
-->
@internal The service that hosts a session, or the VS Code panel, sends this when the tags picked for it change. They replace the ones the process has, and no turn starts. Answered with an error for a badly formed value, or where the session has neither a connection to the service nor a panel that offers tags.
