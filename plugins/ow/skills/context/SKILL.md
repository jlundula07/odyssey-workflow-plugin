---
name: context
description: "Save a rule for a creator (do this, never do that, write it this way). Every Claude chat for that creator follows it from then on."
argument-hint: "[note]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: note - what to remember, e.g. never use the word hustle. Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Save something the user wants Claude to always remember for a creator into that creator's rules (what to do, what not to do, voice and style, formats and structure, anything else).
What to remember: not given - if the user said it earlier in this chat (e.g. "don't do that again"), use that; otherwise show the rules and ask.

Steps:
1. Creator: if this chat is running inside a creator context folder (a .ow-sync.json in the working directory or a parent), it's that creator - use its "creator" name or "creatorId" from .ow-sync.json in every tool call. Otherwise the creator this chat is about; if unclear, ask (list_creators).
2. Call creator_rules_get.
3. If there is nothing to remember: if no rules exist yet, save the empty layout with creator_rules_save (pass the returned rules text) so the rules file exists. Show the current rules and ask what to add. Stop.
4. Otherwise merge it into the rules: put it under the right heading (Do / Don't / Voice and style / Formats and structure / Other), in the user's own words, tightened but not reinterpreted. If it contradicts an existing rule, replace that rule and say so. If it's already there, don't add a duplicate. Keep every other rule exactly as it is.
5. Save the COMPLETE updated rules with creator_rules_save.
6. Update the local folder if it exists (<Documents>/ODYSSEY Workflow/<Creator> - Creator Context): write the returned claudeMd to CLAUDE.md in that folder - Claude Code reads it at the start of every chat opened there.
   - Safety: if a CLAUDE.md is there but NOT listed under "managed" in .ow-sync.json, it's the user's own file - don't overwrite it; ask.
   - Then edit .ow-sync.json: add "CLAUDE.md" to "managed" if missing and set "syncedAt" to the EXACT current time, taken AFTER writing CLAUDE.md (run: date -u +%Y-%m-%dT%H:%M:%S.000Z - never round it, or the next refresh will think CLAUDE.md was hand-edited). Change nothing else in the folder.
7. Follow the new rule for the rest of this chat. Confirm in one line what was saved and under which heading.
