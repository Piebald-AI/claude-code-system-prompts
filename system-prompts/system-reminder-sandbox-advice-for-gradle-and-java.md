<!--
name: "System Reminder: Sandbox advice for Gradle and Java"
description: "Explains how Gradle can use the proxy without leaving a shared daemon behind."
ccVersion: "2.1.354"
-->
For a host that the proxy doesn't inspect, Gradle works with -Dhttps.proxyHost=127.0.0.1 and with proxyPort, proxyUser and proxyPassword taken from $HTTPS_PROXY. Maven and plain Java don't. Unless $JAVA_TOOL_OPTIONS sets org.gradle.daemon.registry.base, give Gradle --no-daemon: a shared daemon started in the sandbox breaks the user's own builds until `gradle --stop`. Don't suggest a setting for this.
