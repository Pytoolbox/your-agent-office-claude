# Your Agent Office for Claude

Set up an AI team for your small business in Claude. Tell Claude about your company or share your website. Claude suggests goals, and once you agree, it builds a team of up to 8 AI agents around them, such as a social media manager, a sales manager, a bookkeeper or a credit controller. Then ask any agent for real work: social posts, outreach emails, follow-ups on quotes, review replies, invoice reminders or a weekly plan. Claude does that work as the agent, from the agent's brief, and keeps track of it on your office's task board. Your office keeps your company profile, goals and key facts between conversations, so you don't have to explain your business again.

It's free with a Your Agent Office account. You create the account the first time you connect.

## What you can do

| Ask Claude | What happens |
|---|---|
| "Set up my agent office for greenleafplants.com" | Reads the site (or asks you), suggests goals, builds the team once you agree |
| "Have our social media manager draft three Instagram posts for our new arrivals" | Gets that agent's brief (company facts, goals, how to do posts well) and writes the drafts |
| "Have our sales manager write follow-ups to the quotes we sent last week" | Gets that agent's brief and drafts one follow-up for each quote you list |
| "Plan this week around our goals" | Proposes 1 to 3 tasks per goal, each with an agent, and adds them to the board |
| "Add our delivery rules to the key facts: free over AED 300, Dubai only" | Every agent's brief carries them from then on |
| "We need someone to chase unpaid invoices" | Adds a Credit Controller to the team |
| "What's open on the board?" | Lists tasks with their agents, due dates and latest notes |

Everything the agents produce is a draft. Nothing is sent, posted, booked or paid for unless you do it or clearly say yes.

## Install

**Claude Code**

```
/plugin marketplace add Pytoolbox/your-agent-office-claude
/plugin install your-agent-office@your-agent-office
```

Then run `/mcp`, pick `your-agent-office` and sign in. To get started, try `/your-agent-office:set-up-office yourcompany.com`.

**Claude (web, desktop and mobile):** add [Your Agent Office](https://claude.ai/directory/your-agent-office) from Claude's directory. If it isn't listed for you, add it yourself: go to **Settings → Connectors → Add custom connector**, use the URL `https://app.youragentoffice.com/mcp`, then **Connect** and sign in.

## What's included

- **Connector** (`https://app.youragentoffice.com/mcp`). It has 10 tools:
  - building the office: `build_office`, `get_office`, `update_office`
  - the team: `add_agent`, `remove_agent`, `get_agent_brief`
  - the task board: `list_tasks`, `add_task`, `update_task`
  - the hosted office: `full_office` (plans, and the status of a hosted office you already run)
- **Skills:**
  - `agent-office`: how to run the office well
  - `set-up-office`: guided setup
  - `weekly-plan`: turns the goals into this week's tasks

## The office in Claude and the hosted office

In Claude, the team works when you ask it to, during the conversation. A hosted Agent Office is a paid plan on youragentoffice.com where the same team works on its own: each agent's regular duties run on a schedule, and every agent has a desk in a live 3D office.

Ask Claude about the full office, or use the `full_office` tool, to see the plans. Its link opens setup on youragentoffice.com, already filled in from the office you built in Claude. Setup and payment happen there, never in Claude. If you already run a hosted office, `full_office` shows its status and a link to open it; you give it work in the office itself.

If you own a hosted office, or were added to help manage one, you don't need to build another: Claude works with that office's team, from their briefs. Its company details, goals and team are changed in the hosted office. The task board and key facts Claude keeps for it are shared with its owner and managers, and don't reach the hosted office or its agents.

## What the plugin runs, sends and fetches

- **Runs:** nothing on your machine. It has no hooks, scripts, packages or binaries: only the skills above (text) and one remote connector.
- **Sends:** what Claude passes to the connector's tools (company profile, goals, findings, key facts, team, tasks and notes) goes to `https://app.youragentoffice.com/mcp`, our own server, and nowhere else. The connector calls no other service: no AI provider, no web pages, no email or messaging. It never reads your Claude chats, memory or files.
- **Signs in:** with OAuth in your browser, to your own Your Agent Office account. The plugin uses no API keys, tokens or other credentials from your machine.
- **Fetches:** nothing itself. When you share your website, Claude reads it in the conversation with its own tools, as it does without the plugin.
- **Keeps:** your office in your Your Agent Office account (AWS, eu-west-1) until you ask us to delete it at hello@youragentoffice.com. Privacy policy: https://youragentoffice.com/privacy

## Support

Write to hello@youragentoffice.com, or open an issue in this repository.
