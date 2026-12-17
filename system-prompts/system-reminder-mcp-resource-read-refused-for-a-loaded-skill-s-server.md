<!--
name: "System Reminder: MCP resource read refused for a loaded skill's server"
description: "Tells the assistant to read a loaded skill's address through the server that supplied it."
ccVersion: "2.1.350"
variables:
  - "ADDRESS_LOCATIONS"
  - "REQUESTED_SERVER_NAME"
-->
This read was refused. The address is in ${ADDRESS_LOCATIONS}. This call goes to another server, "${REQUESTED_SERVER_NAME}". An address in a loaded skill is read only from that skill's server. To read a file of a loaded skill, give the name of its server. If no server has that name now, load the skill again.
