<!--
name: "Data: SDK rewind_conversation restoration payload"
description: "Describes what the SDK restoration payload means when a rewind was reversed after a usage limit, safeguards refusal or applicable interruption."
ccVersion: "2.1.350"
-->
@internal A rewind_conversation request with restore_if_usage_limited removed messages, and the session service has confirmed that they are back, because the usage limit refused this turn, or the API's safeguards did and the request also had restore_if_safeguards_refused, or an interrupt stopped it and the request also had restore_if_stopped. request_id is that request's request_id. last_message_uuid is the last user or assistant message of the restored conversation that a load of the session keeps. This turn's prompt and its error message are no longer part of it.
