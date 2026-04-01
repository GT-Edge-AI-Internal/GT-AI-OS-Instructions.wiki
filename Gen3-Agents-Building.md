# Building Agents

Use the `Agent Configuration` workspace on [Agents](gen3/agents) when you need to create a new agent or revise an existing one. In the active Gen 3 product, agent creation is a practical workflow: define the behavior, choose the right model posture, attach the right datasets, then validate the result in chat.

## Core build sequence

1. Give the agent a clear name that reflects the work it should do.
2. Write instructions that define the job, constraints, and expected style.
3. Choose the appropriate model or runtime configuration.
4. Attach only the datasets that should travel with the agent by default.
5. Save the agent.
6. Test it in [GT Chat](gen3/chat).

## What makes a good Gen 3 agent

### Specific instructions

Agent instructions should describe a concrete operating posture, not a vague personality. Tell the agent what sources it should rely on, what kinds of outputs it should produce, and any workflow constraints that matter.

### Intentional dataset defaults

Attach default datasets only when they should be part of nearly every use of the agent. If the source material changes per conversation, leave the agent lean and attach datasets from chat instead.

### Model fit

Use the model that matches the task. The goal is reliable execution, not maximum size by default.

## Build-review loop

After every meaningful change:

1. launch the agent in [GT Chat](gen3/chat)
2. ask a prompt that represents the real use case
3. confirm the behavior and source grounding are correct
4. return to configuration only if the result shows a real gap

## Common mistakes

- attaching too many datasets to one agent
- writing instructions that are too broad to produce repeatable behavior
- changing multiple variables at once and then not knowing which change helped
- forgetting to re-test after model or dataset changes

## Best practices

- Build separate agents for separate jobs.
- Keep default retrieval context small and purposeful.
- Use favorites only after the agent is stable enough for regular use.
- Export important agents before large refactors.

## Related pages

- [Agents](gen3/agents)
- [Sharing Agents](gen3/agents/sharing)
- [Using Datasets in Chat](gen3/chat/using-datasets)
