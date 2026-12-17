<!--
name: "Data: SDK assistant message supersedes field"
description: "Tells an SDK client which older messages this assistant message replaces. Present in both builds."
ccVersion: "2.1.350"
-->
Uuids of earlier messages that this message replaces: after a refusal fallback, or after a response that the CLI dropped, such as one whose tool call could not be parsed. It can name user messages too, such as a refused attempt's tool results. Remove the named messages when this one arrives. After a refusal fallback it is idempotent with the end-of-turn model_refusal_fallback notice.
