<!--
name: "Tool Description: Artifact supporting files and publish limits"
description: "Explains how supporting files are published, updated and counted, including when a type has different limits."
ccVersion: "2.1.350"
variables:
  - "MAX_PAGE_AND_FILE_MB"
  - "MAX_FILES_PER_PUBLISH"
  - "MAX_MB_PER_PUBLISH"
  - "MAX_FILES_PER_VERSION"
  - "MAX_MB_PER_VERSION"
  - "ARTIFACT_TYPE_CATALOG_ON"
-->
**Supporting files**: a multi-file artifact (separate stylesheets, scripts, data, images, or further HTML pages) publishes its other files through `files`, which maps each published path to a source file. The published path is what the HTML references, relative and with no leading slash. Only the page itself is wrapped in a document skeleton at publish time: an HTML file in `files` is another page served without one, so Claude starts each with its own `<!doctype html>`, charset and viewport metas and base styles, or, without the doctype, it renders in quirks mode with browser defaults. On an update, files Claude passes are added or replaced, files it leaves out are kept, and `null` removes one. Limits: ${MAX_PAGE_AND_FILE_MB}MB for the page and each file, and standard web media types only; one publish sends at most ${MAX_FILES_PER_PUBLISH} files and ${MAX_MB_PER_PUBLISH}MB, while a version may hold up to ${MAX_FILES_PER_VERSION} files and ${MAX_MB_PER_VERSION}MB in all, so a larger set goes up over several publishes to the same `url` (each later publish adds to the files already there).${ARTIFACT_TYPE_CATALOG_ON?` Some Artifact types, such as Design System, hold more, so for an artifact made from a type Claude reads the type's instructions before quoting these totals or telling the person to remove files.` : ""}
