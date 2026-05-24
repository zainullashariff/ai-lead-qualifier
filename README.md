# AI Lead Qualifier

AI-powered lead qualification and CRM automation workflow built using n8n and OpenAI.

---

# What It Does

This workflow automatically:
- receives incoming lead submissions
- analyzes lead quality using AI
- generates sales prioritization recommendations
- stores results inside Google Sheets

The goal was to simulate a lightweight AI-powered sales operations workflow.

---

# Workflow Architecture

Webhook Intake
↓
OpenAI Lead Analysis
↓
Google Sheets CRM Logging

---

# Features

- Webhook-based lead intake
- AI lead scoring
- Automated lead summaries
- Sales prioritization recommendations
- Google Sheets CRM logging
- Timestamp tracking

---

# Example Workflow

Incoming lead:

```json
{
  "name": "Acme Corp",
  "budget": "50000",
  "message": "Looking for enterprise AI automation"
}
```

AI automatically:
- scores the lead
- summarizes intent
- recommends prioritization
- stores everything in CRM

---

# Stack Used

- n8n
- OpenAI
- Google Sheets
- Webhooks

---

# Why I Built This

I wanted to explore how AI can improve operational workflows beyond chat interfaces.

Instead of building a simple chatbot, I focused on:
- workflow orchestration
- automation
- AI-assisted operations
- practical business tooling

---

# Future Improvements

- Slack notifications for high-priority leads
- CRM integrations (HubSpot/Salesforce)
- lead enrichment APIs
- duplicate detection
- multi-stage qualification
- dashboard analytics

---

# Screenshots

## Workflow

(Add workflow screenshot here)

## CRM Logging

(Add CRM screenshot here)

---

# Author

Zainulla Shariff