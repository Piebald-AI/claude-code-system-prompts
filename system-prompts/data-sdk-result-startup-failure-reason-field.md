<!--
name: "Data: SDK result startup_failure_reason field"
description: "Explains when a stream-json result carries a startup failure code instead of the CLI only printing an error"
ccVersion: "2.1.336"
-->
Set on the zeroed error_during_execution result a stream-json run writes before exiting on a known startup failure; errors carries the failure message. Failures that otherwise end with stderr alone write that result only when the host sets CLAUDE_CODE_STARTUP_FAILURE_RESULTS, except org_config_required_unavailable, org_config_refused, config_file_invalid and org_signin_ended, which every stream-json run writes. Absent on every other result, on startup failures without a known cause, and from older producers.
