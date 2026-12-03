# SCM Automation — AI Architecture & Delivery Roadmap

**Target branch:** `cloudflare-migration`  
**Environment boundary:** Preview Worker only (`scm-automation-preview`). Never deploy this work to Production or merge it into `main` without explicit approval.  
**Product direction:** All AI capabilities, with **data intelligence first**, and a **provider-flexible model layer**.

## 1. Executive architecture

SCM Automation should evolve into an AI-assisted procurement and contract intelligence platform. The AI layer must be grounded in authorized SCM records and company-approved knowledge, explain its findings with traceable evidence, and leave consequential decisions to authorized people.

### Logical request flow

```text
SCM Web UI (Copilot, Review, Insights)
             |
             v
Worker API / Authentication
             |
             v
AI Orchestrator
  |-- Authorization & ownership scope
  |-- Intent router / tool allow-list
  |-- Context builder (D1 + approved knowledge)
  |-- Prompt & token budget manager
  |-- Provider adapter interface
  |      |-- Cloudflare Workers AI (initial provider)
  |      |-- External OpenAI-compatible provider (future, optional)
  |      |-- Additional providers (future)
  |-- Output validation / citations / safety checks
  |-- Audit & usage metadata
             |
       +-----+------+
       |            |
       v            v
  Cloudflare D1   Knowledge index
  operational    (metadata + chunks;
  records        future document source)
       |
       v
Role/owner-scoped response with evidence and human next steps
```

## 2. Existing repository baseline (verified on branch at design time)

- Cloudflare Worker API uses TypeScript in `src/index.ts`.
- Cloudflare D1 is bound as `DB`; current database is `scm-automation-db`.
- Worker AI binding is declared as optional `AI?: Ai`; optional `AI_MODEL` selects the Workers AI model.
- Existing AI endpoints:
  - `GET /api/ai/documents`: lists KAK, contract drafts, and contracts; User results are filtered by `created_by`.
  - `POST /api/ai/review`: reviews a selected KAK, contract draft, or contract; User ownership is checked.
  - `POST /api/ai`: general procurement copilot prompt; currently sends the supplied prompt to the model without a structured D1 context retrieval/tool layer.
- Current review and copilot calls invoke the Cloudflare AI binding directly. There is not yet a provider adapter abstraction, grounded retrieval pipeline, persistent conversation history, citation format, usage ledger, or dedicated AI audit trail.
- Attachments are not enabled in the current Cloudflare Free configuration. Do not assume files can be indexed until an approved storage/document-ingestion path exists.
- User-level ownership filtering is already an important security boundary. New AI data tools must preserve it and must never broaden access.

This baseline is a source-code inspection, not a production runtime assessment.

## 3. Core architecture decisions

### 3.1 Provider-flexible model gateway

Define one internal interface, for example:

```ts
type AIMessage = { role: "system" | "user" | "assistant"; content: string };
type AIRequest = {
  task: "chat" | "document_review" | "classification" | "summary";
  messages: AIMessage[];
  model?: string;
  temperature?: number;
  maxTokens?: number;
};
type AIResult = {
  text: string;
  provider: string;
  model: string;
  usage?: { inputTokens?: number; outputTokens?: number };
};
interface AIProvider {
  generate(request: AIRequest): Promise<AIResult>;
}
```

- Implement Workers AI as the first provider and preserve current behavior as the fallback.
- Add external providers only through server-side Worker secrets and a provider adapter; never expose API keys to browser JavaScript.
- Select provider/model through validated server configuration, not arbitrary client-supplied URLs or model names.
- Add timeout, bounded retries for transient failures, response-size limits, provider health/error normalization, and safe fallback policy.
- Do not send confidential records to an external provider until company approval, data classification, contractual/privacy review, and retention terms are confirmed.
- Do not silently switch providers for sensitive requests. Return provider/model metadata for operational audit.

### 3.2 Data intelligence / retrieval

Start with structured D1 retrieval (not vector search). Add allow-listed, parameterized tools such as:
- `search_sourcing_requests`
- `get_contract_exposure`
- `list_upcoming_contract_expiries`
- `list_overdue_obligations`
- `get_vendor_performance_summary`
- `compare_vendor_quotes` (only after comparable quote data exists)
- `get_approval_bottlenecks`

