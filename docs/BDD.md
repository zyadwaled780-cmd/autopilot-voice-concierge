# BDD — AutoPilot Voice Concierge

## Feature: Customer calls the business from the website
Scenario: Greeting and department guidance
  Given the customer is on the company website
  When they click the call button and allow the microphone
  Then the AI greets them in Egyptian Arabic
  And asks whether they need steel, paints, tools, or services

Scenario: Product question answered from knowledge base
  Given the catalog contains interior wall paints
  When the customer says "عايز بوية للحوائط الداخلية"
  Then the AI names suitable options from the catalog only
  And opens the paints department on screen
  And highlights the mentioned products

Scenario: Unknown price is never invented
  Given a product has no approved price in the knowledge base
  When the customer asks its price
  Then the AI says the price is not confirmed
  And offers a quote request or a human employee

Scenario: Quote request created in Odoo
  Given the customer wants a quote for a product and quantity
  When the AI collects name, phone, product, quantity, and city
  And reads the details back for confirmation
  Then a CRM lead is created in Odoo once, without duplicates
  And the customer receives a confirmation

Scenario: Human handoff
  Given the customer says "عايز أكلم موظف"
  When the AI detects the request
  Then it transfers the conversation to a human queue
  And attaches a summary of what the customer asked

Scenario: Customer interrupts the AI
  Given the AI is speaking
  When the customer starts speaking
  Then the AI stops speaking and listens

Scenario: Text chat shares the same brain
  Given the customer prefers typing
  When they ask the same product question in chat
  Then they receive the same knowledge-based answer and navigation action
