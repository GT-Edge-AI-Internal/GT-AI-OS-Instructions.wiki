# GT Chat in Gen 3

`GT Chat` is the primary live conversation workspace in Gen 3. It combines:

- the current conversation transcript
- the selected agent
- attached datasets
- streamed tool and response activity

## What changed from Gen 2

Gen 3 keeps the familiar chat workflow but separates supporting work into clearer routes:

- use [Conversations](gen3/conversations) for history browsing
- use [Documents](gen3/documents) for secondary document operations
- use [Observability](gen3/observability) for analytics and review

## Typical chat workflow

1. Start a new conversation or reopen an existing one.
2. Confirm the selected agent and any attached datasets.
3. Send a prompt.
4. Review streamed output, tool execution details, and citations.
5. Adjust datasets or switch to related routes when you need deeper management.

## Learn more

- [Starting Conversations](gen3/chat/starting-conversations)
- [Using Datasets in Chat](gen3/chat/using-datasets)
- [Reviewing Conversations](gen3/chat/reviewing-conversations)
