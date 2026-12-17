<!--
name: "Data: SDK Tool Result input_invalid Field"
description: "The nested result field reporting a call that didn't run because its input was invalid."
ccVersion: "2.1.350"
-->
@internal The call did not run because its input was no JSON, or a parameter was missing, unknown, of another type, or outside its list or range, and the tool_result's text says only that. It is stored and sent as file_refusal is. It is absent where a check of the tool's own refused a value, where the text says that the tool was not loaded or has advice of the tool's own, where a hook changed the input, where a plugin ran the call more than once or rewrote the result, and from older builds.
