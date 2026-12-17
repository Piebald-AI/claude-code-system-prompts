<!--
name: "Data: SDK system init ui_roster_id field"
description: "Identifies the Remote Control roster that a client attaches to and tells it when a new attachment is needed."
ccVersion: "2.1.350"
-->
@internal Names the roster of surfaces that a Remote Control client joins with ui_attach. It changes in a new process, when the set of loaded mods changes, and whenever the process takes a client off the roster without the client asking. A client that attached under this id need not attach again at this init. Sent only over Remote Control, beside ui_surface_v1.
