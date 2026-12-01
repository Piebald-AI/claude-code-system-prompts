<!--
name: "Data: SDK can_use_tool ask_only_false_cause field"
description: "Lists why the host's MCP permission request can't be treated as a default or plan-only ask"
ccVersion: "2.1.333"
-->
@internal Why server_policy_ask_only or plan_floor_ask_only is false, for the same hosts and tools as plan_floor_ask_only. The first that holds: 'managed_hook', a hook of managed settings or of a plugin known to be the organization's; 'unsettled', plugins or managed settings are still loading or could not be read; 'plugin_hook', another plugin's hook, which may still be the organization's; 'own_hook', any other PermissionRequest hook; 'other'. A later cause may hold as well. This ask is not judged again. Never allow a call because of it. Treat an unknown or absent value as 'other'.
