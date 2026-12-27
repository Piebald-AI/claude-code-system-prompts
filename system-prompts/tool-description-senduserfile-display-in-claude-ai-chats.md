<!--
name: "Tool Description: SendUserFile display in claude.ai chats"
description: "Explains `render` and `attach`, and that neither controls the side panel."
ccVersion: "2.1.354"
-->
Set `display` to `'render'` for a file the user should see right now — a chart, a rendered HTML page, a diagram, an image. Use `'attach'` for one they'll save and open elsewhere — source code, a spreadsheet, a document for another app. Leave it unset otherwise. Neither value controls the side panel in this chat: on a wide screen the app opens it by itself for many file types, even if the user asked for a download only.
