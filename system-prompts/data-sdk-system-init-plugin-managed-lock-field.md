<!--
name: "Data: SDK System Init Plugin managed_lock Field"
description: "Nested plugin row field on system init, with the field spelling from the schema; not a peer of the top-level model or capability fields."
ccVersion: "2.1.350"
-->
Present only when a managed-settings `enabledPlugins` entry dropped this --plugin-dir, SDK `plugins`, skills-directory or synced copy: the two halves of that entry, `name` and `marketplace`, and its value. `plugin_enabled` true: the entry turns that plugin on, and Claude Code does not accept this copy as that plugin. `plugin_enabled` false: the entry turns it off, and no directory copy of the name may load. Neither stops an install of the same name from another marketplace, which can load beside this row. `name` and `marketplace` are byte-exact, like `plugin`: control and bidi characters are not removed and the length is not bounded, so clean and bound them before showing them. `name` is as the entry spells it, which can differ from the copy (case, Unicode form, an earlier name of a built-in, a plugin whose manifest gives it another name). `marketplace` is absent where the entry names no marketplace that an install could come from.
