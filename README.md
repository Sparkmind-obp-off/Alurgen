# Alurgen

**AI & Automation · Knowledge, Workflows & Agents**

Alurgen is an independent AI and automation implementation business. It helps organizations make internal knowledge usable and automate repeatable work with traceable, controllable AI systems.

## Product direction

Start with practical business outcomes: trusted document knowledge and approved workflow automation.

### MVP scope
- Organization workspaces and controlled document collections
- Document ingestion for common text-based formats
- Search and question answering over approved company documents
- Answers with source references, document names, and relevant excerpts
- Access controls carried through retrieval
- Human feedback and answer-quality review
- Workflow builder for defined triggers, steps, conditions, and approvals
- Execution history, audit events, retry/error visibility, and manual pause/kill switch
- Provider configuration with BYOK; no model provider enabled by default

### Later, after the core is reliable
- OCR and richer PDF / office document extraction
- More connectors for drives, email, chat, CRM and business systems
- Reusable agent templates and tool permissions
- Scheduled workflows, webhooks and event-driven integrations
- Evaluation datasets, usage controls, and operational analytics

## Engineering principles
- Cloudflare-first deployment target: Workers, D1, R2 and Pages where appropriate.
- TypeScript-first, modular provider and connector adapters.
- Retrieval must respect document permissions; every grounded answer must expose sources.
- AI output is advisory unless an explicitly approved workflow authorizes an action.
- External side effects require scoped permissions, audit logging, and configurable human approval.
- BYOK/provider adapters; no paid services, paid actors, prepaid credits, or external commitments without explicit owner approval.
- No GitHub Actions / CI-CD by default. Prefer documented manual Wrangler deployment.
- Production database migrations and production deployment require explicit owner approval.
- Secrets are supplied through environment bindings / Wrangler secrets; never commit credentials.

## Initial delivery sequence
1. Product specification, threat model, data model, and acceptance criteria.
2. Minimal workspace shell, document storage, and ingestion pipeline.
3. Permission-aware retrieval with citations to source documents.
4. Workflow definitions, approval gates, execution logs, and kill switch.
5. Provider adapters, tests, evaluation fixtures, and deployment runbook.
6. Production readiness review; deploy only after owner approval.

## Status
Repository initialized. No application functionality or production deployment is claimed yet.