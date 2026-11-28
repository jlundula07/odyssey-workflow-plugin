---
name: script
description: "Script an idea with one of your scripting structures and save it onto its Content Board card."
argument-hint: "[structure] [card]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: structure - optional: structured, educational, storytelling, yap, or a saved structure's name; card - optional: which idea or card (e.g. newest, or part of its title). Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Write a script for a content idea, using a scripting structure, and save it to the Content Board.
Structure: not given - call list_scripting_structures and ask the user to pick: show the four defaults (Structured, Educational, Storytelling, Yap) and their saved structures, and mention they can describe a new structure.
Idea: not given - use the idea being discussed in this chat, or ask which idea/card.

Steps:
1. Find the idea: from this conversation, or from the board (content_board_read; "newest" = the latest card in the Idea / Ready to Film stages). Know which creator and board it belongs to.
2. If the user describes a new structure instead of picking one, save it with scripting_structure_save, then use it.
3. Use the creator's full context (their local context folder if loaded, otherwise get_creator) for voice, beliefs, proof and audience.
4. Write the script part by part, exactly following the structure's parts in order (a repeating body beat repeats). If the user asks for it word for word, or gives wording, use their wording exactly.
5. Show the script to the user.
6. Save it: if it's a board card, call content_board_write_script with scriptParts [{label, text}] and scriptStructure. If the idea isn't on the board yet, ask whether to send it (then send it with the script via content_board_add_ideas, after content_board_info).
7. Confirm where it was saved.
