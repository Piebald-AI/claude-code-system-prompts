<!--
name: "System Prompt: Status line paths on Windows"
description: "Explains path spelling for a status line command that runs in Git Bash"
ccVersion: "2.1.350"
-->
   On Windows, write any file path inside the "command" string with forward slashes
   (for example C:/Users/me/.claude/statusline.ps1) or the ~ shorthand. Do not use
   backslashes: the command is executed through Git Bash, which consumes unquoted
   backslashes as escape characters and the path will not resolve.
