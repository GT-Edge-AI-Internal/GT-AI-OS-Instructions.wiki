# Financial Controls

`Financial Controls` is the active Gen 3 billing-policy workspace. It combines billing enablement, budget posture, model pricing, storage pricing, and allocation management on one Control Panel route.

## What the current page supports

The live page includes:

- billing status review
- billing enable/disable control
- budget and enforcement policy
- model-pricing configuration
- storage-pricing configuration
- allocation creation and review

## Major sections

### Billing status

Use this section to confirm whether billing is enabled and whether the deployment has the license posture needed for billing-aware workflows.

### Budget settings

Use budget settings to define warning, critical, or hard-stop posture and the general enforcement model for the deployment's infrastructure-credit or budget behavior.

### Model pricing

This section controls the prices attached to configured models. Keep it aligned with the actual provider catalog so observability and budget posture remain meaningful.

### Storage pricing

Use storage-pricing controls when the deployment tracks retained content cost as part of billing posture.

### Allocations

Use allocations to divide or label spending posture in a more structured way than a single shared pool.

## Recommended operator workflow

1. Confirm billing is enabled only when the deployment is ready for it.
2. Review the budget policy.
3. Update model prices after any material provider-catalog change.
4. Review storage-pricing assumptions.
5. Create or adjust allocations only after the baseline policy is sound.

## What this page does not do

- It does not activate the enterprise license. Use [License](gen3-admin/licenses).
- It does not manage the underlying inference provider connectivity. Use [Models](gen3-admin/models).

## Best practices

- Change pricing soon after provider or model changes so analytics stay trustworthy.
- Treat enforcement posture as an operational policy decision, not just a UI toggle.
- Review tenant-facing billing analytics after major policy updates to confirm the outcome is understandable to tenant users.

## Related pages

- [Models](gen3-admin/models)
- [License](gen3-admin/licenses)
