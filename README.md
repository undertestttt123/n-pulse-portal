# N-Pulse-AI — Municipal Infrastructure Reporting & Triage System

An end-to-end municipal infrastructure reporting and employee triage platform combining a web portal (`index.html`, `dashboard.html`, `login.html`, `report-details.html`) with modular **n8n** automation workflows, **Supabase** (Database, Auth, and Storage), **Pinecone** RAG, **Google Sheets**, and **Gmail**.

## Key Capabilities & Architecture

- **Citizen Intake & AI Triage:** Public reporting form with field and Jordanian phone/email validation, tracking ID generation, and RAG-assisted AI classification (suggesting department, priority, and Arabic summary while keeping final decisions under human review).
- **Role & Department Access Control:** Employee authentication via Supabase tokens, department ownership checks, and input validation before updating report status (`Pending`, `In Progress`, `Resolved`) and staff replies.
- **Multi-Channel Persistence & Alerts:** Persists reports and uploaded issue images across Supabase and Google Sheets backups, while sending automated confirmation and status-update notifications via Gmail.

## Automation Workflows (`/Workflows`)

1. **`01 N-Pulse Citizen Report.json` (Citizen Report Intake & AI Classification):** Captures citizen issue reports via a public form, validates inputs and generates a unique tracking ID (`ISS-...`), classifies department/priority/summary using an AI Agent backed by OpenAI and Pinecone RAG, uploads optional images to Supabase Storage (`report-images`), saves records to Supabase (`reports`) and Google Sheets, and sends an RTL confirmation email.
2. **`02 N-Pulse-SCRM.json` (Employee Report Update API):** Handles authenticated employee updates (`POST /webhook/employee-report-update`) by verifying the Supabase session token, checking employee/report department matching, validating status and reply length, updating Supabase and Google Sheets, and emailing status updates to the citizen.
3. **`03 N-Pulse - New Report Alert.json` (New Report Staff Notification):** Triggered on new report creation (`POST /webhook/new-report`) to invoke the launcher endpoint, look up the assigned department employee (`department_id`), and email full report and citizen details.

## Repository Structure

- `index.html`, `login.html`, `dashboard.html`, `report-details.html`, `app.js`, `styles.css` — Citizen and employee web portal interfaces and client logic.
- `Workflows/` — Exported `n8n` workflow definitions (`.json`).
- `screenshots/` — Visual snapshots of the `n8n` workflows.