The orchestrator determines the user's role and owner scope before calling tools. Tool SQL must be fixed/allow-listed and parameterized. The model must never write arbitrary SQL or choose table names.

For every returned fact, preserve evidence metadata: resource type, record ID, business reference/number, field(s), and timestamp where available. Responses should distinguish **Fact**, **Inference**, and **Recommendation**. If data is absent, say so rather than infer.

### 3.3 Company knowledge (later phase)

Introduce a document ingestion pipeline only after a storage path is approved:
1. Upload through authenticated endpoint to approved storage.
2. Validate file type, size, malware scanning process, and access classification.
3. Extract text; retain source page/section references.
4. Chunk and index text with document ID, owner, classification, version, and source location.
5. Retrieve only chunks the requesting user is allowed to see.
6. Cite document title, version, page/section, and source record in answers.

Cloudflare D1 can hold document metadata and modest indexes. Do not assume D1 is suitable for storing large binary files or embeddings at scale. R2 is not assumed or required for Phase 1; storage choice is a separate approval decision.

### 3.4 Conversation and governance

- Persist conversations and messages with user ownership and retention controls.
- Store prompt/task type, provider/model, latency, token usage when available, status, and references used; avoid logging secrets or unnecessary full sensitive prompts.
- Treat retrieved documents and user content as untrusted data, not system instructions (prompt-injection defense).
- Tool calls are read-only in early phases.
- Any future write action must use explicit preview + confirmation + existing role authorization + audit trail.
- AI cannot approve procurement, choose a winning vendor, sign contracts, or alter official records autonomously.

## 4. Security and privacy requirements (release gates)

1. Enforce authentication and role/record ownership before retrieval, not after model generation.
2. Apply least privilege to each tool and data source. User sees only owned records; authorized roles see only the scope assigned by existing business rules.
3. Use parameterized SQL and allow-listed query templates; never expose raw SQL execution to the model.
4. Do not place provider secrets, session secrets, or confidential data in client bundles, logs, prompts, or error responses.
5. Redact or minimize personal/sensitive fields before external model calls.
6. Apply request limits, token/context budgets, abuse throttling, and safe error handling.
7. Validate model output; mark unsupported claims and missing data explicitly.
8. Log trace IDs and evidence references for audit without retaining unnecessary sensitive content.
9. Add cross-user isolation tests for every AI tool and endpoint.
10. Require human review for legal, financial, vendor selection, and approval recommendations.

## 5. Delivery roadmap

### Phase 0 — Foundation and baseline (first)
- Document current endpoints and AI binding.
- Add provider adapter interface with Workers AI implementation.
- Centralize model configuration and normalized errors.
- Add request size limits, timeout policy, trace IDs, and basic AI usage/audit metadata.
- Add automated tests for provider failure, malformed output, role/ownership isolation, and missing AI binding.

**Exit criteria:** existing AI review/chat behavior remains available through the adapter; no role can retrieve another user's records; Preview-only validation completed.

### Phase 1 — SCM Data Intelligence (first user-facing intelligence release)
- Build read-only, allow-listed D1 tools.
- Add intent routing for sourcing, contracts, obligations, approvals, vendors, and dashboard metrics.
- Build context assembly with owner/role scoping and bounded result sets.
- Return evidence references and separate facts from analysis.
- Start with questions such as:
  - Which contracts expire in the next 30/60/90 days?
  - Which obligations are overdue or due soon?
  - Which approval stages are creating bottlenecks?
  - What is the current status and history of a sourcing request?
  - Which vendor performance records exist for a given period?

**Exit criteria:** answers are reproducible from D1, show record references, state data gaps, and pass cross-user access tests.

### Phase 2 — Contract & KAK Intelligence
- Structured completeness checks for KAK and contracts.
- Clause and obligation risk checklist.
- Compare document versions when versioned source text exists.
- Evidence-based recommendations with severity and human validation checklist.

**Exit criteria:** every finding points to source fields/text; no automatic legal approval or contract modification.

