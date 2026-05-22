# GT API Overview

## Start Here

1. Confirm **GT API is enabled** for your tenant account (`gtApiEnabled`). The **GT API** sidebar item and `/gt-api` route are hidden when this capability is off—ask a tenant owner or Control Panel operator if you need access.
2. Open the tenant app **GT API** workspace at `/gt-api` (primary sidebar link between **Conversations** and **Management** when enabled).
3. On **Published Endpoints**, expose at least one inference name callers may use in `model` (agent alias and/or published raw-model catalog entry).
4. On **API Keys**, create a narrowly scoped inference key for your integration (start with chat-only unless you need embeddings, uploads, or conversations).
5. In **Documentation → Overview**, copy the tenant base URL ending in `/api/tenant` and validate `GET /v1/models` with your bearer key.
6. Send one minimal `POST /v1/chat/completions` request using a published name from that list.

![GT API workspace overview with primary sidebar link context](gen3/images/gt-api-overview.png)

## Why this matters

GT API lets external tools call your tenant agents and published models through **OpenAI-shaped** HTTP routes, without exposing internal agent ids, dataset ids, or provider secrets. Operators control what each key can discover and invoke through **published names**, **scopes**, and **allowlists**—the same trust boundary that powers in-app chat.

**Prerequisite:** GT API requires the **GT API enabled** capability on your tenant account. Navigation, the `/gt-api` workspace, observability **API** analytics, and instructions articles under `gen3/gt-api/...` are gated when it is disabled.

Use the in-app workspace when you want guided key presets, the compatibility matrix, and per-client runbooks beside live configuration. Use this wiki when you need a durable, shareable rollout checklist.

**In-app workspace:** [GT API](/gt-api) — tabs **API Keys**, **Published Endpoints**, and **Documentation** (Overview, Compatibility Matrix, Client Runbooks, API Reference).

## Details

### Base URL and authentication

- **Base URL:** `https://<tenant-host>/api/tenant` (all routes are under `/v1/*` from there).
- **Auth:** `Authorization: Bearer gtak_...` on every request. Keys are shown in plaintext once at creation, then stored only as hashes.

### Two common rollout patterns

**Simple inference-only rollout** — for integrations that only need model discovery and chat:

1. Publish inference targets on **Published Endpoints** (agent aliases and/or raw-model catalog names).
2. Create an inference key limited to those names and scopes (for example `inference:chat` only).
3. Hand the caller the bearer key and base URL.

**Advanced conversation plus uploads** — when one external app needs chat and file attachment in a GT-managed thread:

1. Create reusable **inference** and **upload** keys first (separate allowlists, easier audit).
2. Create a **conversation-facing** key on **API Keys** that links to those runtime keys.
3. Publish only the inference names the caller should see, then have the app call `POST /v1/conversations` and reuse `X-GT-Conversation-Id` on follow-up chat and upload requests.

**Custom OpenAI-compatible URL** — when a product is not in the matrix but accepts a custom base URL and bearer key: point it at `/api/tenant`, validate `GET /v1/models`, then expand scopes only if the product truly needs embeddings, uploads, or GT conversations.

### Quick validation (curl)

```bash
curl -sS \
  -H "Authorization: Bearer <YOUR_GT_API_KEY>" \
  "https://<tenant-host>/api/tenant/v1/models"
```

```bash
curl -sS \
  -H "Authorization: Bearer <YOUR_GT_API_KEY>" \
  -H "Content-Type: application/json" \
  "https://<tenant-host>/api/tenant/v1/chat/completions" \
  -d '{"model":"agent-alias","messages":[{"role":"user","content":"Hello"}]}'
```

Replace `agent-alias` with a published name your key may use.

### Related wiki pages

- [Keys and Access](gen3/gt-api/keys-and-access)
- [Published Endpoints](gen3/gt-api/published-endpoints)
- [OpenAI Compatibility](gen3/gt-api/openai-compatibility)
- [Building Agents](gen3/agents/building) — configure agents before publishing aliases
- [How to Build Your AI Workflow](gen3/workflows) — document review and other tenant workflows

### Contract reference

OpenAPI source of truth: `gt-ai-os/docs/reference/GT3-TENANT-EXTERNAL-API-OPENAPI.yaml` (linked from the in-app **API Reference** tab).
