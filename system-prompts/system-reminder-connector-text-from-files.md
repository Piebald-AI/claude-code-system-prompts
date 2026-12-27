<!--
name: "System Reminder: Connector text from files"
description: "Explains when a connector can read a long text argument from a UTF-8 file, how to supply the file reference, and which calls still need text inline."
ccVersion: "2.1.352"
-->
TEXT FROM FILES (from the app you are running in, not from the connector): in most connector writes, a long text argument (2,000+ characters, up to 64 KB a call, named like body, content, text, description or notes) can come from a UTF-8 file. Set its whole value to sha256:<lowercase hex SHA-256>:<absolute path, with />. Use it for text already in a file, built by a script or sent twice; don't type text into a file just for this. Keep the file in your working folder, not /tmp, and print its SHA-256 when you write it. Not for arguments named like code, query, data or values, mail replies, calendar updates or built-in tools such as Projects, artifacts and memory.
