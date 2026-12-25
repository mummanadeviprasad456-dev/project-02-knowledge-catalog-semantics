# Closing the 5:00 PM Semantic Gap with Google Cloud Knowledge Catalog & OKF v0.2

> **Part 2 of the 5-Part Enterprise Agentic Data Science Series on Google Cloud**

In **Part 1**, our Gemini Data Science Agent moved effortlessly across BigQuery—until 5:00 PM, when undocumented legacy codes (`cust_tier_cd`, `rev_adj_flg`, `chnl_src_id`) and an unread policy PDF (`refund_policy.pdf`, Document ID `FIN-POL-2026-04`) caused an ungrounded SQL query to misreport quarterly VIP revenue by more than **34x**.

This post documents the actual, verified **Project 2** implementation in `auraretail_ds` using **Google Cloud Knowledge Catalog**, **Open Knowledge Format (OKF v0.2)**, **`@google-cloud/kcmd`**, **`LookupContext`**, and **BigQuery Object Tables**—including transparent disclosures of what was executed versus skipped or fell back.

![Google Cloud Knowledge Catalog Architecture](images/kc_architecture.jpg)

---

## 1. Unstructured Signals & BigQuery Object Table

Business rules rarely live only in table schemas. We generated valid PDF 1.4 policy documents (`refund_policy.pdf` and `vip_tier_sla_handbook.pdf`) using pure-Python `knowledge_signals/generate_policy_pdfs.py`, uploaded them alongside Markdown dictionaries and `eval/enrichment_eval_set.template.jsonl` to Cloud Storage (`gs://vipassan-auraretail-kc-signals`), and indexed them via a BigQuery Cloud Resource connection (`auraretail-gcs-conn`) into `auraretail_ds.obj_policy_documents` (`sql/01_unstructured_object_table.sql`).

Executing Cell 2 of `notebooks/02_semantic_prep_and_grounded_ds.ipynb` confirmed `obj_policy_documents` returns the indexed `application/pdf` objects from Cloud Storage.

> **Disclosure — Gemini Stage 1B Status:** The optional BigQuery ML remote Gemini model (`gemini_policy_extractor` via `ML.GENERATE_TEXT`) in Notebook Cell 3 was **explicitly skipped pending cost approval** and has not been executed.

---

## 2. Statistical Trust Signals: Data Profiling & AutoDQ

Using `infra/03_run_profiling_and_dq_scans.sh` and `infra/dq_specs/orders_dq_spec.json`, we created and executed three serverless Dataplex DataScans in `us-central1`:
- `auraretail-profile-customers` (**Succeeded**)
- `auraretail-profile-orders` (**Succeeded**)
- `auraretail-dq-orders` (**Passed**)

![Data Profiling and AutoDQ Scan Results](images/ss_01_profile_and_dq.png)

---

## 3. Business Glossary (`auraretail-business-glossary`)

Using `infra/04_setup_glossary_and_templates.py` against the Dataplex REST API (`us-central1`), we created **AuraRetail Business Glossary** with 2 categories (`Customer Tiers & Channels`, `Revenue & Finance Metrics`) and 4 canonical business terms (`Enterprise VIP Customer`, `30-Day VIP Refund Exception`, `Net Revenue`, `Revenue Adjustment Flag (rev_adj_flg)`).

![AuraRetail Business Glossary](images/ss_02_business_glossary.png)

---

## 4. Bounded Context Set via OKF v0.2 & `@google-cloud/kcmd` (Path B)

![Progressive-Disclosure Context Set Hierarchy](images/context_set_hierarchy.jpg)

Rather than waiting on a 20–60 minute Path A Knowledge Studio Cloud Enrichment run, we used **Path B (Metadata-as-Code)** with the 9-file Open Knowledge Format (`okf_bundle/`):
- Root router & indexes: `agents.md`, `assets.md`, `documents.md`
- BigQuery table contexts: `customers.md`, `orders.md`, `support_tickets.md`
- Domain concepts & policies: `enterprise-vip-tier.md`, `net-revenue.md`, `refund-exception-policy.md`

Pushing with `@google-cloud/kcmd` published **9 changes (8 created, 1 updated, 0 deleted)** into `auraretail-churn-context` in location `us`.

![Knowledge Studio Context Set Entries](images/ss_04_context_set_graph.png)

---

## 5. Programmatic Grounding: `LookupContext` API & Remote MCP

In a single call to `projects.locations.lookupContext` (`format=yaml`, `context_budget=6000`), `scripts/01_lookup_context_demo.py` and Notebook Cell 4 retrieved **2,964 characters** of grounded YAML combining schema, storage metadata, and related resources for `vipassan.auraretail_ds`.

> **Disclosure — Remote MCP Discovery Status:** Querying the hosted endpoint `https://dataplex.googleapis.com/mcp` (`scripts/02_remote_mcp_discovery.py` and Notebook Cell 5) returned **`HTTP 400: {"error":{"code":-32600,"message":"Unsupported protocol version"}}`**. Both the script and notebook cleanly fell back to the documented 3-tool Knowledge Catalog MCP specification (`search_entries`, `lookup_context`, `lookup_entry`).

![LookupContext YAML and Remote MCP Discovery](images/ss_05_lookup_context_and_mcp.png)

---

## 6. Before vs. After Proof: The 5:00 PM Executive Query

Running Notebook Cell 6 against `vipassan.auraretail_ds` quantified the exact impact of semantic grounding on Q3 FY2026 (`2026-07-01` to `2026-09-30`):

| Mode | Customers | Orders | Revenue (USD) |
|---|---:|---:|---:|
| **Part 1: Ungrounded Guess** (`cust_tier_cd = 3`, no `rev_adj_flg` or policy filters) | 1,473 | 3,545 | \$605,831.91 |
| **Part 2: Knowledge Catalog Grounded** (`FIN-POL-2026-04`: `cust_tier_cd = 1`, `tenure_days >= 180`, escalated/low-CSAT trigger, `rev_adj_flg = 'N'`, `net_amount_usd > 0`, `product_category != 'Beauty'`) | 35 | 58 | \$17,653.70 |

![Before vs After 5PM Query Output](images/ss_06_before_after_notebook.png)

---

## 7. Reusable Interactive Antigravity Lab Skill

To make this workflow repeatable, the repository includes an interactive guided lab skill at `.agents/skills/auraretail-kc-lab/SKILL.md` (with `references/troubleshooting.md` and `AGENTS.md`). Typing `Start the lab` in Antigravity walks learners through prerequisites, 3-identity IAM, Path A vs. Path B Context Sets, and strict SQL guardrails step by step.
