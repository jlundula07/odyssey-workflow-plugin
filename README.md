# ODYSSEY Workflow for Claude Code

The `/ow` commands for ODYSSEY Workflow.

1. In ODYSSEY Workflow, open **MCP** and click **Copy command**. Paste it into your terminal.
2. Install the commands:

```bash
claude plugin marketplace add jlundula07/odyssey-workflow-plugin
claude plugin install ow@odyssey-workflow --scope user
```

3. Start a new Claude Code chat and type `/ow:`.

To update later:

```bash
claude plugin marketplace update odyssey-workflow
claude plugin update ow@odyssey-workflow
```

| Command | What it does |
|---|---|
| `/ow:load-creator <name>` | Downloads a creator's full context into Documents/ODYSSEY Workflow |
| `/ow:refresh-creator <name>` | Updates that folder after the creator file changes |
| `/ow:upload-files <name>` | Sends files you added to a creator's folder up to ODYSSEY Workflow |
| `/ow:create-creator <name> <folder>` | Creates a creator from files on your computer |
| `/ow:send-ideas` | Sends the ideas from your chat to the Content Board |
| `/ow:script <structure>` | Scripts an idea and saves it to its card |
| `/ow:context <what to remember>` | Saves a rule for the creator; every chat in their folder follows it |
| `/ow:save` | Saves chat work onto a creator as an Atlas tab |
| `/ow:board <name>` | Quick Content Board status |
