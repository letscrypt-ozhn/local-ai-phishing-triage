# 🛡️ Local AI Phishing Triage (n8n + Ollama)

> 🇩🇪 [Deutsche Version lesen](README.de.md)

A locally running end-to-end workflow for automated pre-screening and classification of suspicious emails. Built as a practical SOC / first-level support prototype where sensitive email data never leaves the local environment.

## 🎯 Project Goal & Architecture

In IT support and Security Operations Centers (SOC), manually triaging suspicious emails takes up valuable time. At the same time, internal emails often cannot be sent to external cloud AI APIs due to privacy and compliance requirements.

This prototype addresses that challenge with a fully local pipeline:

1. **Frontend (`phishing-demo.html`):** A lightweight HTML/JS test interface that sends sender and email content via `POST` request to the local n8n webhook (`/webhook/phishing-triage`), including sample cases for phishing and legitimate emails.
2. **Pre-Processing (n8n JavaScript Node):** Extracts technical indicators upfront, such as URLs, raw IP addresses, known URL shorteners, and urgency patterns.
3. **Local AI Assessment (Ollama / `mistral-nemo:12b`):** An n8n AI Agent evaluates the email based on its content and pre-extracted indicators, structured into risk level (`Niedrig` / `Mittel` / `Hoch`), detected indicators, and recommended action.
4. **Automated Routing (n8n `If` Node):**
   * **Risk level `Hoch`:** Marked red in the dashboard (`BLOCKIERT`) and routed to **«Phishing blockiert (Quarantäne)»**.
   * **Not `Hoch`:** Confirmed green in the dashboard (`FREIGEGEBEN`) and routed through **«E-Mail freigegeben»**.

## 🛠️ Tech Stack

* **Workflow Orchestration:** n8n (Self-Hosted)
* **Local LLM Inference:** Ollama running `mistral-nemo:12b`
* **Frontend / Demo UI:** HTML, CSS, JavaScript
* **Pre-Filtering:** JavaScript (regex-based IOC extraction)

## 🚀 Local Setup & Usage

### Prerequisites
* [Ollama](https://ollama.com/) installed with the model pulled:
  `ollama pull mistral-nemo:12b`
* A running [n8n](https://n8n.io/) instance (e.g., locally on port `5678`).

### Installation
1. Clone or download the repository.
2. Create a new workflow in n8n, open the top-right menu (`...`), select **Import from File**, and import `phishing_triage_agent.json`.
3. Configure your local Ollama connection / base URL in the **Ollama Chat Model** node and verify `mistral-nemo:12b`.
4. Save the workflow and activate it via **Publish** in the top-right corner.
5. Open `phishing-demo.html` in your browser and run one of the sample cases.

## 💡 Context
This project was built alongside my Business Information Systems studies (Wirtschaftsinformatik HF at kv pro) and hands-on learning in cybersecurity, SOC workflows, and AI-assisted automation.
