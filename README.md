# AutoPilot Voice Concierge for SMEs

AI voice concierge inside a business website. The customer clicks “Call us”, speaks Arabic over the internet, and the AI answers from the business knowledge base (RAG), guides them to the right department/product, creates a quote request in Odoo, or transfers to a human.

First demo: a fictional construction-materials company (steel, paints, tools, delivery).

## Docs
- [Product Design (PDD)](docs/PDD.md)
- [Software Design (SDD)](docs/SDD.md)
- [Behavior Scenarios (BDD)](docs/BDD.md)
- [Solo realistic plan](docs/plan.md)
- [Antigravity phased prompt](prompts/antigravity-prompt.md)

## Phases
1. Website + catalog + text RAG chat
2. Browser voice call
3. Navigation actions + Odoo quote requests
4. Human handoff + admin + hardening

## Stack (free/local first)
Docker Compose · Odoo Community · n8n / small backend · Ollama · Postgres + pgvector · faster-whisper · bge-m3 embeddings

## Status
Planning complete. Phase 1 not started yet.
