---
name: retro-autonomous
description: "Conduct a retrospective on a coding session, focus on reducing allowance prompts."
disable-model-invocation: true
---

The user has asked for a **retrospective**. You are suggesting improvements to the coding agent's **environment** to improve future runs, particularly to reduce the number of manual inputs from the user during implementation and testing.

## Steps

1. Call the Skill tool with `writing-for-agents` for the style guide to steering files.

2. Read the primary sources for the session the user specifies. This may mean searching through session logs on this machine. If the user doesn't specify a session, default to the current one.

3. Look for candidates for improvement in these categories.

- **Permission prompts**: are there any prompts that the agent is asking the user for that could be automated or inferred from context? _Use when_ the agent frequently asks for user input that could be reduced. If the repo does not have an agent-scripts folder, recommend the user to have one, and all the scripts that the agent needs to run are in that folder, and the agent can run them without asking for permission. 

4. Present these candidates to the user, in order of severity.

## Reference

### Implementation vs Review

Remember that all work goes through two stages: implementation and review. The implementation agent has the most **context pressure**. They are responsible for exploration, writing code, and debugging failures.

The review agent has the least context pressure - it receives a diff, so no exploration needed. It often does not need to write code or debug.

This means that the review agent should be responsible for imposing coding standards, not the implementation agent.

### Files

You have access to several files in the repo:

- /agent-scripts: If the repo has this folder, this folder contains scripts that the agent can run without asking for permission.
