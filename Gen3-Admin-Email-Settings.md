# Email Settings

`Email Settings` is the active Gen 3 Control Panel route for outbound email and tenant-visible support policy. It combines SMTP transport, support-contact publishing, welcome-email controls, template/module review, and broadcast review.

## What the page currently supports

- configuring SMTP host, port, credentials, and TLS posture
- publishing tenant-visible support email and support portal values
- enabling or disabling welcome email behavior
- editing welcome-email copy fields
- reviewing reusable email modules and template posture
- reviewing broadcast records

## Main sections

### SMTP Configuration

This is the transport layer. If password resets or welcome emails are not being delivered, start here first.

### Support contact policy

This section controls what tenant users see under **Contact support**. It can publish email-only, portal-only, or combined support paths.

### Welcome email policy

Use this section to control whether onboarding email is sent and what subject/body content should be used.

### Templates and broadcasts

The page also surfaces template/module posture and the configured broadcast records that have been sent or staged.

## Recommended workflow

1. Confirm SMTP works.
2. Publish the correct support contact policy.
3. Review welcome-email behavior.
4. Confirm templates and broadcasts reflect the intended deployment communications.

## Troubleshooting sequence

If a user reports missing email:

1. Check SMTP configuration.
2. Confirm the welcome-email or password-reset path is actually enabled.
3. Confirm the support policy points to the right contact path.
4. Return to [Users](gen3-admin/users) if the underlying user action needs to be re-sent.

## Best practices

- Keep support email and support portal details accurate because they surface directly in the tenant shell.
- Treat SMTP transport and support-contact policy as separate concerns.
- Re-test or re-validate user onboarding after major welcome-email changes.

## Related pages

- [Users](gen3-admin/users)
- [Instructions Settings](gen3-admin/instructions-settings)
