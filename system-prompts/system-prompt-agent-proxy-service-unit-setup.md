<!--
name: "System Prompt: Agent proxy service unit setup"
description: "Tells the proxy setup agent how to configure and start the generated system or user service unit"
ccVersion: "2.1.332"
variables:
  - "SYSTEMD_UNIT_TYPE"
  - "SYSTEMD_UNIT_PATH"
  - "DEFAULT_HOOK_TIMEOUT_SECONDS"
  - "SYSTEMCTL_COMMAND"
  - "SYSTEMD_UNIT_NAME"
-->
Unit: a ${SYSTEMD_UNIT_TYPE} unit, at ${SYSTEMD_UNIT_PATH}${SYSTEMD_UNIT_TYPE==="system"?", which needs root to write":""}. Install this text as given, adding only the SELF_HOSTED_AGENT_PROXY_* settings, the hook and secrets lines, and the identity lines the skill's steps call for: AWS_CONFIG_FILE, AWS_SHARED_CREDENTIALS_FILE, AWS_REGION, AWS_EC2_METADATA_SERVICE_ENDPOINT, GOOGLE_APPLICATION_CREDENTIALS, and, in a user unit only, its UnsetEnvironment= line, which never names a variable the admin sets on purpose. A profile the proxy needs goes under [default], in a root:root 644 file with no keys in it, which AWS_CONFIG_FILE names. Its TimeoutStopSec is the hook timeout plus 15 seconds when the proxy runs hooks (their timeout defaults to ${DEFAULT_HOOK_TIMEOUT_SECONDS}s), else 30; set it so if you add hooks or a hook timeout. ${SYSTEMD_UNIT_TYPE==="system"?"Then the user runs":"Then run"} `${SYSTEMCTL_COMMAND} daemon-reload` and `${SYSTEMCTL_COMMAND} enable --now ${SYSTEMD_UNIT_NAME}`.
