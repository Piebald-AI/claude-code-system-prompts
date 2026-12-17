<!--
name: "Data: SDK Rate Limit usageScopes Field"
description: "Named SDK rate-limit data field for use of limits specific to some models."
ccVersion: "2.1.350"
-->
@internal The usage of each limit that some models have to themselves: claimed is the one that the response's request counted toward, if any, and others holds the rest by usage_scope, which is as in usage_scopes[] of GET /api/organizations/{uuid}/usage. Read from the anthropic-ratelimit-unified-usage-scopes header of the response that unifiedWindows is read from. utilization and resets_at are as a window's utilization and resetsAt. at_limit is true when an ordinary chat request would no longer fit under the limit, or it refused this one; status can still read allowed then. On rate_limit_event a held warning can be an earlier response's, and so about a limit among others. The plan has no such limit when claimed is absent and others empty. Absent when that response had no such header, or a malformed one. Claude Code does not age it, so compare resets_at with the clock.
