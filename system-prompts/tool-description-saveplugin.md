<!--
name: "Tool Description: SavePlugin"
description: "Saves or updates a plugin or mod in the user's Claude.ai account without sharing it with their team or organization."
ccVersion: "2.1.350"
-->
Use this when the person asks to save a plugin or a mod to their own account on claude.ai, or to update the copy they keep there ("save this to my account", "update my plugin on claude.ai"). It shares nothing: nothing goes to their team or organization. Pass the plugin's folder: the one that holds `.claude-plugin/plugin.json`, or, for a mod that has no manifest yet, the folder that holds its `hooks/`. A mod written in this session is in a folder of its own under the session's mods folder.

The tool lists the plugin's own files (what `.gitignore` names, secrets, links, `.git` and installed packages stay on the machine), shows the person the folder, the count and size and the files by name (past twenty, the rest counted), and asks them once. Nothing is sent before their yes, in any permission mode; where nobody can be asked, the tool refuses. For a folder with no manifest it writes one first (a name from the folder, version 0.1.0, your `description`), shown in full in the same question.

On their yes the plugin is uploaded to My Uploads on their claude.ai account. It takes the place of the plugin of the same name there, if any, as the question says. The result says whether it is turned on for their account. Whether claude.ai scans the plugin depends on the organization, so say of a scan only what the result says. When the result says the upload is not the plugin's current version, or that the plugin can only be uploaded on claude.ai, pass that on and do not call again: saving again from here would end the same way. When it says claude.ai turned the request away for too many requests, pass that on with the wait it gives, and call again, for this plugin or another, only once that wait is over.

It saves under the organization the session is signed in to on claude.ai. Pass the result's lines on to the person as they are: they say where the plugin stands.
