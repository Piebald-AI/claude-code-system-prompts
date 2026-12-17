<!--
name: "Data: Marketplace Source pathPattern Field"
description: "The marketplace source object variant's pathPattern field for policy lists, not the file path of a source checkout."
ccVersion: "2.1.350"
-->
Regex pattern matched against the .path field of file and directory sources. Use in strictKnownMarketplaces to allow filesystem-based marketplaces alongside hostPattern restrictions for network sources. Use ".*" to allow all filesystem paths, or a narrower pattern (e.g., "^/opt/approved/") to restrict to specific directories. In strictKnownMarketplaces, a path with a .. segment or a folder named ~ never matches, so use an exact entry for such a path. In blockedMarketplaces, it is also tried against the path with ~/ expanded and dot segments resolved, and a relative path as read from the launch folder and the project config root.
