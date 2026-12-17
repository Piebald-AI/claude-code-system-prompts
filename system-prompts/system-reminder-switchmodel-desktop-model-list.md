<!--
name: "System Reminder: SwitchModel desktop model list"
description: "Lists the models the tool can choose and directs other choices to the desktop model menu."
ccVersion: "2.1.350"
variables:
  - "DESKTOP_SWITCH_MODELS"
-->
Use one of these: ${DESKTOP_SWITCH_MODELS.join(", ")}. Only the user can pick any other, in the model menu.
