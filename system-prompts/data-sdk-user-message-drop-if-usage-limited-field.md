<!--
name: "Data: SDK User Message drop_if_usage_limited Field"
description: "Named SDK user-message input field about a person's repeated task when a usage limit blocks it."
ccVersion: "2.1.350"
-->
@internal Input only. For a prompt that repeats an earlier task at the person's request, and that the person does not see. If a usage limit or a lack of usage credits refuses its turn before any reply, later turns read a short note in place of the prompt's last content block. The message keeps its place and uuid.
