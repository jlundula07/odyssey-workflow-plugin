---
name: upload-files
description: "Send files you added to a creator's context folder up to ODYSSEY Workflow, so the whole team gets them."
argument-hint: "[creator]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: creator - the creator's name. Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Send files the user added to a creator's local context folder up to the creator file in ODYSSEY Workflow.
Creator: not given. If not given, use the creator this chat is about; if unclear, ask (list_creators).

Steps:
1. Open the creator's context folder (<Documents>/ODYSSEY Workflow/<Creator> - Creator Context). If it doesn't exist, tell the user to run /ow:load-creator first and stop.
2. Find the files the user added (rules below). If there are none, say so and stop.
3. Send them up (rules below).
4. If every upload succeeded, update the folder IN PLACE exactly like /ow:refresh-creator step 3 (the user's files stay where they are; they are recorded as "uploaded" so they are never sent twice or downloaded again).
5. Report: which files were sent up (they now show on the creator file in ODYSSEY Workflow, and teammates get them on /ow:refresh-creator), and any that failed.

Finding files the user added to the folder:
- List every file in the creator's context folder, including subfolders. Ignore .ow-sync.json and hidden/system files (names starting with ".", like .DS_Store).
- The files ODYSSEY Workflow put there are listed under "managed" in .ow-sync.json. If that list is missing (an older folder), treat "00 INDEX.md" and every path listed in it as ODYSSEY Workflow's files.
- Files the user added that were ALREADY sent up are listed under "uploaded" in .ow-sync.json ({ "<local path>": "<file id>" }). Skip them.
- Every other file was added by the user and is new.

Sending them up (each original kept byte-for-byte, any file type):
1. Call creator_upload_link with every added file (name = the file's name, bytes, type).
2. Upload each with its own curl: curl -sS -X PUT "<uploadUrl>" -H "content-type: <type>" -H "x-upsert: false" --data-binary "@<local path>" (in parallel when there are many).
3. Call creator_files_add with the file objects of the uploads that succeeded.
4. Record each successful upload in .ow-sync.json under "uploaded": { "<local path>": "<file id from creator_upload_link>" }, so it is never sent twice.
5. The user's files stay exactly where they are - never move or delete them after uploading. If ANY upload failed, don't update the folder at all and tell the user which failed.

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
