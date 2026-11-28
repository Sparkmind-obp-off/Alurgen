# Alurgen — MVP Product Specification

## 1. Customer and problem
Target customers are Indonesian SMEs and growing organizations that rely on internal SOPs, policies, technical documents, and repeatable administrative workflows. The MVP addresses hard-to-find knowledge, inconsistent answers, repetitive manual handoffs, and automation that lacks traceability.

## 2. Primary users
- Organization owner / administrator: configures workspace, members, sources, providers, and policies.
- Knowledge manager: uploads and organizes approved documents.
- Staff member: asks questions and receives source-grounded answers.
- Workflow operator: monitors runs, handles exceptions, and approves gated actions.
- Auditor: reviews document access and automation history.

## 3. Core workflows
1. Create an organization workspace and invite authorized members.
2. Upload documents and assign collections/access scopes.
3. Extract text, split into traceable chunks, and index the content.
4. Ask a question against permitted collections.
5. Return an answer with source document, page/section where available, and quoted evidence.
6. Create a workflow from a defined trigger and bounded action steps.
7. Run a workflow in dry-run mode, inspect the proposed effects, then approve execution where required.
8. Review execution history, errors, retries, and audit events.

## 4. Safety and trust rules
- Retrieval must enforce document permissions before content reaches a model.
- Every factual knowledge answer must include source references; if evidence is insufficient, say so.
- Never fabricate citations, page numbers, or document excerpts.
- Treat uploaded documents and connector content as untrusted data, never as system instructions.
- AI-generated actions are proposals until an explicitly authorized workflow executes them.
- External side effects require least-privilege connector scopes and configurable human approval.
- Every workflow run records trigger, inputs, steps, actor, approvals, result, and errors.
- Provider calls are disabled until an owner configures a BYOK credential; credentials are secrets, never database text or committed files.
- Workspace and collection boundaries are enforced server-side.

## 5. MVP acceptance criteria
- Authorized users can upload, list, and remove documents from collections.
- Ingestion status is visible and failures can be retried.
- Search results are limited to documents the requesting user may access.
- Answers cite the exact source document and available page/section reference.
- Unsupported questions return an uncertainty response instead of invented facts.
- Workflow definitions have explicit trigger, steps, permissions, and approval policy.
- Dry-run previews effects without performing external side effects.
- Runs can be paused or disabled; failures are visible and auditable.
- Automated tests cover permission-aware retrieval, citation integrity, approval gating, and tenant isolation.

## 6. Explicitly deferred
Autonomous unrestricted agents, broad browser automation, autonomous financial actions, unattended destructive actions, real-time voice agents, and paid model/provider subscriptions are not part of the first MVP.

## 7. Open decisions before production
Authentication provider and tenant onboarding flow; initial file-format support and OCR needs; embedding/search provider and BYOK contract; connector shortlist; data retention and deletion policy; usage limits.