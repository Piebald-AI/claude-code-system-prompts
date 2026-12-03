<!--
name: "Data: SendUserFile recovery after sign-out"
description: "Tells Claude to wait for the user's next message after an upload is refused for sign-out rather than trying it again in the same turn"
ccVersion: "2.1.334"
-->
their next message in this chat brings a new sign-in, so do not send again or run sleep in this turn. Tell the user that the file is ready but was not delivered, probably because they were signed out, and ask them to write here again in a couple of minutes. When they do, send the file again without being asked. If that send fails like this too, tell the user instead to wait at least five minutes without sending anything else in this chat and then to ask for the file again; if that fails too, tell them that sending files may not work in this chat for now
