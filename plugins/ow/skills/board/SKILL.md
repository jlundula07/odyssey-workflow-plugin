---
name: board
description: "Quick status of a creator's Content Board: what's in each stage, what's stuck, what's scheduled."
argument-hint: "[creator]"
disable-model-invocation: true
---
Use the ODYSSEY Workflow MCP tools (the MCP server named `ow`). If they are not available, tell the user to connect ODYSSEY Workflow from its MCP page (Copy command) and stop.

Arguments the user typed: $ARGUMENTS
(In order: creator - the creator's name. Names can contain spaces - match them sensibly. Use what the user typed FIRST. The steps below were written for the case where nothing was typed - their "not given" lines are only the fallback for inputs the user left out.)

Give a quick status of a creator's Content Board in ODYSSEY Workflow.
Creator: not given. If not given, use the creator this chat is about, or ask.

Steps:
1. Call content_board_read with platform "all".
2. For each board that has cards: the count per stage (skip empty stages).
3. Flag what needs attention: the oldest cards sitting in in-progress stages (by createdAt), cards in Ready to Film without a script, cards in Revisions.
4. If the creator has linked accounts, call atlas_scheduled_posts and list what's scheduled in the next 7 days.
5. Keep it short and scannable - a few lines per board.
