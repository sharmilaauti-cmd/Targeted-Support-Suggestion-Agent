# FCA Targeted Support Suggestion Agent

An end-to-end agentic AI workflow built in **n8n** that classifies customer profiles against FCA-defined consumer segments, generates pre-approved suggestions with plain-language personalisation, and routes to a human reviewer whenever a compliance control fails — with a full audit trail on every execution.

Built to operationalise the FCA's Targeted Support regime (COBS 9B), which came into force on 6 April 2026.

---

## Demo

[▶ Watch the 5-minute workflow execution demo](https://youtu.be/gXaFkNwCh0Y?si=c1TljsRamDAF3Hrl)

![n8n Canvas](Canvas-Screenshot.jpg)

---

## What the Agent Does

```
Customer profiles loaded (batch — 6 synthetic profiles)
        ↓
Hard Exclusion Check
(safeguarded benefits | pension consolidation | opt-out | vulnerable flag)
        ↓                          ↓
   ESCALATE                  Segment Matching (Claude Haiku)
(COBS 9B.2.3R /           Classify: Segment A (Idle Cash)
 9B.4.38R /                      or Segment B (Pension Drawdown)
 9B.5.14R)                        ↓
                           Confidence Gate (≥ 0.80)
                                  ↓                    ↓
                             PROCEED              ESCALATE
                                  ↓            (COBS 9B.3.7R)
                       COBS 9B.5.11R Check
                       (additional suitability)
                                  ↓                    ↓
                             PROCEED              ESCALATE
                                  ↓           (COBS 9B.5.11R)
                    Select Pre-Approved Template
                                  ↓
                    Personalise Explanation (Claude Haiku)
                    (customer numbers only — not the suggestion)
                                  ↓
                    Better Position Check (COBS 9B.1.1G)
                                  ↓                    ↓
                             PROCEED              ESCALATE
                                  ↓
                    Add Mandatory Disclosures
                    (COBS 9B.6.1R / 6.3R / 6.5R / 6.6G)
                                  ↓
              ┌───────────────────┴───────────────────┐
        Escalation Queue                          Audit Log
        (human review)                     (every execution)
              └───────────────────────────────────────┘
```

---

## Key Design Principles

- **Hard exclusion before any LLM call:** Safeguarded benefits, pension consolidation, and opt-out cases are stopped at the first gate — no API call is ever made for these profiles. This is a non-overridable legal requirement (COBS 9B.2.3R, COBS 9B.4.38R, COBS 9B.5.14R).

- **Pre-approved suggestion templates:** The LLM never generates the recommendation. Suggestion text is selected from a fixed, compliance-reviewed template library — one template per segment. Claude is used only to personalise the explanation using the customer's own numbers.

- **Layered compliance controls:** Four distinct escalation triggers, each mapped to a specific COBS 9B rule: hard exclusion, confidence gate, COBS 9B.5.11R additional suitability check, and 'better position' validation (COBS 9B.1.1G). These are separate nodes — they cannot be collapsed into a single gate.

- **'Better position' standard:** The specific legal test for Targeted Support under COBS 9B.1.1G — distinct from Consumer Duty's 'good outcomes' standard. A dedicated code node validates this before any suggestion is released.

- **Mandatory disclosures:** Four fields appended to every suggestion output before it exits the workflow: 'Targeted Support' label (COBS 9B.6.1R), nature and limitations (COBS 9B.6.3R), segment characteristics (COBS 9B.6.5R), and the Article 55A RAO statutory statement (COBS 9B.6.6G).

- **Full audit trail:** Every execution — suggestion shown or escalated — is logged with 36 fields covering the complete decision chain. Satisfies SYSC 9 record-keeping requirements and produces the CP25/17 Table 4 data points the FCA expects firms to generate.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| n8n (Cloud Starter) | Workflow orchestration — 22 functional nodes |
| Anthropic Claude Haiku (claude-haiku-4-5) | Segment classification and explanation personalisation via HTTP Request |
| Google Sheets | Escalation Queue (human review) and Audit Log (every decision) |
| n8n Code node | Batch trigger with 6 synthetic customer profiles |

---

## Performance (Day 5 Batch Test — July 2026)

Batch execution across all 6 synthetic profiles:

| Profile | Expected | Actual | Key Result |
|---|---|---|---|
| CUST-0001 | Green path | ✓ suggestion_shown | Segment A matched, confidence 0.95, all disclosures appended |
| CUST-0002 | Green path | ✓ suggestion_shown | Segment B matched, drawdown rate 13.9%, better position confirmed |
| CUST-0003 | No match — escalate | ✓ escalated | No segment matched — COBS 9B.5.5R |
| CUST-0004 | Hard exclusion | ✓ escalated | Safeguarded benefits — COBS 9B.2.3R — stopped before any API call |
| CUST-0005 | Hard exclusion | ✓ escalated | Pension consolidation — COBS 9B.4.38R — stopped before any API call |
| CUST-0006 | Borderline | suggestion_shown* | Confidence 0.95 — see note below |

*CUST-0006 (£11,000 cash, 1.9% interest, no ISA) was designed as a borderline test. The model returned 0.95 confidence and the better position check passed — the suggestion shown is compliant. Threshold calibration against real data is a Phase 2 activity.

- Average execution time (green path): ~20–25 seconds end-to-end (includes 2 Anthropic API calls)
- Audit log completeness: 100% — all 6 profiles logged with 36 fields per row

---

## How to Import and Run

### Prerequisites
- n8n account (Cloud Starter or self-hosted)
- Anthropic API key with billing enabled (console.anthropic.com)
- Google account with Google Sheets access

### Steps

**1. Import the workflow**
In n8n: Workflows → Import from File → select `FCA_Targeted_Support_Agent_-_COBS_9B_MVP1.json`

**2. Set up Google Sheets**
Create a spreadsheet with two tabs:
- `Escalation Queue` — headers: `customer_id, age, cash_balance, cash_account_interest_rate, isa_contribution_this_tax_year, stocks_and_shares_isa_holder, in_pension_drawdown, pension_pot_value, annual_drawdown_amount, safeguarded_benefits_flag, pension_consolidation_scenario, targeted_support_opt_out, vulnerable_customer_flag, last_advice_or_guidance_date, request_id, workflow_start, action_taken, exclusion_triggered, escalation_reason, segment_matched, confidence`
- `Audit Log` — headers: `customer_id, age, cash_balance, cash_account_interest_rate, isa_contribution_this_tax_year, stocks_and_shares_isa_holder, in_pension_drawdown, pension_pot_value, annual_drawdown_amount, safeguarded_benefits_flag, pension_consolidation_scenario, targeted_support_opt_out, vulnerable_customer_flag, last_advice_or_guidance_date, request_id, workflow_start, action_taken, exclusion_triggered, escalation_reason, segment_matched, confidence, cobs_9b_5_11r_check_result, cobs_9b_5_11r_escalation_reason, suggestion_template, product_type_suggested, regulatory_citation_retrieved, regulatory_rule_basis, personalised_explanation, suitability_check_result, better_position_rationale, disclosure_targeted_support_label, disclosure_nature_limitations, disclosure_segment_characteristics, article_55a_statement, disclosure_appended, article_55a_statement_appended`

**3. Attach credentials**

*Anthropic API key:*
- Go to Credentials → New → Header Auth
- Name: `Anthropic API Key`
- Header Name field: `x-api-key`
- Header Value field: your Anthropic API key
- Save, then attach to both HTTP Request nodes: **Segment Matching** and **Personalise Explanation**

*Google Sheets:*
- Credentials → New → Google Sheets OAuth
- Follow the OAuth sign-in flow
- Attach to both Google Sheets nodes: **Escalation Queue** and **Audit Log**
- Select your spreadsheet and correct tab in each node

**4. Run**
Click **Execute Workflow**. The batch trigger node loads all 6 synthetic profiles. Results appear in both Google Sheets tabs.

### Test Profiles (pre-loaded in workflow)

| Profile | Description | Expected Path |
|---|---|---|
| CUST-0001 | Age 42, £14,500 cash, 0.5% rate, no ISA | Green — Segment A |
| CUST-0002 | Age 61, drawdown, £180k pot, £25k/yr withdrawal | Green — Segment B |
| CUST-0003 | Age 38, £3,000 cash, ISA fully used | Escalated — no segment match |
| CUST-0004 | Age 67, drawdown, safeguarded_benefits_flag = true | Escalated — COBS 9B.2.3R |
| CUST-0005 | Age 55, drawdown, pension_consolidation_scenario = true | Escalated — COBS 9B.4.38R |
| CUST-0006 | Age 29, £11,000 cash, 1.9% rate, no ISA | Borderline — green path at 0.95 confidence |

---

## Audit Log — Google Sheets

Live audit output: [Targeted Support Agent — Audit Log](https://docs.google.com/spreadsheets/d/1b-JVSAXjacqnKvvcJ4cBbLPADRQe_vjTW39ikeSe8uI/edit?gid=0#gid=0)

---

## Repository Contents

```
fca-targeted-support-agent/
├── FCA_Targeted_Support_Agent_-_COBS_9B_MVP1.json   # n8n workflow — import this
├── Targeted_Support_Agent_PRD.pdf                    # Product spec and governance design
├── Canvas-Screenshot.jpg                             # n8n workflow canvas
└── README.md
```

---

## Product Spec

The included PRD covers:
- Problem statement and regulatory context (COBS 9B, FCA Targeted Support regime)
- Why agentic — the layered compliance controls that require agent-level reasoning
- MVP scope and known limitations
- 22-node workflow architecture with node-by-node description
- Governance and risk controls (6 sections mapped to COBS 9B rules)
- Success metrics with real execution data from the Day 5 batch test
- Rollout plan (Phases 1–4)
- What I would do differently at scale

---

## Author

**Sharmila Auti** — Senior Product Manager | AI Product Management
[LinkedIn](https://www.linkedin.com/in/sharmila-auti-67b7b3182/)
