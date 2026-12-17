<!--
name: "Data: SDK dictate control request"
description: "Describes the local host request that turns recorded audio into interim and final dictation text."
ccVersion: "2.1.350"
-->
@internal Turns speech that the host recorded into text, with the service and the sign-in of /voice. A reply holds text (finished words), interim (the current guess, shown after text) and done, or a reason why not. The reply to stop holds all the words. A dictation ends after two minutes of audio, or after max_seconds, and is dropped with its words after 15 seconds with no request. Answered only for the program that started the CLI on the same machine, over its stdin; in a public build only for the VS Code extension.
