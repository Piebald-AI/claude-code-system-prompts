<!--
name: "Data: SDK user message wakeup_prompt field"
description: "Carries the text of a scheduled prompt on synthetic echoes for the VS Code panel when it can be shown as written"
ccVersion: "2.1.334"
-->
@internal Output only, beside `wakeup_source` and under its rules. On the synthetic echo that starts the turn of a scheduled task's plain prompt, written only to the VS Code panel, whose read of a stored session gives such rows the same form. The echo's content is empty. `text` is the prompt as the conversation holds it, which the model, a plugin or a file may have written. It is left out where the prompt also holds words that Claude Code wrote for the model. The notices about missed and ended tasks have no such echo.
