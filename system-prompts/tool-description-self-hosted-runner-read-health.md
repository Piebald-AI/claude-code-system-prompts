<!--
name: "Tool Description: Self-hosted runner read health"
description: "Describes the local runner health response and the states of a trial runner."
ccVersion: "2.1.350"
-->
GET http://127.0.0.1:{health_port}/healthz on the local runner (2s timeout). Returns the health JSON, or {disabled:true} when health_port is 0, or {unreachable:true,error} when nothing is listening, or {error} alone when another program answers. Where this session started a runner, `trial_runner` gives its state: stopped (the process has ended), free, busy (it has a session), or unknown (it runs, but its health can't be read), and `trial_pid` its pid.
