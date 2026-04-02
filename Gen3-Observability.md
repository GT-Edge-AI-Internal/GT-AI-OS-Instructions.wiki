# Observability

The tenant `Observability` route is the active Gen 3 analytics workspace for tenant managers and tenant owners. It combines usage, conversations, storage, access-log review, and billing views in one page, but the exact tabs and scope depend on your tenant role.

## Active tabs in Gen 3

| Tab | Purpose |
| --- | --- |
| `Usage Overview` | Review usage trends for the current scope and time range. |
| `Conversations` | Inspect conversation analytics and export conversation data. |
| `Storage` | Review storage footprint and related dataset posture. |
| `Access Logs` | Review authentication and access events when available to your role. |
| `Billing` | Review billing analytics when available to your role and deployment. |

## Scope is role-aware

Gen 3 computes observability scope from your role and, for some users, managed-group assignments.

- `Tenant Owner`: tenant-wide visibility across all users and resources
- `Tenant Manager`: managed-group scope when applicable, otherwise a narrower view
- `Tenant User`: does not see the live `Observability` route in the current GT3 tenant navigation

If another user can see a wider scope than you can, that is usually expected behavior rather than missing data.

## Main filters

The page can expose:

- time range
- user filter
- managed-group filter
- agent filter
- search within conversation analytics

The available filters change with your effective scope.

## Role-specific use

- Use the [Tenant Manager Guide](gen3/tenant-admin/tenant-managers) when you need help deciding whether an investigation is within manager authority.
- Use the [Tenant Owner Guide](gen3/tenant-admin/tenant-owners) when the incident requires unrestricted tenant-wide evidence or follow-up governance changes.

## Common tasks

### Review usage trends

Start with `Usage Overview` when you need a quick answer about current activity or whether a team, user, or managed group is consuming more resources than expected.

### Investigate a conversation pattern

Open the `Conversations` tab when you want analytical review rather than the full transcript workflow on [Conversations](gen3/conversations). This tab is designed for trend analysis and export, not for continuing a live thread.

### Review storage posture

Use the `Storage` tab to understand how much content is being retained and where retrieval-heavy footprint is accumulating.

### Review access events

Use `Access Logs` for sign-in and activity-event review. This is especially useful when diagnosing login issues or confirming whether access actually happened during a reported incident window.

### Review billing analytics

Use `Billing` when the deployment exposes billing data and your role permits it. This view is analytic, not a configuration surface; Control Panel operators still own pricing and billing policy in the Control Panel `Financial Controls` page.

## Export behavior

Conversation analytics exports can be filtered before download. Apply the filters first, then export only the scope you actually need.

## Best practices

- Start broad, then narrow with filters once you see the overall pattern.
- Use observability for trend analysis and [Conversations](gen3/conversations) for thread-by-thread review.
- Treat managed-group scope as an intentional governance boundary, not a data-quality issue.
- Escalate to a tenant owner if you need tenant-wide visibility for an investigation.

## Related pages

- [Conversations](gen3/conversations)
- [Users](gen3/users)
- [Tenant Administration](gen3/tenant-admin)
