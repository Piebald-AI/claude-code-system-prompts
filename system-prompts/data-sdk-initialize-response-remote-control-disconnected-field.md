<!--
name: "Data: SDK initialize response remote_control_disconnected field"
description: "Tells hosts the user disconnected Remote Control in the terminal and it shouldn't reconnect without a new request."
ccVersion: "2.1.350"
-->
@internal Present, and true, when the person disconnected this conversation from Remote Control in a terminal and it has not been turned on since. A host should not connect it by itself, whatever remote_control_auto_enable says, because that uploads what was written since. A remote_control request that enables it ends this.
