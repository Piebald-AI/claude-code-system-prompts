<!--
name: "Data: SDK User Message starts_stopped Field"
description: "Input-only user message field recording a person's Stop before posting."
ccVersion: "2.1.350"
-->
@internal Input only. The person pressed Stop before the sender could post this message. The turn that the message opens is interrupted at its system/init, after prompt hooks and slash commands have run and the message is stored. The message joins no running turn and shares none with an unmarked message. It does nothing on a message that is not the person's own or asks for no reply.
