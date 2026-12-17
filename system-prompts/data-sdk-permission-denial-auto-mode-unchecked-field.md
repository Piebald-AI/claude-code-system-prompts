<!--
name: "Data: SDK permission denial auto_mode_unchecked field"
description: "Defines why a permission denial didn't get an auto-mode verdict and when this field disappears."
ccVersion: "2.1.350"
-->
Set when the call was refused without auto mode's safety check. It was not judged unsafe. 'no_check_in_session': the safety check does not run for this session. 'no_verdict': the check gave no verdict on this call, as in an outage. 'nobody_to_ask': outside auto mode the call needed a person's approval in place of the check, and nobody could be asked. Absent once a retry has run or been judged. New values are additive.
