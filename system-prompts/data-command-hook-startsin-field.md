<!--
name: "Data: Command hook startsIn field"
description: "Named command-hook setting controlling where hooks start when a host uses another folder for a checkout's configuration."
ccVersion: "2.1.350"
-->
@internal Where this hook starts when a folder stands in for the checkout's configuration (a session that a host starts on a commit nobody reviewed). 'checkout': in the session's folder, so what it leads to there, such as an install script, is that commit's; the author accepts that. CLAUDE_PROJECT_DIR stays the folder that stands in. Omit for the default: in the folder that stands in. Has no effect in any other session.
