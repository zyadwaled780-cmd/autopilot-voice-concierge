# PDD — AutoPilot Voice Concierge for SMEs

## 1. Product idea
A website for a small/medium business with an AI voice concierge. The customer clicks “Call us”, speaks in Arabic over the internet, and the AI answers from the business knowledge base (RAG), guides the customer to the right department/product page, creates a quote request in Odoo, or transfers to a human.

First demo business: a fictional construction-materials company selling steel, paints, tools, and delivery services. All demo data is fictional and replaceable.

## 2. Problem
Customers get lost in product catalogs, call staff for repetitive questions, and leave without finding the right product or requesting a quote. Small businesses cannot staff a knowledgeable receptionist all day.

## 3. Users
- Customer: wants a product, price guidance, availability, delivery info, or a quote.
- Sales employee: receives qualified quote requests with a conversation summary.
- Business owner/admin: updates products, services, policies, and sees conversation analytics.

## 4. Core experience
1. Customer opens the website and sees departments: Steel, Paints, Tools, Services.
2. Customer clicks the call button and allows microphone access.
3. AI greets in Egyptian Arabic and asks what they need.
4. Customer speaks naturally; AI can be interrupted.
5. AI answers only from approved business data, opens the relevant page/section, and highlights products.
6. If the customer wants a quote, AI collects name, phone, product, quantity, and city, confirms them, then creates an Odoo CRM lead/quote request.
7. If confidence is low, data is missing, or the customer asks for a human, AI transfers with a summary.
8. Text chat uses the same brain and knowledge base as voice.

## 5. Demo scope
Included:
- Arabic-first responsive website with fictional catalog.
- Voice call in browser (WebRTC-style experience) and text chat fallback.
- RAG over products, services, FAQs, delivery and return policies.
- Navigation actions: open department, open product, compare two products.
- Quote request creation in Odoo Community.
- Human handoff state with summary.
- Admin view: conversations, unanswered questions, quote requests.
- Test set of Arabic questions.

Excluded from first demo:
- Real phone number / PSTN calls.
- WhatsApp official API.
- Online payment.
- Multi-company tenancy and subscriptions.
- Real customer data.

## 6. Success metrics
- Correct department/product guidance rate.
- Correct answers from knowledge base; zero invented prices.
- Quote requests created completely and without duplicates.
- Average voice response latency on the demo machine.
- Percentage of conversations resolved without human help.
- Unanswered questions captured for knowledge-base improvement.

## 7. Phases
Phase 1: Website + catalog + text chat RAG.
Phase 2: Browser voice call (speech in, speech out, interruption).
Phase 3: Navigation actions + Odoo quote requests.
Phase 4: Human handoff + admin analytics + hardening/tests.
