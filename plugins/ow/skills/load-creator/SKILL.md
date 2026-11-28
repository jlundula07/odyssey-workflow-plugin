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
2. Put the files in the local folder, updating it IN PLACE (rules below). If the folder already exists, follow /ow:refresh-creator's steps instead (send up any files the user added first).
3. Read "00 INDEX.md", then read EVERY file in the folder in full - every file, every line, no skimming and no summarizing in place of reading. This is the creator's complete context for the rest of the chat.
4. If the folder is too large to hold in this chat, say so plainly with its size (from the index) instead of silently skipping files.
5. Report in 2-3 lines: folder path, number of files, version. Then wait for what the user wants to make.

Local folder rules (ODYSSEY Workflow creator context). The user may be running Claude Code INSIDE this folder, so it is their workspace - these rules are strict:
- The folder lives at <Documents>/ODYSSEY Workflow/<folder name from the tool>. Documents is ~/Documents on Mac/Linux and %USERPROFILE%\Documents on Windows. Create "ODYSSEY Workflow" and the creator folder only if they don't exist.
- NEVER delete, move or rename the creator folder itself, and never delete any folder inside it. Never use rm -rf / rmdir / Remove-Item -Recurse on anything in it. Never touch anything outside it.
- NEVER delete or overwrite a file the user added (any file not in the "managed" list of .ow-sync.json).
- If the folder exists but has NO .ow-sync.json, or its .ow-sync.json has a different creatorId than this creator, do not write anything into it - tell the user and ask.

How to update the folder IN PLACE (first load and every refresh):
1. Stage outside the folder: make a temp directory, download the zip there (curl -sSfL "<zip.url>" -o "<temp>/ctx.zip") and extract it there (unzip -oq on Mac/Linux, tar -xf on Windows). Download every original into the temp directory too: curl -sSfL "<url>" -o "<temp>/<saveAs>". Skip any original whose id is in the OLD .ow-sync.json "uploaded" map - the user's own file IS the local copy, so don't download a duplicate. If any download fails, stop and change nothing in the folder.
2. Read the OLD .ow-sync.json (if any): its "managed" list and "syncedAt".
3. Edited-file check: for each old managed file that still exists, if it was modified AFTER syncedAt, the user edited it - do not overwrite or delete it. List these and ask the user what to do (keep their version, or take ODYSSEY Workflow's). If CLAUDE.md is one of them, offer to save the user's version for the whole team: put its rules (everything after the intro lines) into creator_rules_save.
4. Copy every staged file into the folder at the same relative path (creating subfolders as needed), overwriting only files that are managed (and not user-edited from step 3) or that don't exist yet. If a non-managed file is already at that path, don't overwrite it - save the incoming file with " (ODYSSEY)" added before its extension and mention it.
5. Remove stale files: delete ONLY files that are in the OLD managed list, are NOT in the new managed list, and were not user-edited. Delete them one by one by exact path. Never delete anything else.
6. Write the new .ow-sync.json last: the staged one, plus the old "uploaded" entries carried over (drop any whose file id is no longer among the originals), with "syncedAt" set to the EXACT current time taken after all files were copied (date -u +%Y-%m-%dT%H:%M:%S.000Z - never rounded), so the next refresh doesn't mistake them for hand edits. Then delete the temp directory (only the temp directory you created).
- Quote every path - names contain spaces.
