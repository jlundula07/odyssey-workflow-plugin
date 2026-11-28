---
name: load-creator
description: "Download a creator's full ODYSSEY Workflow context into Documents/ODYSSEY Workflow, then read all of it."
argument-hint: "[creator]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: creator - the creator's name, e.g. Jesse. Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Load a creator's full context from ODYSSEY Workflow into a local folder.
Creator: not given. If not given, ask which creator (list_creators).

Steps:
1. Call creator_context_download for the creator. It returns the folder name, a zip of the text context, and a download link for every original file.
2. Put the files in the local folder (rules below). If the folder already exists with a .ow-sync.json, replace it (this is a refresh).
3. Read "00 INDEX.md", then read EVERY file in the folder in full - every file, every line, no skimming and no summarizing in place of reading. This is the creator's complete context for the rest of the chat.
4. If the folder is too large to hold in this chat, say so plainly with its size (from the index) instead of silently skipping files.
5. Report in 2-3 lines: folder path, number of files, version. Then wait for what the user wants to make.

Local folder rules (ODYSSEY Workflow creator context):
- The folder lives at <Documents>/ODYSSEY Workflow/<folder name from the tool>. Documents is ~/Documents on Mac/Linux and %USERPROFILE%\Documents on Windows. Create "ODYSSEY Workflow" if it doesn't exist.
- Download the zip with curl (curl -sSfL "<zip.url>" -o <temp zip>), extract it into the folder (unzip -oq on Mac/Linux, tar -xf on Windows) and delete the temp zip.
- Then download EVERY original file: curl -sSfL "<url>" -o "<folder>/<saveAs>" (create the Files subfolder first). These are the exact files held on the creator file. Run them in parallel when there are many. Report any that failed.
- Quote every path - names contain spaces.
- SAFETY: only ever delete or replace a folder that contains a .ow-sync.json file (proof ODYSSEY Workflow made it). If the target folder exists WITHOUT that file, do not touch it - tell the user and ask what to do.
- To replace a folder: delete it, recreate it, extract the new zip. Never delete anything outside that one creator context folder.
