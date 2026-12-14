# SDD — AutoPilot Voice Concierge for SMEs

## 1. Architecture
Browser (website + voice widget)
→ Voice session service (WebRTC / WebSocket audio streaming)
→ Speech-to-text (faster-whisper, Arabic)
→ Conversation orchestrator (n8n or small backend service)
→ Intent + entity extraction (local LLM via Ollama)
→ RAG search (Postgres + pgvector, bge-m3 embeddings)
→ Action layer (navigate UI, create Odoo lead, handoff)
→ Text-to-speech (Arabic voice)
→ Browser playback + UI navigation events

Supporting services: Odoo Community (CRM/Sales), Postgres, Docker Compose, GitHub.

## 2. Components
### Frontend
- Arabic RTL website, departments/products/services, product detail.
- Call button, microphone permission state, live transcript, mute/end call.
- Receives navigation events: open_department, open_product, highlight_products, show_quote_form.
- Text chat panel sharing the same session API.

### Voice service
- Streams microphone audio; detects speech start/end; supports barge-in (customer interrupts AI).
- Sends partial/final transcripts; receives streamed reply text/audio.
- Keeps latency budget visible in logs.

### Conversation orchestrator
- Maintains session state: customer, intent, entities, last products, quote draft.
- Routes: answer_from_rag, navigate, collect_quote, create_odoo_lead, handoff, clarify.
- Never invents price/availability; if RAG has no approved answer, says so and offers handoff.

### RAG knowledge base
- Sources: products, services, FAQs, policies. Each chunk carries source_id, department, product_id, updated_at.
- Ingestion pipeline: clean → chunk → embed (bge-m3) → store in pgvector.
- Retrieval returns top chunks with scores; low score triggers clarification/handoff.

### Odoo integration
- Create CRM lead / quote request via Odoo API.
- Idempotency key per session+quote to prevent duplicates.
- Store conversation summary and requested items on the lead.

### Admin
- Conversations list, transcript, outcome, unanswered questions, quote requests, latency.

## 3. Data contracts
Customer turn:
```json
{"session_id":"s1","channel":"voice","text":"عايز بوية حوائط داخلية","language":"ar-EG"}
```
Assistant turn:
```json
{
  "session_id":"s1",
  "reply_text":"عندنا 3 أنواع مناسبة للحوائط الداخلية. هوريك قسم البويات دلوقتي.",
  "intent":"product_search",
  "entities":{"department":"paints","use_case":"interior_walls"},
  "confidence":0.92,
  "ui_action":{"type":"open_department","department_id":"paints"},
  "business_action":null,
  "needs_human":false,
  "sources":["product:paint-01","faq:paints-03"]
}
```

## 4. Local AI choices
- Ollama for local LLM API; small Arabic-capable model sized to the machine (Qwen family preferred for Arabic).
- bge-m3 embeddings for Arabic retrieval.
- faster-whisper for Arabic speech-to-text.
- Arabic TTS with a natural voice; evaluate quality/latency before locking.
- GPT4All/Bionic-style tools are for model experimentation only, not the production path.

## 5. Safety and quality rules
- Answer only from retrieved approved data for prices, stock, policies.
- Confirm quote details aloud before creating the Odoo record.
- Collect minimum personal data; never log secrets; .env excluded from Git.
- Human handoff on: explicit request, anger, low confidence, missing data, complaint.
- Every answer stores sources for audit.

## 6. Deployment (demo)
Docker Compose services: web, voice, orchestrator/n8n, postgres+pgvector, ollama, odoo.
One command starts the demo; seed script loads fictional catalog and knowledge base.

## 7. Testing
- Arabic question set with expected intent/department/source.
- Voice tests: interruption, silence, unclear speech, dialect phrases.
- Odoo tests: lead creation, duplicate prevention, failure retry.
- Latency measurement per stage.
