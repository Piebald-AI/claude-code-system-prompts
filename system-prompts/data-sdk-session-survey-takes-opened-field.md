<!--
name: "Data: SDK session survey takes_opened field"
description: "Describes how a host can report when it chose to open the survey separately from when the survey appeared."
ccVersion: "2.1.350"
-->
Whether this CLI accepts an 'opened' survey event. The host sends it when it decides to show the survey; the CLI starts the cross-surface cooldown (lastShownTime) from it and logs nothing. The host then sends 'appeared', with opened_sent: true, once the survey is on screen. Absent means no: the host sends 'appeared' when it decides, and the CLI starts the cooldown from that.
