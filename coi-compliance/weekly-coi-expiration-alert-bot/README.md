# Weekly COI Expiration & Coverage Alert Bot

![Workflow Canvas](./canvas.png)

A closed-loop, 14-node **n8n** compliance monitoring workflow by **Hemlock Logic** that audits a Google Sheet of Vendor Certificate of Insurance (ACORD 25) PDF URLs on a weekly schedule—evaluating General Liability, Workers' Comp, and Auto policies in deterministic JavaScript, writing audit statuses back to the sheet in place, and routing actionable alerts to Slack.

* **Workflow File:** [`workflow.json`](./workflow.json)
* **Apify Actor:** [`t-williams03/coi-pdf-extractor`](https://apify.com/t-williams03/coi-pdf-extractor) (`$0.04/page`; fits within Apify's free `$5/mo` starter credits for testing, with `$0` extraction cost on errored, encrypted, or oversized PDFs)
* **All Templates:** [Back to Hemlock Logic Catalog](../../README.md)

---

## How It Works

```text
Weekly Compliance Check (Schedule Trigger)
  └─▶ Set Compliance Thresholds (Edit Fields)
        └─▶ Read URLs from Vendor Sheets (Google Sheets)
              └─▶ Filter & Batch Valid URLs (JS Code)
                    └─▶ Has Valid URLs? (IF)
                          ├─ [False] ─▶ Log Empty Sheet Run (Edit Fields)
                          └─ [True]  ─▶ Execute COI PDF Extraction (Apify)
                                          ├─ [Error]   ─▶ Send Pipeline Error Alert (Slack)
                                          └─ [Success] ─▶ Evaluate Policy Compliance (JS Code)
                                                            └─▶ Update Vendor Compliance Sheet (Sheets Upsert)
                                                                  └─▶ Route Compliance Outcome (Switch)
                                                                        ├─ [NON_COMPLIANT / EXPIRING_SOON] ─▶ Policy Alert (Slack)
                                                                        ├─ [EXTRACTION_ERROR]              ─▶ Extraction Error (Slack)
                                                                        └─ [COMPLIANT / Fallback]          ─▶ Log Compliant Vendor
```

1. **Schedule & Centralized Config (`Weekly Compliance Check` → `Set Compliance Thresholds`):** Runs every Monday at 8:00 AM and loads all audit rules (`days_before_expiry_alert`, `min_gl_occurrence`, `require_additional_insured`, `max_pages_per_pdf`) from one config node.
2. **Sheet Read, URL Validation & Empty-Sheet Guardrail (`Read URLs from Vendor Sheets` → `Filter & Batch Valid URLs` → `Has Valid URLs?`):** Reads all rows (with `Always Output Data` enabled), strips blanks and malformed links, deduplicates URLs so you never double-bill Apify, and exits cleanly via **`Log Empty Sheet Run`** if no valid URLs are present.
3. **Batch Extraction with Upstream Failure Routing (`Execute COI PDF Extraction`):** Runs `t-williams03/coi-pdf-extractor` once for the entire batch via the official verified `@apify/n8n-nodes-apify` node. If the Apify API call itself fails or times out, the error port routes directly to **`Send Pipeline Error Alert`** in Slack.
4. **Deterministic Audit & Closed-Loop Write-Back (`Evaluate Policy Compliance` → `Update Vendor Compliance Sheet`):** Evaluates expiration dates (GL, Workers' Comp, Auto), GL Each Occurrence limits, and Additional Insured checkboxes in pure JavaScript, assigning `COMPLIANT`, `EXPIRING_SOON`, `NON_COMPLIANT`, or `EXTRACTION_ERROR`. Writes `insured_vendor_name`, `compliance_status`, `gl_expiration_date`, `issues_summary`, and `last_checked` back to your sheet matched on `pdf_url` with zero duplicates.
5. **3-Way Outcome Routing (`Route Compliance Outcome`):** Separates policy violations/expirations (**`Policy Alert`**), unreadable/broken PDFs (**`Extraction Error`**), and passing vendors (**`Log Compliant Vendor`**) so your team only sees actionable alerts.

---

## Prerequisites

* **n8n Instance:** n8n Cloud or self-hosted n8n with the verified **`@apify/n8n-nodes-apify`** node installed.
* **Apify Account & API Token:** Free account works to test (`coi-pdf-extractor` uses Pay-Per-Event pricing; broken, encrypted, or oversized PDFs cost `$0`).
* **Google Sheets Account:** Connected via OAuth2 in n8n.
* **Slack Bot Token (`xoxb-`):** Configured with `chat:write`, `channels:read`, and `groups:read` scopes, with the bot invited to your target channel (e.g., `#compliance-alerts`).

---

## Setup (~5 Minutes)

1. **Import the workflow:** Download [`workflow.json`](./workflow.json), open a blank workflow in n8n, and click **`...` → Import from File...**
2. **Create your Google Sheet tab (`Vendor URLs`):** Copy the single tab-separated line below and paste it into cell **`A1`** (it populates columns `A1:F1`; you only ever need to paste PDF links into Column A):
   ```text
   pdf_url	insured_vendor_name	compliance_status	gl_expiration_date	issues_summary	last_checked
   ```
3. **Connect credentials & resource pickers:**
   * **Google Sheets (`Read URLs from Vendor Sheets` & `Update Vendor Compliance Sheet`):** Select your Google Sheets OAuth2 credential, spreadsheet, and **`Vendor URLs`** tab. On the Update node, keep **Mapping Column Mode** = `Map Automatically`, **Column to Match On** = `pdf_url`, and **Handling Extra Data** = `Ignore It`.
   * **Apify (`Execute COI PDF Extraction`):** Select your Apify API credential (`t-williams03/coi-pdf-extractor` is already pre-selected).
   * **Slack (`Send Pipeline Error Alert`, `Policy Alert`, `Extraction Error`):** Select your Slack credential and target channel on all three nodes.
4. **Customize thresholds (optional):** Open **`Set Compliance Thresholds`** to adjust your organization's rules without touching JavaScript:

| Parameter | Default | Purpose |
| :--- | :--- | :--- |
| `days_before_expiry_alert` | `30` | Flags policies expiring within this many days as `EXPIRING_SOON` |
| `min_gl_occurrence` | `1000000` | Minimum required General Liability Each Occurrence limit (USD) |
| `require_additional_insured` | `true` | Flags certificates where Additional Insured is not checked |
| `max_pages_per_pdf` | `10` | Pre-flight page cap (oversized packets skip at `$0` extraction cost) |

---

## Quick Test Plan

Add these two test URLs to Column A (`pdf_url`) in your **`Vendor URLs`** tab, then click **Execute workflow**:

* **Row 2 (Expired Sample ACORD 25 PDF):**
  ```text
  [https://resources.finalsite.net/images/v1726669885/fultonschoolsorg/xqkoiokt4ksiqjda0mht/SampleCertiticateofInsuranceACORD25.pdf](https://resources.finalsite.net/images/v1726669885/fultonschoolsorg/xqkoiokt4ksiqjda0mht/SampleCertiticateofInsuranceACORD25.pdf)
  ```
* **Row 3 (Broken Link Error Test):**
  ```text
  [https://example.com/missing.pdf](https://example.com/missing.pdf)
  ```

**Expected result:** Both rows update in place across Columns B–F in Google Sheets, Row 2 fires a formatted alert via **`Policy Alert`**, and Row 3 fires a distinct ops alert via **`Extraction Error`** (`ERROR_FETCH`).

---

## Customization & Scaling Up

* **Swap Alert Channels:** Replace the Slack nodes with Microsoft Teams, Discord, or Gmail and map `{{ $('Evaluate Policy Compliance').item.json.alert_message }}` directly.
* **Change Schedule Cadence:** Update **`Weekly Compliance Check`** to daily, bi-weekly, or monthly.
* **Need Hands-Free Email Intake & Vendor Follow-Ups?** Check out the **[Pro Agency COI Compliance Kit](https://buy.polar.sh/polar_cl_Ztdp3Tfwoa6tdAMWDDODNdteOvdC7FtPWOxAU0zDX3V)** ([3-Min Demo](https://youtu.be/lJjtFwJjs84)) for automated Gmail attachment polling, Google Drive archiving, an 8-rule deterministic audit engine, Master Sheets upsert, Slack alerts, and pre-drafted threaded vendor chase emails.

---

## Compliance & Liability Notice

* **Self-Hosted Data Control:** Runs inside your own n8n instance using your own credentials. Hemlock Logic never receives, stores, or accesses your files or vendor data.
* **Human-in-the-Loop Verification:** Provided **"AS IS"** for operational automation—not legal or insurance compliance advice. Always verify extracted policy limits, dates, and endorsements against the original PDF before making compliance decisions.
* **Acceptable Documents:** Standard B2B commercial insurance certificates (ACORD 25) only. Do not route HIPAA/medical records, SSNs, or regulated consumer PII.