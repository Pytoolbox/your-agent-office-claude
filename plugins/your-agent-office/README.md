# Your Agent Office for Claude

Build an AI office for your business in Claude. Give Claude your company's website. It scans the company and suggests goals. Once you agree on the goals, it designs a team of AI agents around them: a social media manager, a sales manager, a bookkeeper, and so on. Then you ask any agent to do real work, like drafting posts, first emails, a listings pack or a weekly report. Claude does that work as the agent, from the agent's brief, and keeps track of it on your office's task board.

It's free with a Your Agent Office account. You create the account the first time you connect.

## What you can do

| Ask Claude | What happens |
|---|---|
| "Set up my agent office for greenleafplants.com" | Scans the site, suggests goals, builds the team once you agree |
| "Have our social media manager draft three Instagram posts for our new arrivals" | Gets that agent's brief (company facts, goals, how to do posts well) and writes the drafts |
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

**Claude (web, desktop and mobile):** add the Your Agent Office connector from the connectors directory. Until the listing is live, add it yourself: go to **Settings → Connectors → Add custom connector**, use the URL `https://app.youragentoffice.com/mcp`, then **Connect** and sign in.

## What's included

- **Connector** (`https://app.youragentoffice.com/mcp`). It has 12 tools:
  - building the office: `scan_company`, `build_office`, `get_office`, `update_office`
  - the team: `add_agent`, `remove_agent`, `get_agent_brief`
  - the task board: `list_tasks`, `add_task`, `update_task`
  - your hosted office: `full_office`, `message_full_office`
- **Skills:**
  - `agent-office`: how to run the office well
  - `set-up-office`: guided setup
  - `weekly-plan`: turns the goals into this week's tasks

## The office in Claude and the hosted office

In Claude, the team works when you ask it to, during the conversation. A hosted Agent Office runs the same team on its own:

- Each agent's regular duties run on a schedule.
- Agents have their own browser, which you sign in to your tools.
- The office has its own email address. Finished work is emailed to you, and you can get updates on WhatsApp.
- Every agent has a desk in a live 3D office.

Ask Claude about the full office, or use the `full_office` tool, to see the plans. Its link opens setup on youragentoffice.com, already filled in from the office you built in Claude. Payment happens there, never in Claude. If you already run a hosted office, Claude can show its status and pass it messages.

## Your data

The connector keeps your office in your Your Agent Office account: the company profile, goals, key facts, team and task board. It never reads your Claude chats or memory. A company scan reads that company's public website and runs a web search. Building a team sends the company details and goals to our AI provider. Privacy policy: https://youragentoffice.com/privacy

## Support

Write to hello@youragentoffice.com, or open an issue in this repository.
