# 🤖 Automorrah

*Automate Smarter. Scale Faster.*

---

## 🌟 Overview

**Automorrah** is a demo project showcasing how AI and automation platforms can streamline workflows in a lean startup environment.

It simulates a **customer support pipeline** where inquiries are:

1. Captured from forms/emails.
2. Classified & scored by an AI model.
3. Logged into a database (Airtable/Sheets/Notion).
4. Routed to the right Slack channel.
5. Auto-replied if confidence is high.
6. Summarized into daily reports.

The project demonstrates **end-to-end automation** with a focus on:

* AI-powered classification & draft replies.
* Multi-tool integration.
* Measurable impact via dashboards.
* Startup-friendly, lean tech stack.

---

## 🚀 Features  

- ✅ **Smart Intake & Classification** – AI sorts tickets into Billing, Technical, Sales, or General.  
- ✅ **AI-Generated Draft Replies** – Fast, professional responses with confidence scoring.  
- ✅ **Automated Workflow Routing** – Log tickets, notify Slack, escalate high-priority cases.  
- ✅ **Knowledge Base Integration** – Pull answers from Notion/Airtable FAQ entries.  
- ✅ **Reporting & Dashboards** – Daily summaries via Google Sheets + Data Studio.  
- ✅ **Security & Scalability** – Role-based access, audit logs, API-first design.  


---

## 🛠 Tech Stack

* **Automation:** n8n (self-hosted)
* **AI / NLP:** Ollama (local LLM, e.g., Mistral or LLaMA2)
* **Data Tools:** Airtable, Notion, Google Sheets
* **Collaboration:** Slack (notifications), Gmail (optional auto-replies)
* **Reporting:** Google Sheets + Google Data Studio

---

## 📂 Project Structure

```
automorrah/
│
├── workflows/           # n8n workflow exports
├── prompts/             # AI prompt templates
├── docs/                # Architecture, demo script, setup instructions
├── data/                # Sample tickets & summaries
└── README.md            # Portfolio landing page
```

---

## 📊 Architecture Diagram

![Architecture](docs/architecture_diagram.png)

*(Google Form → n8n → AI (Ollama) → Airtable/Sheets → Slack/Gmail → Reports)*

---

## 🎬 Demo Script

1. **Submit a ticket** via Google Form (e.g., “I was charged twice last month”).
2. **n8n triggers**: sends message to AI for classification + draft reply.
3. **Ticket logged** into Google Sheet/Airtable with metadata.
4. **Slack notification** posts summary + AI draft.
5. If high confidence → **auto-reply** sent.
6. **Daily summary** generated in Google Sheets with KPIs.

---

## 📸 Screenshots

* ✅ Slack Notification Example
* ✅ Google Sheet Ticket Log
* ✅ Daily Summary Dashboard

*(See [`docs/screenshots/`](docs/screenshots/) for visuals.)*

---

## 🔮 Why Automorrah?

This project demonstrates expertise in:

* **Automation platforms** (n8n, Zapier, Make).
* **AI integrations** (LLMs, LangChain-style pipelines).
* **Startup-ready workflows** (lean, fast, scalable).
* **Data-driven impact** (dashboards, KPIs).

It’s both a **technical case study** and a **portfolio showcase** for automation & AI integration skills.

---

📌 *Demo built as part of a portfolio project. Automorrah is not a commercial product.*
