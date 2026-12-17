<!--
name: "System Reminder: Malformed inline text file reference"
description: "Explains the allowed file-reference format and how to send literal text beginning with sha256 instead."
ccVersion: "2.1.350"
-->
A file reference in this call is not valid, so nothing was sent. Write it as sha256:<64 lowercase hex digits>:<absolute path>, with / between folders, also on Windows (C:/Users/...). No folder or file name in the path may be empty, be made only of dots and spaces (such as . or ..), or contain ':'. The path may not end in '/', contain backslashes, escapes like %20, or unusual characters, be over 1,024 bytes, or have more than 32 parts. Fix it, or write the text out in the call. To send a value that starts with sha256: as text, put a word before it.
