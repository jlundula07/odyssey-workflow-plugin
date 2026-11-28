---
name: create-creator
description: "Create a creator in ODYSSEY Workflow from files or folders on your computer, then set up its local context folder."
argument-hint: "[name] [path]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: name - the new creator's name; path - a file or folder on your computer (you can give more in the chat). Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Create a new creator in ODYSSEY Workflow from the user's own files.
Name: not given - ask.
Files/folders: not given - ask which files or folders to use (they can give several).

Steps:
1. Check list_creators. If a creator with this name already exists, ask whether to add these files to it or create a separate creator.
2. Collect every file in the given files and folders, including subfolders (skip hidden/system files like .DS_Store). Any file type is fine - the originals are stored as-is.
3. Read the files and write the creator profile from what they actually say (never invent): oneLiner, platforms, mission, knownFor, contentPillars, beliefs, edge, enemy, wrongBelief, method, promise, proof, offer, cta. Call create_creator_file with the name and that profile (attach a niche/ICP only if the user names one).
4. Call creator_upload_link with every file (name, bytes, type). Upload each original with its own curl: curl -sS -X PUT "<uploadUrl>" -H "content-type: <type>" -H "x-upsert: false" --data-binary "@<local path>" (run them in parallel when there are many). Then call creator_files_add with the file objects of the uploads that succeeded. Report any that failed.
5. Then set up the local context folder exactly like /ow:load-creator: call creator_context_download, extract the zip and download the originals (rules below).
6. Report: the creator created, how many files uploaded, anything that failed, and the folder path.

Local folder rules (ODYSSEY Workflow creator context):
- The folder lives at <Documents>/ODYSSEY Workflow/<folder name from the tool>. Documents is ~/Documents on Mac/Linux and %USERPROFILE%\Documents on Windows. Create "ODYSSEY Workflow" if it doesn't exist.
- Download the zip with curl (curl -sSfL "<zip.url>" -o <temp zip>), extract it into the folder (unzip -oq on Mac/Linux, tar -xf on Windows) and delete the temp zip.
- Then download EVERY original file: curl -sSfL "<url>" -o "<folder>/<saveAs>" (create the Files subfolder first). These are the exact files held on the creator file. Run them in parallel when there are many. Report any that failed.
- Quote every path - names contain spaces.
- SAFETY: only ever delete or replace a folder that contains a .ow-sync.json file (proof ODYSSEY Workflow made it). If the target folder exists WITHOUT that file, do not touch it - tell the user and ask what to do.
- To replace a folder: delete it, recreate it, extract the new zip. Never delete anything outside that one creator context folder.
