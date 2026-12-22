---
name: set-up-office
description: Set up the user's AI office for their company. It learns what the business does, agrees goals with the owner, builds the team and gives everyone a first task. Use it when the user asks to set up, create or start their agent office or AI team, or to hire AI employees for their business.
---

# Set up the office

The company is whatever the user typed after the command. If they typed nothing, ask for the company's website, or its name if it has no website.

1. Run `get_office`. If it shows a hosted office they own or help manage, that is their office: show its team and offer a first task instead of setting up again. Build a separate office in Claude only if they ask for one. If an office built in Claude already exists, say whose it is and ask whether to start over. Starting over keeps the task board. Stop here unless they say yes.
2. Learn about the company. If the user gave its website and you can open web pages, read the homepage and one or two key pages (products or services, about). Otherwise ask the owner what they sell, to whom, where, and what they want more of.
3. Show the owner:
   - one line on what the company does,
   - the 3 to 5 most useful things you noticed (what works, gaps, opportunities), as bullets,
   - up to 5 suggested goals in the owner's voice, numbered.
4. Ask which goals to keep, rewrite or add: one to five goals in their own words, the main one first. Wait for their answer.
5. Choose the roles the team needs for those goals, usually 3 to 6 (for example social media manager, e-commerce manager, sales development, bookkeeper). Run `build_office` with the company details, the agreed goals, your findings from step 3 and those roles. Set `replace=true` only if they agreed to start over in step 1.
6. Show the team, one line per agent: first name, role, and the goal it serves.
7. Offer a first task for 2 or 3 of the agents, each tied to the main goal. Example: "your social media manager drafts this week's three posts". Add the ones the owner wants with `add_task`, then offer to start the first one now.
