<!--
name: "Data: SDK context usage coldResumeQuota field"
description: "Describes the host's estimate of the limit used by resending context after the cache expires."
ccVersion: "2.1.353"
-->
@internal How fast re-sending this session's context, once its prompt cache has expired, uses the account's 5-hour usage limit on `model`: the price behind the terminal's "Resume this conversation?" dialog, for a host UI that counts the tokens and decides when to speak itself (docs/desktop-host-contract.md D93). Absent when the price is not known: no subscription plan, no rate served for the model or plan, or prompt caching off. Absent too while a finished summary is held, idle compaction's or a background one, that the next turn would send in place of the context once the cache has expired, and while auto-compact or idleCompaction is turned off or settings set precomputeCompactionEnabled to false, and where a summary would free little. Present only where the CLI answers on its own stdio and no server stores or forwards the reply.
