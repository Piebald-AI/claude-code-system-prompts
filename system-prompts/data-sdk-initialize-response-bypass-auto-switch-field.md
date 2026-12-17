<!--
name: "Data: SDK initialize response bypass_auto_switch field"
description: "Reports a startup switch from bypass permissions to auto mode or a related hold and tells hosts how to answer a switch-back prompt."
ccVersion: "2.1.350"
-->
@internal Present when the session was launched in bypassPermissions and Claude Code started it in auto instead, or holds bypassPermissions again (keepsBypassHeld). bypassPermissions is refused until a set_permission_mode with answers_bypass_switch_back. Beside bypass_auto_offer, nothing is held until a yes. Only in answer to offersBypassSwitchBack or keepsBypassHeld.
