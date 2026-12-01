<!--
name: "Data: SDK ui_invalidate prompts_screened field"
description: "Signals that a plugin load or reload can change how the CLI records typed prompts"
ccVersion: "2.1.333"
-->
@internal Present while a mod may change what is recorded of a typed line (a hook on `prompt.submit`, `command.run`, `session.append`, `classic.UserPromptSubmit`, `classic.UserPromptExpansion` or, for a line sent to the session, `session.receive`; mods not yet known; or an organization policy that lists a plugin or cannot be read): what the `prompts_screened_v1` capability says on `system/init`, said as soon as a plugin load or reload makes it so. Absent says nothing: the next `system/init` does.
