---
name: weekly-plan
description: Plan the week for the user's AI office. For each business goal, it suggests one to three concrete tasks and names the agent for each, then adds the agreed tasks to the board. Use it when the user asks to plan the week, set priorities, or decide what their agents or AI team should do this week.
---

# Plan the week

1. Run `get_office` to see the goals, the team and the open tasks. Run `list_tasks` with `status: "done"` to see what was finished recently.
2. Write a plan for this week, using the goals in their order:
   - For each goal, one to three tasks.
   - Each task is concrete and finishable this week, with its agent named. Example: "Rosa: draft replies to the 6 newest Google reviews".
   - Skip tasks that are already open on the board. Mention open tasks that are more than two weeks old, and ask whether to drop them.
   - Keep the plan to about 8 tasks in total. A small plan that gets done beats a big one.
3. Show the plan grouped by goal and ask what to change.
4. Once the owner agrees, add the tasks with `add_task`, each with its agent and a due day. Add them in parallel.
5. Offer to start the most important task now, as its agent.
