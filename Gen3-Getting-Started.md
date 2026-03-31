# GT AI OS Gen 3 Getting Started

GT AI OS Gen 3 keeps the same core workflow as Gen 2: choose an **agent**, attach the right **datasets**, and work inside a tenant-scoped workspace. The major difference is that Gen 3 breaks the product into clearer route-level workspaces and a stronger control-plane and tenant separation.

## Primary tenant workspaces

| Workspace | Purpose |
| --- | --- |
| `GT Chat` | Start new conversations and work with dataset-backed answers. |
| `Agents` | Review catalog agents, favorites, and build or update agent configuration. |
| `Datasets` | Create datasets and manage documents available to retrieval. |
| `Groups` | Manage membership, invitations, and shared resources. |
| `Documents` | Handle document triage and cross-dataset document operations. |
| `Conversations` | Review stored conversation history outside the live chat route. |
| `Workflows` | Track workflow definitions and execution status. |
| `Observability` | Review usage, storage, access, and conversation analytics. |
| `Account Settings` | Review sign-in posture, support guidance, and recovery details. |

## Recommended first steps

1. Open [GT Chat](gen3/chat) to confirm your default conversation workspace.
2. Review [Agents](gen3/agents) and identify the agents your team expects you to use.
3. Check [Datasets](gen3/datasets) before uploading new source material.
4. Open [Groups](gen3/groups) if you share agents, datasets, or conversations with teammates.
5. Use [Observability](gen3/observability) to confirm your activity and storage posture.

## Migration note

During the Gen 2 to Gen 3 migration period, both documentation sets remain available. Gen 3 pages are namespaced under `gen3/...` so the new tenant experience can evolve without removing the live Gen 2 content.

## Next pages

- [Support](gen3/getting-support)
- [GT Chat](gen3/chat)
- [What changed from Gen 2 in GT Chat](gen3/chat#what-changed-from-gen-2)
- [Agents](gen3/agents)
- [Datasets](gen3/datasets)
