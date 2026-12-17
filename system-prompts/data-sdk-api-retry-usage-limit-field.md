<!--
name: "Data: SDK api_retry usage_limit field"
description: "Documents rate-limit metadata sent while an API retry waits for account usage to reset."
ccVersion: "2.1.350"
-->
Present only while the retry waits for the account's usage limit to reset. rate_limit_type is which limit, with the values of SDKRateLimitInfo's rateLimitType (new values may appear). It's absent when the API didn't name one. resets_at is when the limit resets, in unix seconds. One wait lasts at most six hours, so a retry can come before resets_at and be refused again.
