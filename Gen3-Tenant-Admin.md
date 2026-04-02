# Tenant Administration

`Tenant Administration` is the role-specific guidance shelf for the active Gen 3 tenant governance surfaces. It does not introduce a separate hidden application. Instead, it explains how the live `Users`, `Observability`, and `Account Settings` pages behave for the two elevated tenant roles that can reach those workflows today.

## Who should use this section

- `Tenant Managers` use this section when they need delegated tenant operations without full owner authority.
- `Tenant Owners` use this section when they need full tenant-app governance, including owner-only policy and role decisions.
- `Tenant Users` do not see this section because the underlying governance routes are hidden from standard tenant-user sessions.

## What lives here

- [Tenant Manager Guide](gen3/tenant-admin/tenant-managers) explains the delegated governance work that managers can perform in the live tenant app.
- [Tenant Owner Guide](gen3/tenant-admin/tenant-owners) explains the additional controls that remain owner-only in the live tenant app.

## Related live pages

- [Users](gen3/users) is the active tenant-account administration route.
- [Observability](gen3/observability) is the active analytics and access-review route for managers and owners.
- [Account Settings](gen3/settings) contains owner-only tenant policy editing, plus read-only policy context for lower roles.

## Operating principle

Keep governance work separate from day-to-day end-user workflows. If a task changes tenant-account roles, status, MFA posture, investigation scope, or tenant policy, use this section to confirm whether it belongs to a tenant manager or a tenant owner before you act.
