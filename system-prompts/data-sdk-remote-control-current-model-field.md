<!--
name: "Data: SDK Remote Control current_model field"
description: "Reports the connected session's model so Remote Control clients can match it instead of switching the session to their own default"
ccVersion: "2.1.335"
-->
@internal The CLI's active model at connect time. Remote Control clients (web/mobile) sync their model dropdown TO this value on connect instead of sending set_model with their own default — without it, connecting from a phone silently switches the terminal's model (CC-2659). A cloud worker, a `claude remote-control` child and a claude-code-server tenant name the model the next turn runs, spelled as system/init's `model`, and leave it out while a set_model is unread, a model change is being applied or a parked tenant is unclaimed. A host on stdin is not sent it.