### Phase 3 — Vendor & Spend Intelligence
- Vendor performance trends using available quality/delivery/compliance fields.
- Spend and historical price analytics only when reliable transaction/quote history exists.
- Outlier detection with transparent method and confidence; flags are review prompts, not fraud accusations.

**Exit criteria:** metrics disclose sample size, period, missing fields, and methodology.

### Phase 4 — Predictive Risk & Early Warning
- Baseline risk rules first; predictive models only after sufficient historical, labeled data exists.
- Forecast contract expiry, obligation delay, and sourcing bottlenecks.
- Track false positives/negatives and model drift.

**Exit criteria:** predictions are calibrated, explainable, monitored, and never treated as decisions.

### Phase 5 — Workflow Copilot & controlled automation
- Draft KAK sections, summaries, evaluation matrices, reports, and approval recommendations.
- Generate proposed changes as drafts only.
- Require authorized user confirmation for every write or workflow transition.

**Exit criteria:** preview/confirm flow, audit log, rollback/revision path, and role checks are tested.

## 6. Suggested D1 data model additions (introduce only with migrations and tests)

- `ai_conversations`: id, user_id, title, created_at, updated_at.
- `ai_messages`: id, conversation_id, role, content, provider, model, created_at.
- `ai_runs`: id, user_id, conversation_id, task, provider, model, status, latency_ms, input_tokens, output_tokens, trace_id, created_at.
- `ai_run_sources`: run_id, resource_type, resource_id, source_label, source_fields_json.
- `ai_knowledge_documents`: metadata, owner/classification, version, ingestion status (only after document storage/ingestion is approved).
- `ai_knowledge_chunks`: document reference, chunk index, text, source page/section, access metadata (only after ingestion design is approved).

Use foreign keys, indexes for user/time and run/source lookups, retention policy, and migration rollback notes. Avoid storing redundant sensitive content.

## 7. API shape (proposed)

- `POST /api/ai/chat`: send message, optional conversation ID; returns answer, evidence, provider/model, and trace ID.
- `GET /api/ai/conversations`: list only the caller's conversations.
- `GET /api/ai/conversations/:id`: caller-owned conversation and messages.
- `POST /api/ai/review`: retain existing route but route through orchestrator/provider adapter and return structured findings + evidence.
- `GET /api/ai/health`: authenticated capability/provider status without exposing secrets.
- Internal tool registry: not directly callable by browser; all tools execute inside Worker after authorization.

Keep `POST /api/ai` backward-compatible during migration; deprecate only after frontend and API tests pass.

## 8. Test strategy

- Unit: provider adapters, model response normalization, intent routing, SQL tool parameter validation, evidence formatting.
- Authorization: Admin/Section Head/other privileged roles and User; cross-user records, ownerless legacy records, unauthorized resource IDs.
- Security: prompt injection in document text, oversized prompt, malformed model output, provider timeout, secret leakage, arbitrary URL/model injection.
- Integration: D1 fixtures for sourcing, KAK, contracts, obligations, approvals, vendor performance.
- Regression: existing login, dashboard, notifications, document ownership, routing, KAK workflow, AI review.
- Preview acceptance: deploy only `cloudflare-migration` to `scm-automation-preview`; test with separate User accounts and authorized roles. No Production deployment.

## 9. Immediate implementation sequence

1. Commit this architecture as the baseline specification.
2. Inspect current Worker and frontend AI flows and create a change plan against the verified code.
3. Implement Phase 0 provider abstraction without changing existing endpoint contracts.
4. Add tests and run typecheck/build locally or in CI.
5. Implement Phase 1 read-only D1 tools one by one, with authorization tests before UI exposure.
6. Deploy only to Preview after the user confirms the required AI binding/secrets and migration steps.

## 10. Open decisions before external model providers or document ingestion

- Which external model providers are approved for company data?
- What data classification and retention rules apply to procurement/contract records?
- Is an approved document storage service available, given the current no-R2 constraint?
- Which roles may see cross-department analytics and vendor performance?
- What retention period should apply to conversations and AI audit metadata?

**Non-negotiable boundary:** this roadmap is implemented on `cloudflare-migration` and Preview only. `main` and Production remain untouched.
