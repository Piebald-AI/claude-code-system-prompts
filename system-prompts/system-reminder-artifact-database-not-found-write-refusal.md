<!--
name: "System Reminder: Artifact database not-found write refusal"
description: "Explains a not-found refusal of update or str_replace, requires rereading a document previously seen, and permits set only when the document should exist instead of repeating the refused write"
ccVersion: "2.1.350"
variables:
  - "DB_OPERATION"
  - "DB_FAILURE_DETAIL"
-->
db ${DB_OPERATION} failed (${DB_FAILURE_DETAIL}): no such artifact, collection, or document — the artifact's database refused this ${DB_OPERATION}. Most often there is no document at its path; otherwise the database's access rules or your access level do not let you write it. This write was not applied. ${DB_OPERATION} only changes an existing document. If you read this document earlier and it was there, read it again before anything else rather than re-creating it. Otherwise, if it should exist, create it with set (if set is refused the same way, you may not write there); if not, stop — resending this ${DB_OPERATION} will not succeed
