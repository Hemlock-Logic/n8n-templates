# Lien Waiver AP Exception Gate

![Workflow Canvas](canvas.png)

A structured, 10-node **n8n** workflow by **Hemlock Logic** that screens subcontractor construction lien waivers (50-state statutory & custom GC PDFs) before Accounts Payable releases payment—combining multimodal PDF extraction with deterministic JavaScript AP payment-hold rules and a deduplicated Google Sheets audit log.

* **Workflow File:** [`workflow.json`](workflow.json)
* **Apify Actor:** [`t-williams03/lien-waiver-pdf-extractor`](https://apify.com/t-williams03/lien-waiver-pdf-extractor) (`$0.04/page`; fits within Apify's free `$5/mo` starter credits for testing, with `$0` extraction cost on errored, encrypted, or oversized PDFs)
* **All Templates:** [Back to Hemlock Logic Catalog](../../README.md)

---

## How It Works

```text
Lien Waiver AP Intake Form (Form Trigger)
  └─▶ Set AP Gate Rules (Edit Fields)
        └─▶ Has Valid PDF URL? (IF)
              ├─ [False] ──────────────────────────────────────▶ Show Intake or Extraction Error
              └─ [True]  ─▶ Extract Lien Waiver PDF (Apify)
                              ├─ [Error] ──────────────────────▶ Show Intake or Extraction Error
                              └─ [Success] ─▶ Evaluate AP Payment Gate (JS Code)
                                                └─▶ Upsert AP Waiver Log (Google Sheets)
                                                      └─▶ Route AP Gate Outcome (Switch)
                                                            ├─ [Approve Release]  ─▶ Show Payment Release Approved
                                                            ├─ [Hold Exception]   ─▶ Show AP Payment Hold
                                                            └─ [Extraction Error] ─▶ Show Intake or Extraction Error
```

1. **Intake & Centralized AP Rules (`Set AP Gate Rules`):** Captures a public lien waiver PDF URL via n8n's Form Trigger, trims whitespace, and loads configurable AP hold rules in one node.
2. **Pre-Flight URL Guardrail (`Has Valid PDF URL?`):** Verifies the URL begins with `http://` or `https://` before spending an Apify call—invalid entries route directly to **Show Intake or Extraction Error**.
3. **50-State Vision Extraction (`Extract Lien Waiver PDF`):** Calls `t-williams03/lien-waiver-pdf-extractor` via the official verified `@apify/n8n-nodes-apify` node to parse scanned or custom GC lien waivers into 19 flat, strictly typed fields (`waiver_type`, `governing_state`, `payment_amount_usd`, `is_signed`, `is_notarized`, `has_exceptions_or_carveouts`, `disputed_claims_or_extras_usd`), with `continueErrorOutput` enabled for clean failure isolation.
4. **Deterministic AP Hold Engine (`Evaluate AP Payment Gate`):** Pure JavaScript evaluates missing required fields, unsigned or un-notarized waivers, carved-out exceptions, and disputed extras—assigning `APPROVE_RELEASE`, `HOLD_EXCEPTION`, or `EXTRACTION_ERROR` with an itemized `hold_reasons` string and zero LLM math drift.
5. **Deduplicated Audit Log & Outcome Routing (`Upsert AP Waiver Log` → `Route AP Gate Outcome`):** Upserts the row into Google Sheets matching on `source_url` (preventing duplicate rows on resubmissions without overwriting prior pay apps from the same subcontractor), then displays the matching Form Ending screen.

---

## Prerequisites

* **n8n Instance:** n8n Cloud or self-hosted n8n with the verified `@apify/n8n-nodes-apify` node installed.
* **Apify Account & API Token:** Free account works to test (`lien-waiver-pdf-extractor` uses Pay-Per-Event pricing; broken, encrypted, or oversized PDFs cost `$0`).
* **Google Sheets Account:** Connected via n8n's Google Sheets OAuth2 credential.

---

## Setup (~3 Minutes)

1. **Create your Google Sheet tab:** Create a spreadsheet with a tab named `AP Waiver Log` and paste these Row 1 headers across `A1:R1`:
   ```text
   source_url	ap_gate_status	hold_reasons	waiver_type	is_conditional	is_final_payment	governing_state	claimant_vendor_name	customer_gc_name	project_name_or_location	through_date	payment_amount_usd	disputed_claims_or_extras_usd	is_signed	signature_date	is_notarized	has_exceptions_or_carveouts	exceptions_summary
   ```
2. **Import the workflow:** Download [`workflow.json`](workflow.json), open a blank workflow in n8n, and click `...` → **Import from File...**
3. **Connect credentials & sheet:**
   * Open **Extract Lien Waiver PDF** and select your Apify API credential (`t-williams03/lien-waiver-pdf-extractor` is already pre-selected).
   * Open **Upsert AP Waiver Log**, select your Google Sheets credential, and pick your spreadsheet and `AP Waiver Log` tab (`Column to Match On` is already set to `source_url`).
4. **Adjust AP hold rules (optional):** Open **Set AP Gate Rules** to customize defaults without editing JavaScript:

| Parameter | Default | Purpose |
| :--- | :--- | :--- |
| `require_signature` | `true` | Holds payment (`HOLD_EXCEPTION`) if `is_signed` is not `true` |
| `require_notarization` | `false` | Set `true` for states/GCs requiring a notary seal (e.g., TX, WY, MS) |
| `block_on_exceptions` | `true` | Holds payment if `has_exceptions_or_carveouts` is `true` |
| `block_on_disputed_extras` | `true` | Holds payment if `disputed_claims_or_extras_usd > 0` |
| `max_pages_per_pdf` | `10` | Pre-flight page cap (oversized packets skip at `$0` extraction cost) |
| `include_raw_notes` | `false` | Optional toggle to include full raw waiver text notes |

---

## Quick Test Cases

Click **Execute workflow** on the n8n canvas to open the test form and verify all three outcomes:

1. **Payment Hold (`HOLD_EXCEPTION` — Unsigned Sample Waiver):**
   ```text
   [https://quantumss.com/projectmanager/CommunicationsSamples/cw-rfp.pdf](https://quantumss.com/projectmanager/CommunicationsSamples/cw-rfp.pdf)
   ```
2. **Pre-Flight URL Guardrail (Zero Apify Call → Error Screen):**
   ```text
   not-a-url
   ```
3. **Unreachable PDF (`ERROR_FETCH` — `$0` Extraction Cost):**
   ```text
   [https://example.com/missing-waiver.pdf](https://example.com/missing-waiver.pdf)
   ```

---

## Customization & Scaling Up

* **Automate AP Escalations:** Connect Slack, Microsoft Teams, or Gmail nodes directly after **Route AP Gate Outcome** (`Hold Exception`) to notify project managers or draft subcontractor revision requests automatically.
* **Pair with Vendor COI Checks:** Combine this workflow with the templates in [`coi-compliance/`](../../coi-compliance/) to verify both an active ACORD 25 Certificate of Insurance and a clean Lien Waiver before releasing subcontractor pay applications.

---

## Compliance & Liability Notice

This workflow runs inside your own n8n instance using your own credentials. Provided **"AS IS"** for operational Accounts Payable triage and data extraction—not legal advice on state statutory lien waiver enforceability. Always verify extracted fields (`waiver_type`, `is_signed`, `is_notarized`, exceptions, and dollar amounts) against the original PDF before releasing payment. Standard B2B construction lien waivers only (do not submit HIPAA/PHI, SSNs, W-2s, I-9s, or bank account credentials).