<!--
name: "Data: totalTokensReminder setting"
description: "Documents the session's token-budget reminder modes and default behavior."
ccVersion: "2.1.350"
-->
@internal Emit a <total_tokens>N tokens left</total_tokens> block in the system prompt, after each tool result, and (when totalTokensReminderAfterUserTurn is on) after each regular user prompt. 'infinite' uses the literal value Infinite, 'padded-countdown' counts down from totalTokensReminderBudget (re-anchoring to the full budget on each regular user prompt when totalTokensReminderAfterUserTurn is on — task-budget semantics). Defaults to padded-countdown for a model with the total_tokens_reminder capability, else off. 'fixed' and 'countdown' no longer have any effect. Env var CLAUDE_CODE_TOTAL_TOKENS_REMINDER overrides.
