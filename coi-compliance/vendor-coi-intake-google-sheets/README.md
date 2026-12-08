# Vendor COI PDF Intake Form → Google Sheets Tracker

![Workflow Canvas](./canvas.png)

A stateful, 9-node **n8n** intake workflow by **Hemlock Logic** that turns any Vendor Certificate of Insurance (ACORD 25) PDF URL into a structured, deduplicated row in Google Sheets—with automatic General Liability expiration status calculation and instant submitter confirmation or error screens.

* **Workflow File:** [`workflow.json`](./workflow.json)
* **Video Walkthrough:** [Watch the 3-Minute Demo on YouTube](https://youtu.be/rRiTLvgdvbY)
* **Apify Actor:** [`t-williams03/coi-pdf-extractor`](https://apify.com/t-williams03/coi-pdf-extractor) (`$0.04/page`; fits within Apify's free `$5/mo` starter credits for testing, with `$0` extraction cost on errored, encrypted, or oversized PDFs)
* **All Templates:** [Back to Hemlock Logic Catalog](../../README.md)

---

## How It Works

```text
When COI PDF URL Submitted (n8n Form Trigger)
  └─▶ Set Extraction Parameters (Edit Fields)
        └─▶ Execute COI PDF Extractor (Apify)
              └─▶ Check Extraction Success (IF)
                    ├─ [True]  ─▶ Calculate GL Status (JS Code)
                    │               └─▶ Upsert COI Row (Google Sheets)
                    │                     └─▶ Show Intake Confirmation (Form Ending)
                    └─ [False] ─▶ Build Error Record (Edit Fields)
                                    └─▶ Show Extraction Error (Form Ending)
```

1. **Form Intake & Config (`When COI PDF URL Submitted` → `Set Extraction Parameters`):** Captures a direct public COI PDF URL (`pdf_url`) via n8n's built-in Form Trigger and applies centralized extraction and warning thresholds without editing JSON or JavaScript.
2. **Multimodal Extraction (`Execute COI PDF Extractor`):** Calls `t-williams03/coi-pdf-extractor` via the official verified `@apify/n8n-nodes-apify` node to extract scanned, rotated, or multi-column ACORD 25 tables and checkboxes into a strict flat `v1.0` schema.
3. **Status Gate (`Check Extraction Success`):** Verifies `extraction_status == "SUCCESS"` so broken links, encrypted files, or oversized packets never pollute your spreadsheet.
4. **Deterministic GL Math & Deduplicated Upsert (`Calculate GL Status` → `Upsert COI Row` → `Show Intake Confirmation`):**
   * Computes `days_until_gl_expiration` in UTC and assigns `gl_status` (`ACTIVE`, `EXPIRING_SOON`, `EXPIRED`, or `MISSING`).
   * Upserts the row into Google Sheets matched on `insured_vendor_name` so renewed certificates update existing vendor records in place instead of creating duplicates.
   * Displays an instant confirmation screen with the vendor name, GL expiration date, and calculated status.
5. **Clean Error UX (`Build Error Record` → `Show Extraction Error`):** Captures `extraction_status`, `error_message`, and `source_url` for failed/skipped PDFs (`ERROR_FETCH`, `ERROR_ENCRYPTED`, `SKIPPED_TOO_LONG`, `ERROR_AI`) and returns a clear retry screen to the submitter.

---

## Prerequisites

* **n8n Instance:** n8n Cloud or self-hosted n8n with the verified **`@apify/n8n-nodes-apify`** node installed.
* **Apify Account & API Token:** Free account works to test (`coi-pdf-extractor` uses Pay-Per-Event pricing; broken, encrypted, or oversized PDFs cost `$0`).
* **Google Sheets Account:** Connected via OAuth2 in n8n.

---

## Setup (~3 Minutes)

1. **Import the workflow:** Download [`workflow.json`](./workflow.json), open a blank workflow in n8n, and click **`...` → Import from File...**
2. **Create your Google Sheet tab (`COI Extractor`):** Copy the single tab-separated line below and paste it into cell **`A1`** (it will automatically populate all 20 headers across columns `A1:T1`):
   ```text
   insured_vendor_name	certificate_holder_name	producer_agency_name	certificate_date	gl_policy_number	gl_effective_date	gl_expiration_date	gl_each_occurrence_limit	gl_general_aggregate_limit	wc_policy_number	wc_expiration_date	auto_expiration_date	auto_combined_single_limit	additional_insured_checked	waiver_of_subrogation_checked	umbrella_policy_present	umbrella_each_occurrence_limit	source_url	gl_status	days_until_gl_expiration
   ```
3. **Connect credentials & sheet pickers:**
   * **`Execute COI PDF Extractor`:** Select your Apify API credential (`t-williams03/coi-pdf-extractor` is already pre-selected).
   * **`Upsert COI Row`:** Select your Google Sheets OAuth2 credential, pick your spreadsheet and **`COI Extractor`** tab, and keep **Mapping Column Mode** = `Map Automatically`, **Column to Match On** = `insured_vendor_name`, and **Handling Extra Fields** = `Ignore It`.
4. **Adjust parameters (optional):** Open **`Set Extraction Parameters`** to tweak defaults without touching code:

| Parameter | Default | Purpose |
| :--- | :--- | :--- |
| `max_pages_per_pdf` | `10` | Pre-flight page cap (max `25`; oversized packets skip at `$0` extraction cost) |
| `include_raw_notes` | `false` | Set to `true` to also extract the full *Description of Operations* text block |
| `gl_expiry_warning_days` | `30` | Flags policies expiring within this many days as `EXPIRING_SOON` |

---

## Quick Test Plan

Click **Execute workflow** to launch the test form and verify all three paths:

1. **Happy Path (Sample ACORD 25 PDF):** Submit the public sample URL below and confirm **`COI Extractor`** populates all 20 columns and the form displays **`COI Logged Successfully`**:
   ```text
   [https://resources.finalsite.net/images/v1726669885/fultonschoolsorg/xqkoiokt4ksiqjda0mht/SampleCertiticateofInsuranceACORD25.pdf](https://resources.finalsite.net/images/v1726669885/fultonschoolsorg/xqkoiokt4ksiqjda0mht/SampleCertiticateofInsuranceACORD25.pdf)
   ```
2. **Duplicate / Renewal Check:** Submit the exact same URL a second time and verify the existing vendor row updates in place without creating a duplicate row.
3. **Error Screen Check (`ERROR_FETCH`):** Submit `https://example.com/missing.pdf` and verify Google Sheets is skipped while the form returns **`COI Could Not Be Processed`**.

---

## Customization & Scaling Up

* **Extend Error Alerts:** Connect a Slack, Email, or `Errors` Google Sheet node between **`Build Error Record`** and **`Show Extraction Error`** to notify your ops team whenever a vendor submits an invalid or password-protected PDF.
* **Need Hands-Free Email Intake & Vendor Follow-Ups?** Check out the **[Pro Agency COI Compliance Kit](https://buy.polar.sh/polar_cl_Ztdp3Tfwoa6tdAMWDDODNdteOvdC7FtPWOxAU0zDX3V)** ([3-Min Demo](https://youtu.be/lJjtFwJjs84)) for automated Gmail attachment polling, Google Drive archiving, an 8-rule deterministic audit engine, Master Sheets upsert, Slack alerts, and pre-drafted threaded vendor chase emails.

---

## Compliance & Liability Notice

* **Self-Hosted Data Control:** Runs inside your own n8n instance using your own credentials. Hemlock Logic never receives, stores, or accesses your files or vendor data.
* **Human-in-the-Loop Verification:** Provided **"AS IS"** for operational automation—not legal or insurance compliance advice. Always verify extracted policy limits, dates, and endorsements against the original PDF before making compliance decisions.
* **Acceptable Documents:** Standard B2B commercial insurance certificates (ACORD 25) only. Do not route HIPAA/medical records, SSNs, or regulated consumer PII.