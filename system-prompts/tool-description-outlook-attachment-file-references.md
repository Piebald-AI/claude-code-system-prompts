<!--
name: "Tool Description: Outlook attachment file references"
description: "Tells the model how to attach a local file with Outlook's contentBase64 argument."
ccVersion: "2.1.350"
-->
FILE REFERENCES: to attach a file you can read here, don't type its base64; set contentBase64 to a file reference, sha256:<64 lowercase hex>:<its absolute path, with / between folders>. The app fills in the file's content when the call runs. A file sent this way can be up to 10 MB (about 7 MB in some cloud sessions).
