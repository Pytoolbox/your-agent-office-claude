# Your Agent Office: Claude plugin marketplace

This is the Claude plugin marketplace for [Your Agent Office](https://youragentoffice.com). It holds one plugin, **your-agent-office**, which sets up an AI team for your small business inside Claude.

With the plugin, Claude learns about your company and agrees goals with you. Then it builds a team of AI agents around those goals (marketing, sales, operations and admin), does real work as whichever agent you ask, and keeps a task board. When you want the team to work on its own, you can move it to a hosted Agent Office.

## Install in Claude Code

```
/plugin marketplace add Pytoolbox/your-agent-office-claude
/plugin install your-agent-office@your-agent-office
```

Then run `/mcp`, pick `your-agent-office` and sign in. The first time, you can create your Your Agent Office account on the sign-in page. It's free.

## Use it in Claude (web, desktop and mobile)

Add [**Your Agent Office**](https://claude.ai/directory/your-agent-office) from Claude's directory. If it isn't listed for you, go to **Settings → Connectors → Add custom connector** and use the URL:

```
https://app.youragentoffice.com/mcp
```

## What's inside

- [`plugins/your-agent-office`](plugins/your-agent-office) has three parts. Its README has examples.
  - the connector (remote MCP server, OAuth sign-in)
  - the `agent-office` skill, which Claude uses on its own
  - two commands: `set-up-office` and `weekly-plan`

## Support

Write to hello@youragentoffice.com, or open an issue in this repository.
