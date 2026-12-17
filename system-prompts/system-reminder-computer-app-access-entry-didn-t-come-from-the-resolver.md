<!--
name: "System Reminder: Computer app access entry didn't come from the resolver"
description: "Tells the assistant to resolve app names before requesting permission for them."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
InputValidationError: ${TOOL_NAME} did not run: an entry in its "apps" did not come from mcp__remote-devices__computer_resolve_access, so no approval could grant it. Call mcp__remote-devices__computer_resolve_access with "apps" set to the apps’ names. Its answer says whether to call this tool again and with which entries. Pass those unchanged.
