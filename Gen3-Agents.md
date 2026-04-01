# Agents

Agents are still the main reusable work unit in Gen 3. The active tenant `Agents` page combines two workflows: a quick **Favorite Agents** view for day-to-day use and a full **Agent Configuration** view for creating, editing, importing, exporting, and organizing agents.

## What the page is for

Use `Agents` to:

- keep a short list of favorite agents for fast launch into chat
- browse the full agent catalog
- create a new agent
- edit existing instructions, model settings, and dataset attachments
- import or export agent definitions
- launch work in [GT Chat](gen3/chat)

## The two active views

### Favorite Agents

This is the operator-facing quick workspace. It shows only the agents you have pinned as favorites so you can move into chat quickly without browsing the full catalog every time.

### Agent Configuration

This is the deeper workspace. Use it when you need to build an agent, review its attached datasets, change sharing posture, or manage imports and exports.

## Common tasks

### Add favorite agents

1. Open `Agents`.
2. Stay in **Favorite Agents**.
3. Select **Add Favorites**.
4. Pick the agents you want in the quick workspace.
5. Save the selection.

### Create a new agent

1. Switch to **Agent Configuration** if needed.
2. Select **Create Agent**.
3. Complete the agent configuration form.
4. Save the agent.
5. Launch it in [GT Chat](gen3/chat) to validate the behavior.

### Import or export an agent

The configuration workspace includes dedicated import/export actions. Use export before making major changes when you want a point-in-time copy, and use import when you are bringing in a prepared agent definition rather than building from scratch.

## How agents relate to datasets

Agents and datasets are linked but not interchangeable:

- the agent defines how work should be performed
- datasets define what source material retrieval can search

If a chat answer is missing the right source material, the fix is often in [Datasets](gen3/datasets) or the agent's dataset configuration rather than in the prompt alone.

## When to use Favorites vs Configuration

| Need | Best view |
| --- | --- |
| Start work quickly | Favorite Agents |
| Edit instructions or model choices | Agent Configuration |
| Attach or review default datasets | Agent Configuration |
| Import or export agent definitions | Agent Configuration |

## Best practices

- Keep favorites limited to the agents you use repeatedly.
- Build separate agents for meaningfully different workflows instead of overloading one general-purpose prompt.
- Validate agent changes in [GT Chat](gen3/chat) immediately after saving.
- Review [Sharing Agents](gen3/agents/sharing) before assuming other users can see or use the agent.

## Related topics

- [Building Agents](gen3/agents/building)
- [Sharing Agents](gen3/agents/sharing)
- [GT Chat](gen3/chat)
- [Datasets](gen3/datasets)
