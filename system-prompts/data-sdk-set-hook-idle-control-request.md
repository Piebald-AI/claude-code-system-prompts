<!--
name: "Data: SDK set_hook_idle control request"
description: "Describes how a host temporarily suppresses matching callbacks and when they resume."
ccVersion: "2.1.350"
-->
@internal Says that the host's hook callbacks on `event` whose matcher is `matcher` have nothing to say (true), or may have again (false). While true they are not called. It reaches only callbacks that the host registered over the stdin it owns, and none whose onFailure is block. The turn's end, the next user message and a repeated initialize that carries hooks end it. Acknowledged with an empty success, whether or not a callback matched; an older CLI answers an error.
