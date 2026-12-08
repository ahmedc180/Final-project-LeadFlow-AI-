<div align="center">

# 🚀 LeadFlow AI — Autonomous B2B Lead Generation & Outreach Engine

**End-to-end multi-agent revenue pipeline built with n8n, Groq, Gemini, Airtable, Gmail & Slack.**

[![Live Portfolio](https://img.shields.io/badge/Live_Demo-GitHub_Pages-10b981?style=for-the-badge&logo=github)](https://adhmabass.github.io/LeadFlow-AI-B2B-Outreach/)
[![Live Portfolio](https://img.shields.io/badge/Live_Demo-GitHub_Pages-10b981?style=for-the-badge&logo=github)](https://ahmedc180.github.io/Final-project-LeadFlow-AI-/)[![Guardrails](https://img.shields.io/badge/Safety-3_Production_Guardrails-8b5cf6?style=for-the-badge)](#production-guardrails)

</div>

---

## 💡 Overview

**LeadFlow AI** automates the entire B2B outbound sales lifecycle—from multi-channel lead capture and website scraping to AI-powered ICP scoring, hyper-personalized email sequences, and safe inbox reply handling.

Instead of a single monolithic flow, the system is engineered into **6 modular n8n workflows** with strict concurrency isolation, token cost tracking, deterministic opt-out suppression, and centralized error alerting.

---

## 🏗️ Architecture (6 Workflows)

---

## 🖼️ Workflow Diagrams

| WF 1: Lead Intake & Scoring | WF 2: B2B Outreach - Routing |
| :---: | :---: |
| ![WF 1](WF1.png) | ![WF 2](WF2.png) |

| WF 3: Reply Agent (V1) & Report | WF 4: Reply Agent (V2) |
| :---: | :---: |
| ![WF 3](WF3.png) | ![WF 4](WF4.png) |

| WF 5: Log AI Cost | WF 6: Global Error Handler |
| :---: | :---: |
| ![WF 5](WF5.png) | ![WF 6](WF6.png) |

| # | Workflow Name | Trigger | Core Responsibility |
| :--- | :--- | :--- | :--- |
| **1** | **Lead Intake & Scoring** | Webhook / Form / CSV | Validates leads, checks `Suppression_List` & duplicates, scrapes company websites, and scores ICP fit (`0–100`) using **Gemini**. |
| **2** | **B2B Outreach - Routing** | Hourly & 6-Hour Cron | Enforces daily sending limits, drafts & reviews personalized cold emails + follow-ups via **Groq**, and halts immediately on reply. |
| **3** | **Email Reply Agent (V1) & Weekly Report** | Gmail (Every Min) & Weekly Cron | Strips quoted email threads, filters auto-responders, dispatches replies per-item to WF 4, and sends a weekly pipeline digest. |
| **4** | **Email Reply Agent (V2)** | Sub-Workflow Trigger | Prevents multi-lead race conditions, queries the **Google Doc Knowledge Base**, validates drafts, and replies in-thread. |
| **5** | **Log AI Cost** | Sub-Workflow Trigger | Calculates token usage and estimated USD cost per AI call, logging every run into Airtable (`AI_Cost_Log`). |
| **6** | **Global Error Handler** | Error Trigger | Captures runtime failures across all workflows, throttles duplicates, logs to Airtable, and alerts **Slack & Gmail**. |

---

## 🛡️ Production Guardrails

* **Guardrail #1 — Deterministic Suppression:** Regex pre-filtering catches English & Arabic opt-out requests before calling the LLM, logs the address to `Suppression_List`, and blocks all future outreach.
* **Guardrail #2 — Anti-Injection & Reply Cap:** Incoming messages are sandboxed inside `<customer_reply>` XML tags. Prompt injection attempts trigger `injection_suspected`, escalate to Slack, and cap auto-replies at **2 per lead**.
* **Guardrail #3 — Output Validation & KB Grounding:** `Validate Reply` blocks unauthorized URLs or forbidden promises (discounts/refunds), enforces 14% VAT disclosures from the Knowledge Base, and appends mandatory unsubscribe footers.

---

## 🛠️ Tech Stack

* **Orchestration:** n8n (Self-hosted via Docker + ngrok)
* **LLMs:** Groq (`Llama 3.3 70B`) & Google Gemini
* **CRM & Logging:** Airtable (`Leads`, `Rejected_Leads`, `Suppression_List`, `AI_Cost_Log`, `Error_Log`)
* **Channels & Alerts:** Gmail, Slack, Google Docs (RAG Knowledge Base)

---

## ⚡ Quick Setup (Import Cleaned Workflows)

1. Download the sanitized JSON files directly from the [repository root](./).
2. In your n8n instance, create a folder and import workflows **5 & 6 first** (Sub-workflows), followed by **1, 2, 3, and 4**.
3. Create your credentials in n8n (**Airtable**, **Gmail**, **Slack**, **Groq**, **Google Gemini**, **Google Docs**).
4. Replace the `YOUR_ID` placeholders in Airtable & Google Docs nodes with your own Base/Document IDs, link **WF 6** as the Error Workflow in settings, and **Publish**.

---

<div align="center">
  <sub>Built by <strong>Adham Ahmed Abbas</strong> &amp; Team — Applied AI Automation Capstone</sub>
</div>
