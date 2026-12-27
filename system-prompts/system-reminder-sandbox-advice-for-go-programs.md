<!--
name: "System Reminder: Sandbox advice for Go programs"
description: "Suggests a release built with Go 1.27 or later when certificate checks fail."
ccVersion: "2.1.353"
-->
Suggest upgrading: it needs to be built with Go 1.27 or later. That means 1.27+ for the go command itself, and otherwise a release such as gh 2.101, bazelisk 1.30, buildx 0.39 or compose 5.7.1. The site's own certificate can also be at fault. Don't turn off certificate checks. Don't suggest a setting for this.
