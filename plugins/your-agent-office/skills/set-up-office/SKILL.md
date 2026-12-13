---
name: set-up-office
description: Set up the user's AI office from their company's website. It scans the company, agrees goals with the owner, builds the team and gives everyone a first task. Use it when the user asks to set up, create or start their agent office or AI team.
---

# Set up the office

The company is whatever the user typed after the command. If they typed nothing, ask for the company's website, or its name if it has no website.

1. Run `get_office`. If an office already exists, say whose it is and ask whether to start over. Starting over keeps the task board. Stop here unless they say yes.
2. Run `scan_company` with the website, or with the name.
3. Show the owner:
   - one line on what the company does,
   - the 3 to 5 most useful findings, as bullets,
   - the suggested goals, numbered.
4. Ask which goals to keep, rewrite or add: one to five goals in their own words, the main one first. Wait for their answer.
5. Run `build_office` with the company details and the agreed goals. Set `replace=true` only if they agreed to start over in step 1.
6. Show the team, one line per agent: first name, role, and the goal it serves.
7. Offer a first task for 2 or 3 of the agents, each tied to the main goal. Example: "Ivy drafts this week's three posts". Add the ones the owner wants with `add_task`, then offer to start the first one now.
