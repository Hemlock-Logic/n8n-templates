# AI Vendor COI Compliance Triage Assistant

![Workflow Canvas](./canvas.png)

A structured, 15-node **n8n** AI Agent workflow by **Hemlock Logic** that lets operations and compliance teams triage Vendor Certificates of Insurance (ACORD 25 PDFs) directly inside n8n's built-in Chat UI—combining Google Gemini conversation and memory with multimodal PDF extraction and deterministic JavaScript rule evaluation.

* **Workflow File:** [`workflow.json`](./workflow.json)
* **Apify Actor:** [`t-williams03/coi-pdf-extractor`](https://apify.com/t-williams03/coi-pdf-extractor) (`$0.04/page`; fits within Apify's free `$5/mo` starter credits for testing, with `$0` extraction cost on errored, encrypted, or oversized PDFs)
* **All Templates:** [Back to Hemlock Logic Catalog](../../README.md)

---

## How It Works

```text
COI Compliance Chat (Chat Trigger)
  └─▶ Set Triage Rules (Edit Fields)
        └─▶ Has Valid Input? (IF)
              ├─ [False] ─▶ Format Empty Input Reply
              └─ [True]  ─▶ COI Compliance Assistant (AI Agent)
                              │  ├─ Gemini Chat Model
                              │  ├─ Chat Memory (Window Buffer)
                              │  ├─ Extract COI PDF Data (Apify Tool)
                              │  ├─ Evaluate GL Limit & Expiry (JS Code Tool)
                              │  └─ Structured Output Parser (6-Field JSON)
                              ├─ [Error]   ─▶ Format Error Fallback
                              └─ [Success] ─▶ Route Triage Switch
                                                ├─ [FLAG / EXPIRED] ─▶ Format Flagged Triage Reply
                                                ├─ [PASS]           ─▶ Format Clean Triage Reply
                                                └─ [Fallback/Info]  ─▶ Format Info Reply
```

1. **Chat Intake & Input Guardrail:** **`COI Compliance Chat`** loads centralized thresholds from **`Set Triage Rules`** and blocks empty/whitespace messages via **`Has Valid Input?`** → **`Format Empty Input Reply`** before spending model or extraction credits.
2. **Multimodal Extraction (`Extract COI PDF Data`):** Whenever a user pastes a PDF URL, the agent calls `t-williams03/coi-pdf-extractor` via the official verified `@apify/n8n-nodes-apify` tool node to read scanned, rotated, or multi-column ACORD 25 PDFs into flat, strictly typed fields.
3. **Deterministic Rule Evaluation (`Evaluate GL Limit & Expiry`):** A pure JavaScript Code Tool handles all date math and USD limit comparisons against **`Set Triage Rules`** so the LLM never guesses expiration windows or compliance thresholds.
4. **Structured Output & Error Handling:** **`Structured Output Parser`** enforces a strict 6-field JSON contract (`triage_status`, `vendor_name`, `gl_expiration_date`, `gl_occurrence_limit`, `flags`, `chat_reply`), while the agent's error port routes upstream tool/model failures cleanly to **`Format Error Fallback`**.
5. **3-Way Outcome Routing (`Route Triage Switch`):** Routes results to **`Format Flagged Triage Reply`** (`FLAG` / `EXPIRED`), **`Format Clean Triage Reply`** (`PASS`), or **`Format Info Reply`** (`INFO_ONLY` follow-up questions answered from **`Chat Memory`**).

---

## Prerequisites

* **n8n Instance:** n8n Cloud or self-hosted n8n with the verified **`@apify/n8n-nodes-apify`** node installed.
* **Apify Account & API Token:** Free account works to test (`coi-pdf-extractor` uses Pay-Per-Event pricing; broken, encrypted, or oversized PDFs cost `$0`).
* **Google Gemini API Key:** Free Google AI Studio key works to test *(prefer OpenAI or Anthropic? Swap **`Gemini Chat Model`** for any n8n Chat Model sub-node)*.

---

## Setup (~3 Minutes)

1. **Import the workflow:** Download [`workflow.json`](./workflow.json), open a blank workflow in n8n, and click **`...` → Import from File...**
2. **Connect credentials:**
   * Open **`Gemini Chat Model`** and select your Google Gemini API credential.
   * Open **`Extract COI PDF Data`** and select your Apify API credential (`t-williams03/coi-pdf-extractor` is already pre-selected).
3. **Adjust triage thresholds (optional):** Open **`Set Triage Rules`** to customize your defaults without editing prompts or JavaScript:

| Parameter | Default | Purpose |
| :--- | :--- | :--- |
| `min_gl_occurrence` | `1000000` | Minimum required General Liability Each Occurrence limit (USD) |
| `days_before_expiry_alert` | `30` | Flags policies expiring within this many days as `FLAG` |
| `max_pages_per_pdf` | `10` | Pre-flight page cap (oversized packets are skipped at `$0` extraction cost) |
| `include_raw_notes` | `true` | Extracts the full *Description of Operations* text block for Q&A |

---

## Quick Test Prompts

Click **Open chat** at the bottom of the n8n canvas and run through these quick checks:

1. **Full Extraction & Compliance Triage (Sample ACORD 25 PDF):**
   ```text
   Check this COI and tell me if it meets our GL limit and expiration rules: [https://resources.finalsite.net/images/v1726669885/fultonschoolsorg/xqkoiokt4ksiqjda0mht/SampleCertiticateofInsuranceACORD25.pdf](https://resources.finalsite.net/images/v1726669885/fultonschoolsorg/xqkoiokt4ksiqjda0mht/SampleCertiticateofInsuranceACORD25.pdf)
   ```
2. **Follow-Up Memory Check (No Re-Extraction):**
   ```text
   Who is the certificate holder and is Waiver of Subrogation checked?
   ```
3. **Unreachable PDF Error Handling (`ERROR_FETCH`):**
   ```text
   Check this COI: [https://example.com/missing-coi.pdf](https://example.com/missing-coi.pdf)
   ```

---

## Customization & Scaling Up

* **Swap LLMs:** Replace **`Gemini Chat Model`** with OpenAI or Anthropic Claude in one click—all tool definitions and structured output parsing remain unchanged.
* **Add Downstream Logging:** Connect Google Sheets, Slack, or email nodes directly after **`Format Flagged Triage Reply`** to log or escalate non-compliant checks automatically.
* **Need Hands-Free Email Intake & Vendor Follow-Ups?** Check out the **[Pro Agency COI Compliance Kit](https://buy.polar.sh/polar_cl_Ztdp3Tfwoa6tdAMWDDODNdteOvdC7FtPWOxAU0zDX3V)** ([3-Min Demo](https://youtu.be/lJjtFwJjs84)) for automated Gmail attachment polling, Google Drive archiving, an 8-rule deterministic audit engine, Master Sheets upsert, Slack alerts, and pre-drafted threaded vendor chase emails.

---

## Compliance & Liability Notice

* **Self-Hosted Data Control:** Runs inside your own n8n instance using your own credentials. Hemlock Logic never receives, stores, or accesses your files or vendor data.
* **Human-in-the-Loop Verification:** Provided **"AS IS"** for operational automation—not legal or insurance compliance advice. Always verify extracted policy limits, dates, and endorsements against the original PDF before making compliance decisions.
* **Acceptable Documents:** Standard B2B commercial insurance certificates (ACORD 25) only. Do not route HIPAA/medical records, SSNs, or regulated consumer PII.