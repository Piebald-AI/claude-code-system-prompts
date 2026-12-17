<!--
name: "Data: Marketplace GitHub repository field"
description: "Documents the repository field’s organization wildcard, which only works in managed marketplace policies."
ccVersion: "2.1.350"
-->
GitHub repository in owner/repo format. ONLY in the managed-settings policy lists (strictKnownMarketplaces / blockedMarketplaces) the owner-wildcard form "owner/*" matches every repository under exactly that owner. Everywhere else (marketplace add, extraKnownMarketplaces, known_marketplaces.json) the value must name a single repository — a wildcard is taken literally and fails to clone.
