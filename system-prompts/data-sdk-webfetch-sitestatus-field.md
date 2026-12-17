<!--
name: "Data: SDK WebFetch siteStatus field"
description: "Named host-only WebFetch error field for the HTTP status of the original site when the error envelope's code is zero."
ccVersion: "2.1.350"
-->
@internal Where `code` is 0: the 4xx status that the site answered, if it is known. The model does not see this field.
