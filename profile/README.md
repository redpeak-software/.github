# Red Peak Software

Deterministic developer tools, offline static auditors, CI security gates, and zero-subscription utility packs — built for teams that prefer local execution, zero warehouse/store credentials, and predictable pricing.

- **Install Open-Source Agent Skills:** `npx skills add redpeak-software/skills`
- **All Paid Offline Tools (Instant Download):** [redpeaksoftware.itch.io](https://redpeaksoftware.itch.io/)
- **Direct B2B Support & Fixed-Scope Sprints:** `support@redpeaksoftware.com`

---

## Free MIT GitHub Marketplace Actions

Run deterministic, offline CI checks in pull requests with zero external SaaS credentials.

| Action | Focus | Marketplace | Source |
| --- | --- | --- | --- |
| **QueryTroll SQL Cost Gate** | Snowflake & BigQuery SQL/dbt static cost & correctness checks | [Marketplace](https://github.com/marketplace/actions/querytroll-sql-cost-gate) | [`querytroll-action`](https://github.com/redpeak-software/querytroll-action) |
| **CanaryCell Skill & MCP Security Gate** | Pre-install static + synthetic canary audit for `SKILL.md` and MCP servers | [Marketplace](https://github.com/marketplace/actions/canarycell-skill-mcp-security-gate) | [`canarycell-action`](https://github.com/redpeak-software/canarycell-action) |
| **TraceKeel Session Gate** | Local forensic flight recorder and CI gate for AI coding-agent sessions | [Marketplace](https://github.com/marketplace/actions/tracekeel-session-gate) | [`tracekeel-action`](https://github.com/redpeak-software/tracekeel-action) |
| **WeightLock Model Integrity** | Offline SHA-256 model directory lockfile, airgap audit, and receipts | [Marketplace](https://github.com/marketplace/actions/weightlock-model-integrity) | [`weightlock-action`](https://github.com/redpeak-software/weightlock-action) |

---

## Pay-Per-Audit API & Hosted MCP Actors (Apify Store)

Call deterministic auditors on demand via REST API or connect them directly to MCP clients via `mcp.apify.com`. Pay per run with no recurring subscription.

| Apify Actor | Pricing | What It Audits |
| --- | --- | --- |
| [MCP Security Auditor](https://apify.com/redpeaksoftware/redpeak-mcp-security-auditor) | `$0.10/audit` | Static and synthetic canary security review for MCP server configs and `SKILL.md` bundles. |
| [Snowflake SQL Cost Auditor](https://apify.com/redpeaksoftware/redpeak-sql-cost-auditor) | `$0.05/audit` | Snowflake SQL and dbt cost anti-pattern detection with zero warehouse credentials. |
| [Merchant Catalog Feed Validator](https://apify.com/redpeaksoftware/redpeak-feed-qa) | `$0.10/audit` | E-commerce catalog feed QA for missing attributes, broken URLs, and schema issues. |
| [Supplier Price List Diff Auditor](https://apify.com/redpeaksoftware/redpeak-supplier-diff) | `$0.15/audit` | Vendor price-list diffing to catch silent cost increases, dropped SKUs, and margin bleed. |
| [Marketplace Variant Matrix Gap Auditor](https://apify.com/redpeaksoftware/redpeak-variant-gaps) | `$0.10/audit` | Variant matrix QA to flag missing size/color combinations and broken parent-child SKUs. |

---

## Paid Offline Tools on itch.io (One-Time Purchase, Zero Subscriptions)

Instant-download desktop, CLI, Blender, and studio tools available at [redpeaksoftware.itch.io](https://redpeaksoftware.itch.io/).

| Tool | Price | License | What It Does |
| --- | --- | --- | --- |
| [KerbWright Shopify Liquid WCAG 2.1 Fixer](https://redpeaksoftware.itch.io/kerbwright-wcag-fixer) | `$39` | Commercial | Offline source-level WCAG 2.1 A/AA accessibility auditor and shadow-copy patcher for Shopify Liquid themes. |
| [Game Asset Pre-Export QA Suite](https://redpeaksoftware.itch.io/game-asset-pre-export-qa-suite) | `$29` | GNU GPL-3.0-or-later | Blender add-on for automated pre-export mesh, UV, scale, naming, and material QA checks. |
| [CardiGauge Metrics Cardinality Guard](https://redpeaksoftware.itch.io/cardigauge-cardinality-guard) | `$29` | Commercial | Offline static cardinality auditor for Prometheus, OpenTelemetry, and Datadog code and PromQL. |
| [Studio Client Handoff Kit 5-Pack](https://redpeaksoftware.itch.io/studio-client-handoff-kit-5pack) | `$29` | Commercial | Five editable offline templates for client scoping, handoff checklists, QA sign-off, and delivery packets. |
| [Collection Catalog Turntable Renderer](https://redpeaksoftware.itch.io/collection-catalog-turntable-renderer) | `$24` | GNU GPL-3.0-or-later | Blender add-on for batch turntable and catalog preview rendering across asset collections. |
| [BenchSpool Pixel Pipeline 3-Pack](https://redpeaksoftware.itch.io/benchspool-pixel-pipeline-3pack) | `$19.99` | Commercial | Three offline pixel-art asset pipeline utilities for spritesheet packing, palette QA, and export verification. |
| [Maker Shop Calculator Vault 8-in-1](https://redpeaksoftware.itch.io/maker-shop-calculator-vault) | `$19` | Commercial | Eight offline workshop and job-costing calculators packaged for local browser use. |
| [Data QA CLI Toolkit 5-in-1](https://redpeaksoftware.itch.io/data-qa-cli-toolkit) | `$19` | Commercial | Five offline Python CLI validators for CSV/JSON schema checks, diffing, and tabular QA. |
| [Parametric Workshop Jigs 5-Pack](https://redpeaksoftware.itch.io/parametric-workshop-jigs-5pack) | `$15` | Commercial | Five parametric OpenSCAD and watertight STL workshop jigs for repeatable shop setups. |

---

## Free Browser Tools, Agent Skills & IDE Extensions

- **Agent Skills (`SKILL.md`, MIT):** [`redpeak-software/skills`](https://github.com/redpeak-software/skills) — install with `npx skills add redpeak-software/skills`
- **Zero-Upload Browser Linters:**
  - [QueryTroll SQL Cost Linter](https://querytroll.com/sql-cost-linter) — Snowflake & BigQuery SQL cost checks in your browser
  - [GroveMargin CSV Bleed Auditor](https://grovemargin.com/csv-bleed-auditor) — Shopify & supplier catalog CSV margin checks in your browser
- **Open VSX Editor Extensions (`redpeak-software`):**
  - [QueryTroll SQL Cost Linter](https://open-vsx.org/extension/redpeak-software/querytroll-sql-cost-linter)
  - [CanaryCell MCP Security Linter](https://open-vsx.org/extension/redpeak-software/canarycell-mcp-security-linter)
- **Public Benchmarks (MIT):**
  - [`sql-cost-antipatterns`](https://github.com/redpeak-software/sql-cost-antipatterns) — 10 reproducible Snowflake & BigQuery SQL/dbt cost anti-patterns
  - [`mcp-security-benchmarks`](https://github.com/redpeak-software/mcp-security-benchmarks) — 55-fixture inert benchmark corpus for MCP security & supply-chain checks

---

## Fixed-Scope Engineering Sprints (Direct B2B Invoice)

Need deterministic guardrails wired directly into your repositories or operations without an ongoing retainer?

| Sprint | Fee | Turnaround | Scope |
| --- | --- | --- | --- |
| **QueryTroll FinOps SQL Cost Sprint** | `$2,500` | 5 business days | Offline SQL/dbt cost audit, rule baseline, and CI gate rollout for Snowflake or BigQuery repositories. |
| **MCP & Agent Security Sprint** | `$1,500` | 3 business days | Pre-install `SKILL.md`/MCP threat audit, canary test harness, and CI enforcement setup. |
| **Order EditLatch 3PL Ops Sprint** | `$1,250` | 3 business days | Shopify order-edit/3PL fulfillment guardrail audit and deterministic ops workflow hardening. |

Email **`support@redpeaksoftware.com`** with the sprint name and repository/stack overview to request a scope sheet and invoice.

---

## Licensing & Disclosure

- **Open-Source Repositories & GitHub Actions:** Licensed under the **MIT License** (see each repository's `LICENSE`).
- **Blender Add-Ons (`Game Asset Pre-Export QA Suite`, `Collection Catalog Turntable Renderer`):** Licensed under **GNU GPL-3.0-or-later** (`LICENSE` and full Python source included inside each download).
- **Commercial Offline Tools & Packs:** One-time purchase with license terms bundled inside each archive; no recurring subscription or telemetry required.
- **Independence:** Red Peak Software LLC is an independent software publisher and is not affiliated with, endorsed by, or sponsored by GitHub, Apify, itch.io, Snowflake, Google Cloud, dbt Labs, Shopify, Blender Foundation, Anthropic, OpenAI, or Open VSX.
