<!--
name: "Data: SDK can_use_tool ask_rule_source field"
description: "Shows the first matching Ask rule's source in the editor panel without letting the host answer or hide the prompt"
ccVersion: "2.1.350"
-->
@internal The source (a PermissionRuleSource word) of the ask rule that is the reason for this prompt, for the whole call or a part of a chained command. It names the first rule that matched, not the strongest, and says nothing of checks that the rule's ask took the place of, for this part or another. Not sent where the ask bears another reason or mark, nor with command_reason. A host that does not know the source still knows that an ask rule asks. Sent as protected_file is, on this process's stdout, but to the desktop app's Code tab too. For display only: never answer or hide a prompt because of it.
