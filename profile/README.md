# Ripple

[Ripple](https://ripple.do), the notification service at ripple.do, sends you a notification from anything you run: a script, a server, a CI job, a home device, or an AI agent. One HTTP request, the `ripple` CLI, an email, a webhook URL, or an AI agent over MCP sends a message, and every message lands in one place: Ripple on the web, with notifications in your browser or from Ripple on your phone's Home Screen. It notifies you, not your app's users. Ripple is invite-only for now.

To send a message, set a source's send key in `RIPPLE_KEY` and post to the API:

```bash
curl https://api.ripple.do/v1/send -H "Authorization: Bearer $RIPPLE_KEY" -d "Backup finished"
```

- [Send your first notification](https://ripple.do/docs)
- [Send a message](https://ripple.do/docs/send): plain text, a title, links, Markdown, HTML, JSON, images, an alert level, or a thread
- [Send from your tools](https://ripple.do/docs/tools): cron, GitHub Actions, Home Assistant, n8n, Shortcuts, Claude Code hooks, and webhooks
- [Use the ripple CLI](https://ripple.do/docs/cli), released from [`ripplepush/cli`](https://github.com/ripplepush/cli)
- [Connect an AI agent](https://ripple.do/docs/ai-agents) to Ripple's MCP server at `https://mcp.ripple.do`
- [API reference](https://ripple.do/docs/send-api) and the [OpenAPI description](https://ripple.do/openapi.json)
- [`llms.txt`](https://ripple.do/llms.txt), an index of the docs for coding agents
