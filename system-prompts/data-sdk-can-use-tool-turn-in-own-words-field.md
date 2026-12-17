<!--
name: "Data: SDK can_use_tool turn_in_own_words field"
description: "Indicates that the main conversation made the call in a turn started by the user's own words, according to the origin the host reported."
ccVersion: "2.1.350"
-->
@internal Sent with server_policy_ask_only true, for the same hosts and tools as plan_floor_ask_only: the main conversation made the call, no plugin did, and the session user's own words started the turn, by the test that the built-in Artifact tool's asks go by. It rests on the origin that the host declares. It doesn't say that a person typed the words (text_not_typed isn't read), or that nothing else has steered Claude since. Absent otherwise, on any later copy of the request, and from older versions. Read it only beside server_policy_ask_only true on the same frame.
