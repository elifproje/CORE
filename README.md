<img width="1024" height="1536" alt="ChatGPT Image 12 Oca 2026 21_01_06" src="https://github.com/user-attachments/assets/a7d88461-1f09-4fe7-9875-53cba0ef4843" />

# CORE – Crisis Operations Response Engine 🚨🤖

**CORE (Crisis Operations Response Engine)** is an AI-driven automation architecture designed to resolve information chaos and operational delays during natural disasters and large-scale emergencies. Developed as a collaborative team project, CORE was officially presented at the **14th Young İZİKAD Entrepreneurship Competition (14. Genç İZİKAD Girişimcilik Yarışması)**.

---

## 🎯 Problem & Motivation
During critical emergencies (such as earthquakes, floods, or fires), emergency hotlines and digital channels are flooded with thousands of unstructured messages. Manual sorting leads to severe bottlenecks, causing life-threatening situations to be delayed by non-urgent logistical requests during the crucial **"Golden Hours."**

## 💡 How It Works (System Architecture)
In the CORE project, we implement our solution through five integrated technical layers to transform unstructured emergency reports into actionable field intelligence:

### 1. Autonomous Data Ingestion Layer (`Webhooking`)
* **Mechanism:** Utilizes **n8n Webhook** technology as the primary gateway to the system.
* **Function:** Captures raw, real-time data coming from web interfaces, mobile applications, or IoT devices via structured query parameters (e.g., `?message`, `?location`, and `?phone`) without manual intervention.

### 2. Cognitive Analysis & Semantic Classification (`AI Engine`)
* **Mechanism:** Integrates the **Google Gemini Pro (LLM) API** powered by custom **Prompt Engineering** techniques.
* **Function:** Analyzes the semantic context of incoming unstructured text, extracts precise location details, and classifies urgency levels into two primary categories:
  * **`VITAL`:** Life-threatening emergencies requiring immediate intervention.
  * **`HELP`:** Non-critical logistical, supply, or infrastructure support requests.

### 3. Dynamic Decision Routing (`Switch Logic`)
* **Mechanism:** Processes the structured JSON output from the AI engine through an **n8n Switch Node**.
* **Function:** Acts as a logical traffic controller—routing critical `VITAL` incidents (collapsed buildings, fires, medical emergencies) to the instant alert pipeline, while directing operational `HELP` data (power outages, supply requests) to the database pipeline.

### 4. Instant Response & Notification Protocol (`Telegram Integration`)
* **Mechanism:** Connects to the **Telegram Bot API**.
* **Function:** Dispatches automated push notifications containing real-time coordinates, contact numbers, and AI-generated situation summaries directly to closed channels monitored by search-and-rescue teams—achieving significantly faster delivery than traditional SMS or email alerts.

### 5. Digital Inventory & Archiving (`Google Sheets API`)
* **Mechanism:** Executes real-time **`Append Row`** operations via the **Google Sheets API**.
* **Function:** Logs logistical requests and technical fault reports (flooding, gas leaks, power outages) into a centralized, structured spreadsheet, providing coordinators with a filterable and analyzable crisis inventory.
---

<img width="350" height="500" alt="ChatGPT Image 12 Oca 2026 21_01_06" src="https://github.com/user-attachments/assets/ec496aea-ac4c-42b6-85bc-cb3a62fa2c7e" />

## 🛠️ Tech Stack
* **Workflow Automation:** n8n (Webhooks, Switch Nodes, API Orchestration)
* **Artificial Intelligence:** Google Gemini API (Semantic Analysis & Entity Extraction)
* **Instant Field Notification:** Telegram Bot API
* **Database & Inventory Tracking:** Google Sheets API
* **Data Format:** JSON

---

## 🚀 Key Differentiators
* **Context-Aware Triage:** Understands human urgency rather than relying on rigid keywords.
* **Parallel Scalability:** Capable of processing high volumes of concurrent reports without manual intervention.
* **Modular & Adaptive:** Easily adaptable for different crisis scenarios, including urban disasters, industrial emergencies, and NGO relief operations.

---

## 🏆 Competition & Team Contribution
This project was developed as part of a team effort for the **14th Young İZİKAD Entrepreneurship Competition**. My primary contributions focused on designing the **n8n automation workflows**, integrating **Google Gemini AI** for smart urgency classification, configuring **Telegram and Google Sheets API** connections, and troubleshooting system architecture bottlenecks during development.
