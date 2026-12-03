<!--
name: "Data: SDK tool result file_refusal field"
description: "Reports a typed reason a file tool refused a call and gives hosts details they can show beside the result"
ccVersion: "2.1.334"
-->
@internal Why Read, Edit, Write, NotebookEdit, Grep or Glob refused the call, for the host to word. matches comes with 'text_repeated': how often the file holds the text to replace. bytes comes with 'too_large': the file's size. suggestion can come with 'file_not_found', 'folder_not_found' and 'path_not_found': the name or path that the text offers in place of the missing one. These three are absent where the text points to another machine. The tool_result's text can say more than this. It is stored with the message, so history, a resumed session and getSessionMessages carry it too, and a subagent's messages do. It is absent for other failures, where a hook changed the input of a call that was refused before it ran, where a plugin or a managed hook rewrote the result, for a call that ran in a cloud container, on another machine or inside a script, and from older builds. A host reads a reason that it does not know as absent.
