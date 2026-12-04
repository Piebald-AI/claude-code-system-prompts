<!--
name: "System Reminder: Project document rewrite refusal after possible file rollback (reread required)"
description: "Tells Claude to reread the whole project document and rebuild a possibly stale local file before retrying the write"
ccVersion: "2.1.337"
-->
Write refused; nothing in the project was changed. A doc is already at this path. Your last read or write of it in this conversation used a file, and this session's files may have been reset or rolled back since then (a new container, machine or checkout, or an older disk). So this tool cannot tell whether the file at local_path has the doc's current text with your change, or a copy that lacks part of it. Call project_read on this path. If it shows the text, or saves the whole doc to a file, make your change from that text, write the file again, and repeat this project_write. If it says that only part of the doc was saved or shown, do not repeat this write: tell the user that this doc could not be rewritten from here. Do not delete the doc to write it afresh: a delete cannot be undone here.
