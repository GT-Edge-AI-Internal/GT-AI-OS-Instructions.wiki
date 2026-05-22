# GT API OpenAI Compatibility

## Start Here

1. Confirm **GT API is enabled** for your account. OpenAI-compatible integration docs assume you can reach `/gt-api`.
2. Confirm your tool can set a **custom OpenAI API base URL** and **bearer API key** (if not, GT API is not a direct fit without a proxy).
3. Complete [GT API Overview](gen3/gt-api/overview) rollout: published names, scoped key, `GET /v1/models`, one chat completion.
4. Open **GT API** at `/gt-api` → **Documentation → Compatibility Matrix** and find your client (or use **Generic OpenAI-compatible HTTP client**).
5. Apply the recommended **key preset** from [Keys and Access](gen3/gt-api/keys-and-access).
6. Follow the matching **Client Runbook** in-app, then run its validation checklist.

![GT API documentation and compatibility matrix in workspace](gen3/images/gt-api-openai-compatibility.png)

## Why this matters

Most integrations fail at the boundary between “OpenAI-shaped chat” and GT-specific routes (conversations, dataset uploads, file status, `X-GT-Conversation-Id`). The compatibility matrix classifies each client as **native OpenAI-compatible**, **OpenAI plus GT extensions**, or **guided OpenAI-compatible setup** so operators know whether standard SDK config is enough or explicit HTTP steps are required.

**In-app workspace:** [GT API](/gt-api) → **Documentation** (Overview, Compatibility Matrix, Client Runbooks, API Reference).

## Details

### What qualifies as compatible

A tool can use GT API when it:

1. Lets operators set custom **base URL** and **API key** for model calls.
2. Issues requests GT supports (at minimum `GET /v1/models` and `POST /v1/chat/completions`; optionally embeddings, speech, transcription, image routes per key scopes).
3. Validates GT-specific behavior separately when the product needs uploads or persisted conversations.

If the product only speaks a vendor-native API and cannot target an arbitrary OpenAI-compatible URL, it is **not** a direct GT API client unless you add an OpenAI-compatible proxy in front of GT.

### Compatibility modes

| Mode | Meaning |
| --- | --- |
| **Native OpenAI-compatible** | Base URL + bearer key; standard chat (and often embeddings) work without GT extensions. Example: OpenAI SDK/curl, LangChain, LlamaIndex, LiteLLM. |
| **OpenAI plus GT extensions** | Chat via OpenAI provider config; conversations and uploads via explicit GT HTTP calls. Example: Vercel AI SDK, CrewAI, n8n, Lovable, Dify, Semantic Kernel. |
| **Guided OpenAI-compatible setup** | Editor or builder UIs need careful provider configuration and validation. Example: Continue, Cursor, Cline/Roo, Langflow, Flowise, Open WebUI, LibreChat. |

### Named clients in the in-app matrix

The tenant app ships matrix rows and runbooks for: OpenAI SDK/curl, LangChain, LlamaIndex, Vercel AI SDK, LiteLLM, CrewAI, Langflow, Flowise, Dify, AnythingLLM, Semantic Kernel, Continue, Cursor, Cline/Roo Code, Aider, Manus, OpenClaw, n8n, Lovable, Open WebUI, LibreChat, and **Generic OpenAI-compatible HTTP client** for unlisted tools.

### GT-specific routes (beside OpenAI chat)

| Route / header | When to use |
| --- | --- |
| `POST /v1/conversations` | Durable GT-managed threads. |
| `X-GT-Conversation-Id` | Tie follow-up chat and conversation-scoped uploads to one thread. |
| `POST /v1/datasets/{id}/files` | Upload automation into fixed datasets. |
| `POST /v1/conversations/files` | Files attached to an active GT conversation. |
| `GET /v1/files/{fileId}` | Poll asynchronous ingestion to `ready`. |

### Golden-path validation

Before onboarding a framework, prove the **OpenAI SDK/curl** path against your tenant:

1. `GET /v1/models` lists only allowlisted published names.
2. `POST /v1/chat/completions` succeeds with one published alias.
3. Add embeddings, uploads, or conversation routes only when the client truly needs them.

### Related pages

- [GT API Overview](gen3/gt-api/overview)
- [Keys and Access](gen3/gt-api/keys-and-access)
- [Published Endpoints](gen3/gt-api/published-endpoints)
- Operations reference: `gt-ai-os/docs/operations/GT3-GT-API-OPENAI-COMPATIBLE-CLIENTS.md`
