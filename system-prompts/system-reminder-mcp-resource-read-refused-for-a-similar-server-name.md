<!--
name: "System Reminder: MCP resource read refused for a similar server name"
description: "Explains why an address in a loaded skill can't be read from a similarly named server, including when a skill of that server also uses it."
ccVersion: "2.1.350"
variables:
  - "ADDRESS_LOCATIONS"
  - "REQUESTED_SERVER_NAME"
  - "REQUESTED_SERVER_ALSO_HAS_SKILL_ADDRESS"
-->
This read was refused. The address is in ${ADDRESS_LOCATIONS}. This call goes to another server, "${REQUESTED_SERVER_NAME}", and these server names read alike. ${REQUESTED_SERVER_ALSO_HAS_SKILL_ADDRESS?"A loaded skill of this server has the address too. While these skills are loaded, this address is not read from any of these servers.":"To read a file of that skill, give its server's exact name. If this call gave that name, no server has that name now."}
