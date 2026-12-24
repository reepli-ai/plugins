# Reepli plugins

Plugins that connect AI assistants to [Reepli](https://reepli.ai), the AI WhatsApp assistant for small businesses.

| Plugin | For | What it does |
| --- | --- | --- |
| [`reepli`](plugins/reepli) | Claude (claude.ai, desktop, Cowork, Claude Code) | The Reepli connector plus three skills: a daily review of what needs you, replying to customers on WhatsApp safely, and updating what your assistant knows. |

A ChatGPT version will live in this repository too, sharing the same skills.

## Install in Claude Code

```
/plugin marketplace add reepli-ai/plugins
/plugin install reepli@reepli
```

In the Claude apps, add Reepli from the connector and plugin directories. Full guide: https://help.reepli.ai/plugins/claude

## What this repository contains

Only plugin files: manifests, skills written in Markdown, and the address of Reepli's MCP server (`https://api.reepli.ai/mcp`). No code runs on your machine and no credentials are stored here; you sign in with your own Reepli account when you first use a tool.

## Support

support@reepli.ai · [Privacy policy](https://www.reepli.ai/legal/privacy/)
