# Hemlock Logic — Free n8n Workflow Templates

Production-hardened, self-hosted **n8n** workflow blueprints for B2B document extraction and compliance automation by **Hemlock Logic**.

Every template in this repository is free, MIT-licensed, and built with centralized configuration nodes, deterministic JavaScript rule evaluation, input guardrails, and explicit error handling—ready to import directly into your own n8n Cloud or self-hosted instance.

---

## Vendor COI & ACORD 25 Compliance Templates

All workflows below pair n8n with the official verified `@apify/n8n-nodes-apify` node and our multimodal ACORD 25 extraction Actor, **[`t-williams03/coi-pdf-extractor`](https://apify.com/t-williams03/coi-pdf-extractor)** (transparent Pay-Per-Event pricing at `$0.04/page`; fits within Apify's free `$5/mo` starter credits for testing, with `$0` extraction cost on errored, encrypted, or oversized PDFs).

| Workflow | Trigger & Core Pattern | Required Credentials | Walkthrough |
| :--- | :--- | :--- | :--- |
| **[Vendor COI PDF Intake Form → Google Sheets Tracker](./coi-compliance/vendor-coi-intake-google-sheets/)** | **Form Trigger** → Apify extraction → deterministic JS GL status (`ACTIVE` / `EXPIRING_SOON` / `EXPIRED`) → deduplicated Google Sheets Upsert + confirmation/error screens | Apify, Google Sheets | [3-Min Video](https://youtu.be/rRiTLvgdvbY) |
| **[Weekly COI Expiration & Coverage Alert Bot](./coi-compliance/weekly-coi-expiration-alert-bot/)** | **Schedule Trigger** → Google Sheets batch read + empty-sheet guardrails → Apify extraction (with error routing) → JS compliance audit → Sheets write-back + 3-way Slack alerts | Apify, Google Sheets, Slack | See folder README |
| **[AI Vendor COI Compliance Triage Assistant](./coi-compliance/ai-coi-compliance-triage-assistant/)** | **Chat Trigger** → centralized triage rules → Gemini AI Agent + Apify Tool + deterministic JS Code Tool + Structured Output Parser → 3-way Switch routing + error fallback | Apify, Google Gemini | See folder README |

---

## Quick Start (Import Any Template in ~2 Minutes)

1. Open the template folder above and download its **`workflow.json`** file (or click **Raw → Save As**).
2. In your n8n workspace (Cloud or self-hosted), open a blank workflow and click **`...` → Import from File...**
3. Ensure the verified **`@apify/n8n-nodes-apify`** node is installed, then connect your own credentials on the highlighted nodes.
4. Follow the folder's **`README.md`** (or the on-canvas yellow Overview Sticky Note) to set your spreadsheet/channel pickers and run a quick test with this public sample ACORD 25 PDF:
   ```text
   [https://resources.finalsite.net/images/v1726669885/fultonschoolsorg/xqkoiokt4ksiqjda0mht/SampleCertiticateofInsuranceACORD25.pdf](https://resources.finalsite.net/images/v1726669885/fultonschoolsorg/xqkoiokt4ksiqjda0mht/SampleCertiticateofInsuranceACORD25.pdf)