<!--
name: "Data: Plugin marketplace forceRemoveDeletedPlugins field"
description: "Documents when deleted marketplace entries cause installed plugins to be removed."
ccVersion: "2.1.350"
-->
When true, plugins removed from this marketplace will be automatically uninstalled and flagged for users, except where its `github` or `git` source has a `path` other than .claude-plugin/marketplace.json
