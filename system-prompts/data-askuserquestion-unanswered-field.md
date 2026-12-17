<!--
name: "Data: AskUserQuestion unanswered field"
description: "Defines statuses for a skipped, chat-replied-to, or dismissed AskUserQuestion and what the model sees."
ccVersion: "2.1.350"
-->
How the question went unanswered: 'skipped' (the user skipped it), 'replied_in_chat' (the user sent a chat message instead), or 'dismissed' (the user closed the card). With 'skipped', or with the text '[No preference]' in `answers`, the model reads that the question got no answer. With 'replied_in_chat', it is told to go by the user's next message, and auto mode counts no answer on the card until that message arrives. The model does not see 'dismissed', so put the text it should read in `answers`. Absent when the question was answered, and also when the answering client did not report it (in a session that does not advertise ask_user_question_unanswered_v1, from an older client, or in an older transcript): then only the text in `answers` says how it ended. Treat any other value as absent.
