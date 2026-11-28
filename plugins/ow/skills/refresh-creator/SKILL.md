---
name: refresh-creator
description: "Re-sync a creator's local context folder after their creator file changed in ODYSSEY Workflow."
argument-hint: "[creator]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: creator - the creator's name. Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Refresh a creator's local context folder from ODYSSEY Workflow.
Creator: not given. If not given, ask which creator (list_creators).

Steps:
1. Note the file list (and .ow-sync.json version) currently in the creator's folder, if it exists.
2. Call creator_context_download. Replace the folder completely with the new zip (rules below) - this removes files deleted in ODYSSEY Workflow and adds new ones.
3. Compare old vs new file lists and report what was added, removed and changed (version), in a few lines.
4. Read every new or changed file in full so your context is current.

Local folder rules (ODYSSEY Workflow creator context):
- The folder lives at <Documents>/ODYSSEY Workflow/<folder name from the tool>. Documents is ~/Documents on Mac/Linux and %USERPROFILE%\Documents on Windows. Create "ODYSSEY Workflow" if it doesn't exist.
- Download the zip with curl (curl -sSfL "<zip.url>" -o <temp zip>), extract it into the folder (unzip -oq on Mac/Linux, tar -xf on Windows) and delete the temp zip.
- Then download EVERY original file: curl -sSfL "<url>" -o "<folder>/<saveAs>" (create the Files subfolder first). These are the exact files held on the creator file. Run them in parallel when there are many. Report any that failed.
- Quote every path - names contain spaces.
- SAFETY: only ever delete or replace a folder that contains a .ow-sync.json file (proof ODYSSEY Workflow made it). If the target folder exists WITHOUT that file, do not touch it - tell the user and ask what to do.
- To replace a folder: delete it, recreate it, extract the new zip. Never delete anything outside that one creator context folder.
