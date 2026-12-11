
# CORE – Crisis Operations Response Engine 🚨🤖

**CORE (Crisis Operations Response Engine)** is an AI-driven automation architecture designed to resolve information chaos and operational delays during natural disasters and large-scale emergencies. Developed as a collaborative team project, CORE was officially presented at the **14th Young İZİKAD Entrepreneurship Competition (14. Genç İZİKAD Girişimcilik Yarışması)**.

---

## 🎯 Problem & Motivation
During critical emergencies (such as earthquakes, floods, or fires), emergency hotlines and digital channels are flooded with thousands of unstructured messages. Manual sorting leads to severe bottlenecks, causing life-threatening situations to be delayed by non-urgent logistical requests during the crucial **"Golden Hours."**

## 💡 How It Works (System Architecture)
CORE combines workflow automation with semantic artificial intelligence to process, classify, and route incoming crisis reports in real time:

1. **Data Ingestion (Webhooks):** Unstructured citizen messages are captured simultaneously through automated webhook triggers without system overload.
2. **Semantic Urgency Classification (Google Gemini AI):** Unlike basic keyword filters, CORE uses Google Gemini AI to analyze the context of each message, categorizing reports into:
   * **`VITAL`:** Life-threatening emergencies requiring immediate intervention.
   * **`HELP`:** Logistical, equipment, or supply requests.
3. **Structured Data Extraction:** The AI engine parses messy text into clean JSON data packets containing exact locations, coordinates, and contact details.
4. **Intelligent Routing (n8n Switch Nodes):** 
   * **`VITAL` alerts** are instantly pushed via the **Telegram Bot API** directly to field rescue teams for rapid dispatch.
   * **`HELP` requests** are automatically logged into **Google Sheets** to maintain an organized, real-time inventory for coordinators.

---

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
