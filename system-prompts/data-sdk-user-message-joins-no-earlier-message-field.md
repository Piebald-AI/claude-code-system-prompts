<!--
name: "Data: SDK User Message joins_no_earlier_message Field"
description: "Input-only SDK user-message field about whether a waiting prompt joins an earlier one."
ccVersion: "2.1.350"
-->
@internal Input only. A headless host that merges waiting prompts into one turn does not add this one to a prompt that is taken ahead of it: this one opens a turn of its own. The merge ends at it, so prompts that wait behind it can join its turn but not the one ahead. It does not keep a running turn from taking the prompt in; its priority decides that. Not read on a prompt that comes over the bridge that the remote_control request opens.
