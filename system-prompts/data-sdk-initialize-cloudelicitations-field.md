<!--
name: "Data: SDK initialize cloudElicitations field"
description: "Documents how clients opt in to cloud session elicitation requests and present their URLs without opening them on the user's behalf"
ccVersion: "2.1.337"
-->
@internal Asks the client of a cloud-hosted session to pass on the session's elicitation requests. A request's text, server name and URL come from the session. The client passes on only http and https URLs. Show a URL in full, do not offer to open one that hides where it leads (cut off, or with invisible characters or line breaks), and open it only when the person presses to open it. If you cannot show a request, leave it unanswered: an error reply can cancel it for every client. Absent, the client refuses them all, which can also cancel them. Read only on the initialize that opens the session.
