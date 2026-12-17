<!--
name: "Data: SDK user message file_attachments field"
description: "Lists the attachment metadata that a remote client can send with a user prompt."
ccVersion: "2.1.350"
-->
@internal Files a remote client attached to this prompt (each {file_uuid, file_name, is_image?, sha256?, file_size?, uploaded_sha256?, from_connector?, uploads_folder_name?, uploads_folder_path?, from_connector_marker?, page_count?, stored_as_text?, position?}; src/bridge/inboundAttachmentSchema.ts reads them). Typed like SDKUserMessageReplay.file_attachments so the two message types stay assignable.
