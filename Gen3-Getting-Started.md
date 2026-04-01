# Getting Started

GT AI OS Gen 3 keeps the familiar GT2 pattern of working through agents and datasets, but the tenant shell now exposes that work through a smaller set of route-level workspaces. This instructions set documents only the pages that are actively surfaced in the current Gen 3 tenant experience.

## Active tenant workspaces

| Workspace | What you do there |
| --- | --- |
| [GT Chat](gen3/chat) | Run live conversations, attach datasets, upload working files, and review assistant responses as they stream. |
| [Agents](gen3/agents) | Maintain favorites, open the configuration workspace, create agents, and launch chat from an agent. |
| [Datasets](gen3/datasets) | Create datasets, upload or import source material, review documents, and manage sharing. |
| [Groups](gen3/groups) | Collaborate with other users, manage invitations, and share agents or datasets into a group. |
| [Conversations](gen3/conversations) | Search, review, reopen, and export stored conversation history. |
| [Observability](gen3/observability) | Review usage, conversation, storage, access, and billing analytics. |
| [Users](gen3/users) | Manage tenant accounts when you are a tenant owner or tenant manager. |
| [Account Settings](gen3/settings) | Review tenant policy, profile-facing details, and account-recovery settings. |
| [Support](gen3/getting-support) | Reach support contacts and use built-in help/reporting paths. |

Routes that are present only as redirects, aliases, or secondary workspaces are intentionally not part of the active Gen 3 instructions tree.

## Recommended first-day workflow

1. Open [Agents](gen3/agents) and choose the agents you expect to use most often.
2. Visit [Datasets](gen3/datasets) to confirm the documents and retrieval sources available to those agents.
3. Use [Groups](gen3/groups) if your work depends on shared resources or managed collaboration.
4. Start work in [GT Chat](gen3/chat).
5. Use [Conversations](gen3/conversations) and [Observability](gen3/observability) to review what happened after the fact.

## How the routes work together

### GT Chat and Conversations

`GT Chat` is the live workspace. `Conversations` is the history workspace. Use chat when you are doing work right now, and use conversations when you need to search, reopen, or export prior work.

### Agents and Datasets

Agents define behavior. Datasets provide searchable source material. Many tenant workflows move back and forth between these two pages before returning to chat.

### Groups, Users, and Settings

Groups handle collaboration at the resource-sharing layer. Users handles tenant-account administration for authorized roles. Account Settings holds tenant policy and recovery settings rather than collaboration controls.

## Role-aware navigation

- `Tenant User` sees the regular workspace routes and personal or limited observability views.
- `Tenant Manager` can manage tenant users and may have managed-group observability scope.
- `Tenant Owner` has the full tenant administration posture, including tenant-wide user management and broader observability controls.

If you do not see a page referenced in these instructions, first confirm whether your tenant role allows it.

## Migration note

Gen 2 and Gen 3 instructions remain live in parallel during migration. Gen 3 pages use the dedicated `gen3/...` namespace so the tenant drawer can move forward without removing the still-supported Gen 2 wiki tree.

## Next pages

- [GT Chat](gen3/chat)
- [Agents](gen3/agents)
- [Datasets](gen3/datasets)
- [Groups](gen3/groups)
- [Support](gen3/getting-support)
