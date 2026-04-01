# Settings

`Settings` is the Control Panel route for deployment-wide configuration that does not belong to a narrower admin page. It combines branding, operator MFA posture, session timeout policy, reusable object storage configuration, and backup automation.

## Main sections

### Branding

Use this section to manage the deployment display name and branding assets surfaced across GT AI OS.

### Operator security

This section controls the Control Panel operator MFA posture. It is distinct from tenant-user MFA management on [Users](gen3-admin/users).

### Session timeout policy

Use this section to adjust the deployment-wide idle timeout applied across GT AI OS sessions.

### Object storage

This section defines reusable object-storage targets used for backup or related deployment storage workflows.

### Backup automation

Use this section to configure backup scheduling, run-now actions, and preflight checks for the deployment's backup posture.

## When to use Settings

Use this page when the change affects the deployment as a whole rather than one business function such as licensing, email, or model configuration.

## Recommended workflow

1. Change one configuration area at a time.
2. Save the update.
3. Verify the affected surface before moving to the next section.

This keeps it clear which deployment-wide setting caused an observed change.

## Best practices

- Treat branding and security changes as separate decisions.
- Review session timeout changes against evidence from [Access Logs](gen3-admin/access-logs).
- Confirm object-storage settings before enabling or changing backup automation.
- Use the deployment display name deliberately because it appears across shared product surfaces.

## Related pages

- [Users](gen3-admin/users)
- [Access Logs](gen3-admin/access-logs)
- [Email Settings](gen3-admin/email-settings)
