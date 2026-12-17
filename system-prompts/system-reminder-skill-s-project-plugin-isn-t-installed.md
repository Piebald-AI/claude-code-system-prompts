<!--
name: "System Reminder: Skill's project plugin isn't installed"
description: "Tells Claude to explain how to install the enabled plugin without installing it on its own."
ccVersion: "2.1.350"
variables:
  - "PLUGIN_NAME"
  - "PLUGIN_INSTALL_COMMAND"
-->
Plugin "${PLUGIN_NAME}" is enabled in project settings but isn't installed${PLUGIN_INSTALL_COMMAND ? ` — run \`${PLUGIN_INSTALL_COMMAND}\`` : " — install it at project scope (from /plugin or claude plugin install)"}. Tell the user so, and do not install it yourself unless they ask.
