# Automation Portfolio JUAN GARZON — n8n Workflows & Internal Tools

A collection of real-world automation projects built with n8n, JavaScript, and integrations across Slack, Notion, Google Drive, and multiple financial data sources.

---

## 🧾 Workflow 1 — Automated Invoice Generation Pipeline

### Problem
Every month, the finance team had to manually pull transaction data from multiple sources (USA deposits/withdrawals, EU operations, Colombia, Blockchain, Lyra), apply exchange rates, format everything into a spreadsheet, and notify the team — a process that took several hours and was error-prone.

### Solution
A fully automated n8n workflow that:
1. Fetches the current **exchange rate** automatically
2. Queries transaction data from **multiple regional databases** in parallel (USA deposits, USA withdrawals, USA commissions, EU reimbursements, EU deposits, Lyra deposits, Colombia withdrawals, Blockchain deposits)
3. Normalizes and appends each dataset to the corresponding sheet in a **Google Sheets template** (copied fresh each run via Google Drive)
4. **Merges** all data streams and sends a **Slack notification** with the generated file link — waiting for human confirmation before triggering the final review sub-workflow
5. Calls a **sub-workflow** to finalize the file and notify the accountant

### Stack
`n8n` · `PostgreSQL (executeQuery)` · `Google Drive` · `Google Sheets` · `Slack` · `JavaScript (Code nodes)` · `Sub-workflows`

### Result
Manual invoice preparation time reduced from several hours to minutes. Team receives a Slack message with a direct link to the ready-to-review file.

![Invoice Pipeline](./Flujo%20N8N%20facturacion.png)


---

## 🏦 Workflow 2 — Multi-Bank File Normalization for Reconciliation

### Problem
The reconciliation team received transaction files from 4 different sources — **Banco Coopcentral**, **Banco de Bogotá**, **Coink**, and an internal database — each with completely different formats: different column names, date formats, number formats, and irrelevant text rows embedded in the Excel files. Cleaning and standardizing all files manually took ~3 days per reconciliation cycle.

### Solution
A scheduled n8n workflow with 4 parallel pipelines (one per bank/source) that:
1. **Searches Google Drive** for the latest file from each source
2. **Downloads** each file
3. **Extracts** raw data (CSV or XLS depending on source)
4. Runs **custom JavaScript** to normalize: dates, column names, numeric formats, and strips irrelevant text rows
5. **Converts** to a clean XLSX
6. **Uploads** the normalized file back to Google Drive in the correct folder
7. **Moves** the original to an archive folder

These clean files feed directly into a **reconciliation dashboard** that matches transactions across sources with configurable tolerance rules.

### Stack
`n8n` · `Google Drive` · `JavaScript (Code nodes)` · `Extract from File (CSV/XLS)` · `Convert to XLSX` · `Schedule Trigger`

### Result
| Before | After |
|--------|-------|
| ~3 days to normalize all files manually | Minutes (fully automated) |
| Full reconciliation cycle: weeks | Full reconciliation cycle: hours |

![Bank Normalization Pipeline](./Flujo%20N8N%20Formateo%20bancos.png)


---

## 🎫 Workflow 3 — Slack-to-Notion Ticket Router

### Problem
The operations team received ~120 support tickets per day across 4 departments (Operations, Compliance, Tech, Design/Growth) all mixed in a single Slack channel. Manually routing each ticket to the correct Notion database caused delays and tickets falling through the cracks.

### Solution
An event-driven n8n workflow that:
1. **Listens** to a Slack channel via trigger
2. **Filters** only relevant messages
3. **Extracts** message content and generates a Slack URL for traceability
4. Uses a **Switch node** to classify the ticket by department (operations, compliance, tech, design-growth)
5. Creates a **Notion database page** in the correct department board
6. For Tech tickets: also checks the **current sprint week** and assigns to the right sprint page
7. **Confirms** back to Slack that the ticket was created

### Stack
`n8n` · `Slack (Trigger + Post message)` · `Notion (Create database page + GetAll)` · `JavaScript (Code nodes)` · `Switch (Rules mode)`

### Result
~120 tickets/day automatically classified and routed with zero manual intervention. Full traceability from Slack message to Notion ticket.

![Slack Ticket Router](./Flujo%20N8N%20tickets.png)

---

## 📊 Operational Dashboards — Operations & Compliance

Beyond workflow automation, I have built internal dashboards for Operations and Compliance teams that eliminate long, repetitive manual tasks.

These dashboards allow complex actions to be executed with a single click — such as generating new authentication links, monetizing, compensating, or dispersing funds — because they are directly integrated on the backend with the platforms and technologies used to carry out each process.

What previously required multiple manual steps, access to different systems, and several minutes of execution is now handled from a single centralized interface.
