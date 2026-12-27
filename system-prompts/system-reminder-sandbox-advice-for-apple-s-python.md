<!--
name: "System Reminder: Sandbox advice for Apple's Python"
description: "Explains how to pass the sandbox's certificate file to Apple's `python3`."
ccVersion: "2.1.353"
-->
Apple's python3 ignores SSL_CERT_FILE. Use requests, or pass that file as cafile to ssl.create_default_context. The site's own certificate can also be at fault. Don't turn off certificate checks. Don't suggest a setting for this.
