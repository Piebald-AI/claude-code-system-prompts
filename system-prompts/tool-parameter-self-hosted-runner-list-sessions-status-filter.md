<!--
name: "Tool Parameter: Self-hosted runner list sessions status filter"
description: "Explains why the circuit-broken filter finds entries whose returned status still says pending."
ccVersion: "2.1.350"
-->
Return only sessions in this state; omit for sessions in any state. Values match a returned session's `status` field, except POOL_SESSION_STATUS_CIRCUIT_BROKEN: it selects sessions whose runner start was given up on (compare circuit_broken_count from self_hosted_runner_get_pool). Their `status` reads POOL_SESSION_STATUS_PENDING, not PAUSED, and the PENDING filter returns them too.
