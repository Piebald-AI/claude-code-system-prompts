<!--
name: "System Prompt: Self-hosted runner with an existing environment key"
description: "Tells the setup agent the key is already saved and how to verify a new runner when the environment may already have runners"
ccVersion: "2.1.332"
variables:
  - "ENVIRONMENT_KEY_PATH"
  - "ENVIRONMENT_ID"
-->
1. **The environment exists.** Before this session, the operator pasted its key into setup, which saved the key in `${ENVIRONMENT_KEY_PATH}`, which you cannot read and do not need to. Its **Environment ID** is `${ENVIRONMENT_ID}`. If the browser still shows the key, have them check the box that says it is saved and click **Finish** (**Done** for a newly issued key). It may be an environment that others use. If step 2 finds runners, tell the operator; then look for the count of runners to rise or fall by one, don't wait for an empty queue, and say that another runner may take their session.
