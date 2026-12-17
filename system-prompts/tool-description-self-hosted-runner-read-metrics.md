<!--
name: "Tool Description: Self-hosted runner read metrics"
description: "Describes the tool that reads a local runner's Prometheus gauges."
ccVersion: "2.1.350"
-->
GET http://127.0.0.1:{health_port}/metrics on the local runner and parse the `claude_code_self_hosted_runner_*` Prometheus gauges into {capacity, active_sessions, last_poll_age_seconds, locked_account_email?}, or return {error} alone when another program answers.
