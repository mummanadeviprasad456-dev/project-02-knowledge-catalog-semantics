# Project 2: Semantic Data Prep, Unstructured Enrichment & Context Sets with Google Cloud Knowledge Catalog

> **Part 2 of the 5-Part Enterprise Agentic Data Science Series on Google Cloud**
>
> **Series Arc:**
> [Part 1: Gemini Data Science Agent](https://github.com/AbiramiSukumaran/project-01-data-science-agent) → **Part 2: Knowledge Catalog & Context Sets (This Repo)** → Part 3: Borderless Lakehouse (Iceberg) → Part 4: AlloyDB Lakehouse Federation & Sync → Part 5: ADK + MCP Toolbox (Java) Multi-Agent Research Graph

![Google Cloud Knowledge Catalog Architecture](docs/images/kc_architecture.jpg)

## Overview

In **Part 1**, our Gemini Data Science Agent crushed four execution engines in a day—until 5:00 PM, when undocumented legacy columns (`cust_tier_cd`, `rev_adj_flg`, `chnl_src_id`) and an unstructured PDF (`refund_policy.pdf`) exposed the **Semantic Gap**.

This repository delivers a **complete, reproducible implementation** showing how Data Scientists and Context Engineers close that gap using **Google Cloud Knowledge Catalog** (formerly Dataplex Universal Catalog):

1. **Unstructured + Structured Preparation:** Generates real policy PDFs (`refund_policy.pdf`, `vip_tier_sla_handbook.pdf`), uploads them to Cloud Storage as **Knowledge Signals**, and indexes them in a **BigQuery Object Table** + Gemini structured extraction (`ML.GENERATE_TEXT`).
2. **Statistical Trust Signals:** Runs serverless **Data Profiling** and **AutoDQ Data Quality** scans on `auraretail_ds` (`customers`, `orders`).
3. **Business Glossaries & Certified Query Templates:** Programmatically builds AuraRetail's Business Glossary and parameterized `query-template` entries via the Dataplex REST API.
4. **Bounded Context Sets (Dual Interoperable Workflow):**
   - **Knowledge Studio Cloud Enrichment Task** (Preview) with Cloud Storage Knowledge Signals + human-in-the-loop Change Request review *(plus an optional official `.jsonl` **Evaluation Set** benchmark template at `eval/enrichment_eval_set.template.jsonl`)*.
   - **Metadata-as-Code with Open Knowledge Format (OKF v0.2)** (`okf_bundle/`) ready to sync via **Data Agent Kit (`curate-context`)** and **`@google-cloud/kcmd`**.
5. **Programmatic Agent Grounding:** Demonstrates both the **`LookupContext` API** (`format=yaml`) and Google Cloud's stateless **Remote MCP Server** (`https://dataplex.googleapis.com/mcp`, MCP `2025-06-18`), quantifying the exact **Before vs. After** accuracy gain on Part 1's 5:00 PM query!

![Progressive-Disclosure Context Set Hierarchy](docs/images/context_set_hierarchy.jpg)

---

## Repository Structure

```text
project-02-knowledge-catalog-semantics/
├── knowledge_signals/                         # Unstructured business policies + pure-Python PDF generator
│   ├── generate_policy_pdfs.py                # Creates real valid PDFs (refund_policy.pdf, vip_tier_sla_handbook.pdf)
│   ├── refund_policy.md                       # FIN-POL-2026-04: 30-day VIP Refund Exception & Net Revenue rules
│   ├── vip_tier_and_channel_dictionary.md     # Decodes cust_tier_cd (1/2/3), chnl_src_id, rev_adj_flg
│   └── churn_metric_charter.md                # Official ML target, imputation, outlier & Q3 window rules
├── eval/
│   └── enrichment_eval_set.template.jsonl     # Official Knowledge Studio JSONL golden SQL evaluation benchmark
├── okf_bundle/                                # Git-versioned OKF v0.2 Context Set (`agents.md`, `assets/`, `documents/`)
├── infra/
│   ├── 01_enable_apis_and_iam.sh              # APIs + 3-identity IAM matrix (User, Execution SA, KC Service Agent)
│   ├── 02_upload_unstructured_signals.sh      # Generates PDFs, uploads GCS signals + creates BigQuery Object Table
│   ├── 03_run_profiling_and_dq_scans.sh       # Runs Knowledge Catalog Data Profiling & Data Quality scans
│   ├── 04_setup_glossary_and_templates.py     # Creates Business Glossary + certified `query-template` via REST API
│   ├── dq_specs/orders_dq_spec.json           # AutoDQ rules for auraretail_ds.orders
│   └── 99_cleanup.sh                          # Safe Project 2 cleanup (preserves auraretail_ds for Part 3)
├── sql/
│   ├── 01_unstructured_object_table.sql       # BigQuery Object Table over Cloud Storage policy PDFs
│   └── 02_grounded_5pm_query.sql              # Verified SQL solving Part 1's 5:00 PM executive question
├── scripts/
│   ├── 01_lookup_context_demo.py              # Calls Knowledge Catalog LookupContext API (`format=yaml`)
│   └── 02_remote_mcp_discovery.py             # Queries Knowledge Catalog Remote MCP (`https://dataplex.googleapis.com/mcp`)
├── notebooks/
│   └── 02_semantic_prep_and_grounded_ds.ipynb # Complete runnable Colab Enterprise / BigQuery Studio notebook
├── docs/
│   ├── IMPLEMENTATION_GUIDE.md                # Step-by-step runbook (CLI + Knowledge Studio UI + Screenshot Checklist)
│   ├── BLOG_POST.md                           # Full publication-ready technical blog post
│   └── images/                                # Architecture, OKF hierarchy, and Before/After diagrams
└── tests/
    └── validate_project.py                    # Local automated checks (PDF, JSONL, OKF, AST, bash -n, zero-secret scan)
```

---

## Quickstart (Builds Directly on Project 1's `auraretail_ds`)

```bash
cp .env.example .env
# Edit .env with your PROJECT_ID, REGION (us-central1), GCS_SIGNALS_BUCKET, and PRINCIPAL_EMAIL

./infra/01_enable_apis_and_iam.sh
./infra/02_upload_unstructured_signals.sh
./infra/03_run_profiling_and_dq_scans.sh
source .env && python3 infra/04_setup_glossary_and_templates.py

# Test LookupContext API & Remote MCP Server
source .env && python3 scripts/01_lookup_context_demo.py
python3 scripts/02_remote_mcp_discovery.py
```

Then follow **[`docs/IMPLEMENTATION_GUIDE.md`](docs/IMPLEMENTATION_GUIDE.md)** to launch your **Knowledge Studio Enrichment Task** (or push `okf_bundle/` with `kcmd`), upload the notebook via **BigQuery Explorer → Notebooks → Upload notebook**, and capture your live console screenshots.


---

## Interactive Guided Lab (Antigravity / Agent Skill)

Instead of following a static codelab, this repository ships with an **interactive Agent Skill** at [`.agents/skills/auraretail-kc-lab/SKILL.md`](.agents/skills/auraretail-kc-lab/SKILL.md).

1. Clone this repository and open it in **Antigravity** (or Claude Code / Cursor / Codex).
2. Type:
   > **`Start the lab`** *(or: "Walk me through Project 2 interactively")*
3. The agent briefs you on what you'll learn, adapts to your preferences (Knowledge Studio UI Enrichment vs. fast OKF v0.2 `kcmd` sync), and walks you through every step with Yes/No confirmations, verification checks, and built-in troubleshooting.

> **Ready to use this on your own GCP project?** Install the decoupled **Tier 2 utility skill** [`gcp-knowledge-grounding`](https://github.com/AbiramiSukumaran/gcp-agentic-data-skills/tree/main/skills/gcp-knowledge-grounding) in any repository (`npx skills add AbiramiSukumaran/gcp-agentic-data-skills --skill gcp-knowledge-grounding`).

## Local Validation (No Cloud Spend)
```bash
python3 tests/validate_project.py
```

---

## Project Screenshots

Live verification screenshots from the `vipassan` Google Cloud project implementation:

1. **Data Profiling & AutoDQ Quality Scans**
   ![Data Profiling and AutoDQ Scan Results](docs/images/ss_01_profile_and_dq.png)
   *Knowledge Catalog Data Profiling (`customers`, `orders`) and AutoDQ Quality Rules (`orders`) passing in `us-central1`.*

2. **AuraRetail Business Glossary**
   ![AuraRetail Business Glossary](docs/images/ss_02_business_glossary.png)
   *Programmatically created Business Glossary (`auraretail-business-glossary`) with 2 categories and 4 canonical business terms.*

3. **Bounded Context Set (`auraretail-churn-context`)**
   ![Knowledge Studio Context Set Entries](docs/images/ss_04_context_set_graph.png)
   *Published OKF v0.2 Context Set (`auraretail-churn-context` in `us`) displaying all 9 curated BigQuery asset, concept, and policy entries.*

4. **Programmatic Grounding: `LookupContext` API & Remote MCP Discovery**
   ![LookupContext YAML and Remote MCP Discovery](docs/images/ss_05_lookup_context_and_mcp.png)
   *Single-call `LookupContext` YAML payload for `auraretail_ds` alongside Live Knowledge Catalog Remote MCP discovery returning 13 tools, including `search_entries`, `lookup_context`, and `lookup_entry`.*

5. **Before vs. After 5:00 PM Executive Query Proof**
   ![Before vs After 5PM Query Output](docs/images/ss_06_before_after_notebook.png)
   *Notebook comparison quantifying the semantic gap: ungrounded guess (`1,473` customers, `3,545` orders, `$605,831.91`) vs. Knowledge Catalog-grounded `FIN-POL-2026-04` (`35` customers, `58` orders, `$17,653.70`).*
