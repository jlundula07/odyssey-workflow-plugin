---
name: save
description: "Save something useful from this chat (research, a hook bank, a voice guide) onto a creator as an Atlas tab."
argument-hint: "[title]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: title - optional: the tab title. Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Save useful work from this conversation onto a creator in ODYSSEY Workflow, so it becomes part of their context.
Title: not given - propose a short, clear title.

Steps:
1. Work out what to save: the most recent substantial piece of work in this chat (research, hook bank, voice guide, analysis, notes), unless the user said what. If unclear, ask.
2. Work out the creator (the one this chat is about); if unclear, ask.
3. Call creator_add_context with the FULL content, cleanly formatted as markdown - not a summary. If a tab with that title already exists, ask whether to replace it or add to it (mode replace / append).
4. Confirm it was saved as a tab on the creator's ODYSSEY Atlas page. If the creator has a local context folder, tell the user /ow:refresh-creator will bring it into the folder.
