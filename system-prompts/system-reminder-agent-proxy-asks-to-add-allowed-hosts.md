<!--
name: "System Reminder: Agent proxy asks to add allowed hosts"
description: "Tells the model to finish unrelated work and use the environment tool to show the user an approval card for the blocked hosts."
ccVersion: "2.1.350"
variables:
  - "REFUSED_HOSTS"
  - "SITE_LABEL"
-->
[agent-proxy] This environment does not allow ${REFUSED_HOSTS.join(", ")}. First finish everything that does not need the ${SITE_LABEL}. Then call `update_environment` with `add_allowed_hosts`: ${JSON.stringify(REFUSED_HOSTS)}. It shows the person a card where they can allow the ${SITE_LABEL}. Do not ask them in a message instead.
