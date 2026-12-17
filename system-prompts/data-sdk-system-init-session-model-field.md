<!--
name: "Data: SDK system init session_model field"
description: "Reports the session's selected model separately from the model used for a particular cloud, Remote Control, or server turn."
ccVersion: "2.1.350"
-->
@internal Only on a turn's init from a cloud or Remote Control worker (`--sdk-url`) or a claude-code-server tenant: the session's model, the same value that a set_model answer names. It is read when the init is queued, so an init that a worker queues after its answer to a set_model names that pick or a later one. It can differ from `model`, for example when a command or skill file names a model for this one turn, or when the session's model moved after the turn started. When absent, use `model`.
