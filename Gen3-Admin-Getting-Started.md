# Control Panel Getting Started

The Gen 3 Control Panel is the operator workspace for deployment-wide administration. These pages are distinct from the tenant app and focus on runtime posture, identity, model integration, licensing, billing controls, and deployment configuration.

## Active Control Panel workspaces

| Workspace | What it currently controls |
| --- | --- |
| [Dashboard](gen3-admin/dashboard) | deployment summary and quick jump points |
| [Users](gen3-admin/users) | operator and tenant-app account administration |
| [SSO Providers](gen3-admin/sso) | upstream OIDC or SAML providers plus provisioning policy |
| [Models](gen3-admin/models) | inference providers, configured models, and default model selections |
| [Financial Controls](gen3-admin/financial-controls) | billing enablement, pricing, allocations, and budget policy |
| [Email Settings](gen3-admin/email-settings) | SMTP, support policy, welcome-email controls, and broadcasts |
| [License](gen3-admin/licenses) | license status, deployment identifier, and activation |
| [Access Logs](gen3-admin/access-logs) | sign-in and session-event review |
| [Compliance Mode](gen3-admin/compliance-mode) | deployment-wide compliance copy and notice posture |
| [Instructions Settings](gen3-admin/instructions-settings) | optional external instructions link exposed in both apps |
| [Settings](gen3-admin/settings) | deployment branding, operator security, object storage, and backup automation |

## Recommended first operator walkthrough

1. Open [Dashboard](gen3-admin/dashboard) to confirm license and user posture.
2. Review [Users](gen3-admin/users) to confirm the account mix and MFA state.
3. Check [Models](gen3-admin/models) if the deployment depends on external inference providers.
4. Confirm [Email Settings](gen3-admin/email-settings) and [License](gen3-admin/licenses) before onboarding users.
5. Use [Settings](gen3-admin/settings) for deployment-wide posture such as branding, session timeout, and backups.

## Important route boundaries

- `Models` now absorbs the provider and API-key workflows; the legacy `providers` and `api-keys` URLs are redirect shims into the models page.
- `Financial Controls` is for pricing and billing policy, not the place to activate a license.
- `Settings` is for deployment-level configuration, while tenant policy lives in the tenant app `Account Settings` page.

## Migration note

Gen 2 operator docs remain live in parallel. Gen 3 Control Panel pages are namespaced under `gen3-admin/...` so the active Gen 3 operator shell can be documented without disturbing the still-supported Gen 2 corpus.
