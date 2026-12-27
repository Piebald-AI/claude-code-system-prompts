<!--
name: "Tool Description: AntCliSetup"
description: "Installs the `ant` CLI and signs the computer in to the Claude API after asking the user."
ccVersion: "2.1.353"
-->
Installs the ant CLI if it's missing and signs this computer in to the Claude API, so ant and the Anthropic SDKs work with no API key. Call it before you run ant, and once you've written code that calls the Claude API, instead of installing ant, naming `ant auth login` or asking for a key, even where a skill gives those steps. It asks the user first, and does nothing if they're already set up.
