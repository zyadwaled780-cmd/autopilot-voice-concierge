# Antigravity Prompt — AutoPilot Voice Concierge (phased)

You are building a demo project called AutoPilot Voice Concierge for SMEs.
Read PDD.md, SDD.md, and BDD.md in this folder first and follow them.

Rules:
- Work in phases. Finish and verify one phase, report what works, then stop and wait for my approval before the next phase.
- Free/local tools only: Docker Compose, Odoo Community, n8n or a small backend, Ollama, Postgres + pgvector, faster-whisper, bge-m3 embeddings.
- Arabic-first RTL UI, Egyptian Arabic conversation.
- Demo business: fictional construction-materials company (steel, paints, tools, delivery). Clearly fictional data.
- Never invent prices/stock: answers must come from the seeded knowledge base with sources.
- No real secrets in code or Git. Use .env.example only.
- Keep the architecture simple enough for one developer to run with one Docker Compose command.

Phase 1 — Website + catalog + text RAG chat
- Responsive Arabic website: home, departments, products, services, product detail.
- Seed fictional catalog and FAQs/policies.
- Ingest knowledge base into Postgres + pgvector with bge-m3.
- Text chat that answers from RAG, cites sources internally, and can navigate the UI to a department/product.
- Arabic test questions with expected results; run them and report pass/fail.

Phase 2 — Browser voice call
- Call button with microphone permission, live transcript, mute/end.
- Streaming speech-to-text (faster-whisper), Arabic TTS reply, barge-in interruption.
- Same conversation brain as text chat.
- Measure and report latency per stage.

Phase 3 — Actions + Odoo
- Quote flow: collect name, phone, product, quantity, city; confirm aloud; create Odoo CRM lead once (idempotency).
- Navigation actions from voice: open department/product, compare products.
- Failure handling: Odoo down → save request locally and retry, tell the customer honestly.

Phase 4 — Handoff + admin + hardening
- Human handoff queue with conversation summary.
- Admin page: conversations, outcomes, unanswered questions, quote requests, latency.
- Final test pass against every BDD scenario; README with run instructions.

Start with Phase 1 only.
