---
name: send-ideas
description: "Send the ideas from this chat to a creator's Content Board, every field mapped and checked."
argument-hint: "[which] [creator] [board]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: which - optional: which ideas, e.g. 1,3,5 (default: the latest batch); creator - optional: the creator; board - optional: instagram, youtube, ads or clips. Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Send content ideas from this conversation to ODYSSEY Workflow's Content Board.
Which ideas: the most recent batch of ideas in this conversation. 
Creator: not given. If not given: use the creator this chat is about (a loaded creator context folder, or the creator discussed); if unclear, ask.
Board: not given - infer it: reels/shorts/TikToks -> instagram, long-form/YouTube videos -> youtube, ads -> ads, clips of a long video -> clips. If unclear, ask.

Steps:
1. If there are no ideas in the conversation to send, say so and stop.
2. Call content_board_info for the creator + board to get its real stage ids, saved format names, funnel options and editors.
3. Map each idea onto the card fields. Only fill a field the idea actually has - never invent one:
   - title: the idea's title / main line (the card heading)
   - topic: the broad subject (the tag)
   - context: the idea itself in full - angle, beats, outline, everything discussed for it (not a one-line summary)
   - format: one of the board's saved format names when it matches; otherwise as written
   - funnel: one of the board's funnel options
   - headline, tosHook (text-on-screen hook), notes, referenceLink, titleVariations (YouTube extra titles)
   - editor: a name from the board's editor list, only if the user assigned one
   - scheduledDate: the posting day as YYYY-MM-DD (Instagram and YouTube boards), only if the user planned one. Send same-day ideas in posting order
   - script: if the idea has a script, send scriptParts [{label, text}] in order plus scriptStructure (structured, educational, storytelling, yap, or the saved structure's name); plain script text only if it has no parts
   - stage: idea, unless the user said otherwise
4. Send ALL ideas in ONE content_board_add_ideas call.
5. Check the result: every card should be verified. If a card has didNotLand fields, fix them with content_board_update_card / content_board_write_script and check again.
   If an idea comes with image files (e.g. a chart pair), attach them to its card: content_board_image_upload_link, upload each file with the curl command it gives, then content_board_add_images with { path, label, order } per image.
6. Reply with a short receipt: how many cards landed on which board and stage, one line per card (title), and any notes about fields that couldn't map (e.g. an editor not on the board).
