<!--
name: "Data: SDK ui_view request schema"
description: "Describes the plugin transcript view request and how the desktop client answers it"
ccVersion: "2.1.333"
-->
@internal Agent-originated: a plugin's `$.ui.view` reached the bottom of the `ui.view` chain in a headless session, raised by a press's own handler while it ran (a `ui.view` hook can hold it past the press, or pass it down more than once); the app shows that agent's transcript, or closes it, and answers `{shown}`. Sent only to the client whose `client_id` the press carried, when its ui_attach named `ui_view` under `answers`, and never handed to another client. Unanswered within 5 s, or unparsable, resolves the plugin `{deny}`; an error-shaped reply does not settle it. Over a remote session transport it is sent, and its answer taken, under the rules of ui_copy.
