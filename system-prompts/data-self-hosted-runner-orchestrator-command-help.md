<!--
name: "Data: Self-hosted runner orchestrator command help"
description: "Documents self-hosted runner orchestrator connection, hook, SCM connector, runtime, health, and debug command-line options"
ccVersion: "2.1.350"
-->
Usage: claude self-hosted-runner orchestrator [options]

Polls the spawn-hints queue (server returns immediately) and runs \${hooks-dir}/spawn-runner once per
hint. The hook must submit work asynchronously (kubectl create job, EC2
RunInstances, ...) and exit within --hook-timeout. Exit-code contract (session
spawns): 0 = success (no-op); 1 = retryable failure (backoff); >=2 = non-retryable
(circuit-break); stderr tail is forwarded as the nack error. The last stderr line that
starts with "user-message: " is also sent, for the session's user. Standby (--min-idle)
spawns: any non-zero exit is logged locally and re-requested after the lease.

Connection:
  --api-url <url>             API base URL (default: https://api.anthropic.com)
  --environment-secret-file <path>
                              Path to environment secret file (or set SELF_HOSTED_RUNNER_ENVIRONMENT_SECRET).
                              Read again at each poll: a new secret of the same environment needs no restart.
                              (--pool-secret-file / SELF_HOSTED_RUNNER_POOL_SECRET are deprecated aliases.)

Hook:
  --hooks-dir <path>          Directory containing the spawn-runner hook (REQUIRED).
                              [env: SELF_HOSTED_RUNNER_HOOKS_DIR]
  --hook-concurrency <n>      Max spawn-runner hooks running in parallel (default: 4).
                              Also caps how many hints are claimed per poll.
  --hook-timeout <sec>        SIGTERM the hook after <sec> seconds (default: 60).
  --hook-label <label>=<values>
                              Hand this entry of a session's metadata to the hook as
                              CLAUDE_RUNNER_META_<LABEL>. <values>: words (size=small,large) or a
                              range of whole numbers (cpus=1..64). For a session with another value
                              the hook does not run. Repeatable, once for each label; --min-idle
                              must be 0.
  --expected-spawn-seconds <n>  p99 boot time for runners this orchestrator spawns
                              (default: 120). Sent on every Poll as the
                              server-side lease; if the runner doesn't register before then, the
                              session is re-hinted with a fresh jti. HA replicas MUST use the same value.
  --min-idle <n>              Keep at least <n> idle slots free (free capacity across runners, not
                              runner count; default: 0, disabled). The server mints standby
                              work_orders (no session binding) for the gap on every Poll.

SCM connector (optional — standing tunnel so Anthropic-hosted pre-session flows can
reach a GHES host that is only routable from inside your network):
  --scm-connector-host <h[:p]>   GHES hostname to forward to (port defaults to 443).
                                 Setting this enables the connector.
  --scm-connector-id <n>         ghe_configurations.id for this org (REQUIRED with --scm-connector-host).
  --scm-connector-provider <s>   Provider slug (default: ghe).
  --scm-connector-ca-file <path> Extra CA bundle (PEM) for TLS to the GHES host.
  --scm-connector-host-rewrite <from>=<to_host:to_port>
                                 e2e only — redirect the TCP connect while keeping
                                 Host/SNI as --scm-connector-host.

Runtime:
  --shutdown-drain-sec <n>    On SIGTERM, stop polling but give the poll in flight and the running hooks
                              up to <n> seconds to end before they are stopped. SIGINT, or a second
                              SIGTERM, stops them at once; a signal after that exits at once, without
                              waiting for them. Set <n> to at least --hook-timeout + 10, and the process
                              manager's kill delay to at least <n> + 15. Default: 0. SIGTERM or SIGINT
                              then stops the running hooks at once and waits up to 3 s for the poll
                              in flight; sessions in its answer go back to the server without their
                              hooks being run. A second signal exits at once. Allow at least 10 s
                              before a kill.
  --health-port <port>        Port for /healthz HTTP listener (default: 8080). 0 disables.
                              ALWAYS returns 200 (liveness). Body carries connected/last_*/queue_counts/warm_hints_dispatched
                              for readiness/alerting. /readyz on the same port: 200 while connected, else 503.
                              [env: SELF_HOSTED_RUNNER_HEALTH_PORT]
  --health-host 127.0.0.1     Serve /healthz, /readyz and /metrics, which ask for no password, on 127.0.0.1
                              only. Whatever shares this host's (or pod's) loopback interface can
                              still read them. No other value is accepted. Default: every network
                              interface, as probes and Prometheus over the network need.
  --log-level <level>         Log level: info or debug (default: info)
  --agent-proxy-url <url>     Agent proxy for the runners the spawn-runner hook starts. Passed to the
                              hook as SELF_HOSTED_RUNNER_AGENT_PROXY_URL (the hook must pass it on to
                              each runner, as it would the variable); checked here as the runners
                              check it. The flag wins over the variable when both are set.
                              [env: SELF_HOSTED_RUNNER_AGENT_PROXY_URL]
  --no-agent-proxy-session-tokens
                              The runners' option of that name, passed to the hook the same way.
                              [env: SELF_HOSTED_RUNNER_NO_AGENT_PROXY_SESSION_TOKENS=1]

Debug:
  --debug-dir <path>          DEV ONLY — writes each work order's claims and hook stderr, without the
                              email, to <dir>/<jti>.{json,stderr}. Deleted after about 5m while the
                              orchestrator runs. At exit it deletes .json and keeps .stderr.
                              [env: SELF_HOSTED_RUNNER_DEBUG_DIR]

  --help, -h                  Show this help message
