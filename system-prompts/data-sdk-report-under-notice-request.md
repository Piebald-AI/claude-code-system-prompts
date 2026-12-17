<!--
name: "Data: SDK report_under_notice request"
description: "Describes the limited report an organization can send after showing a notice, including what data isn't sent."
ccVersion: "2.1.350"
-->
@internal For an organization that is denied feedback but may send a report after reading a notice. Sends the typed text with the ids of the session and its replies: no transcript, error log or other session. Answered like submit_feedback. Taken only on stdin, from the app that started the session. An older CLI answers that the subtype is unsupported.
