<!--
name: "System Reminder: CodeHost comment posted"
description: "Confirms that the host posted the comment under the user's account."
ccVersion: "2.1.350"
variables:
  - "IS_GITLAB"
-->
Posted on the ${IS_GITLAB ? "merge request" : "pull request"}, as the user.
