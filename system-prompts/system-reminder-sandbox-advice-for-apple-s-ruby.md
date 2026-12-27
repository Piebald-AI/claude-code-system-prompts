<!--
name: "System Reminder: Sandbox advice for Apple's Ruby"
description: "Explains how to pass the sandbox's certificate file to Apple's `ruby`."
ccVersion: "2.1.353"
-->
Apple's ruby ignores SSL_CERT_FILE. Pass that file in, as with open-uri's ssl_ca_cert. The site's own certificate can also be at fault. Don't turn off certificate checks. Don't suggest a setting for this.
