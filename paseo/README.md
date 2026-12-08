# The agent runner

The examples use Paseo with Claude Code; any runner that offers named agent profiles, worktrees and scheduled prompts will do.

- **Profiles:** Architect (its own provider entry, permissions bypassed, the runner's agent tools on, `AGENT_ROLE=architect`) and Coder (its own provider entry, automatic permission mode, the runner's agent tools off, `AGENT_ROLE=coder`, which the guard reads). The Coder provider's command points at a wrapper that runs the agent as the unprivileged Coder user.
- **The Verifier profile** (Auto run only): its own provider entry, the runner's agent tools off, `AGENT_ROLE=verifier`, a wrapper that runs the agent as a third unprivileged user (neither the Coder's nor the architect's). The holdout scenarios live in a directory owned by that user with mode 700, so the architect and the Coders cannot read them even with permissions bypassed; the architect's user must have no sudo. The verifier gets development's URL and its own test accounts, never production keys. Its prompt is `verifier-prompt.txt`, started by the architect after each milestone.
- **The heartbeat:** `heartbeat-prompt.txt`, hourly in the founder's working hours (for example `0 7-23 * * *` in the founder's time zone; Lite profile: two or three times a day). Fill the values in braces.
- **The retro:** `retro-prompt.txt`, weekly, a few hours before the founder's model quota resets, so it spends what the week left over.
- Updating a schedule: change it in place rather than creating a second one with the same job.
