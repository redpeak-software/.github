# Red Peak Software

Deterministic developer tools, offline static auditors, CI security gates, and one-time-purchase utility packs — built for teams that want local execution, zero warehouse or store credentials, and predictable pricing.

- **Website & Live Catalog:** [redpeaksoftware.com](https://redpeaksoftware.com)
- **Pay-Per-Audit Cloud APIs & MCP Tools:** [apify.com/redpeaksoftware](https://apify.com/redpeaksoftware) (`$0.05–$0.15/audit`)
- **Paid Offline Tools (Instant Download, Zero Subscriptions):** [redpeaksoftware.itch.io](https://redpeaksoftware.itch.io/) (`$15–$39` one-time)
- **Install Open-Source Agent Skills:** `npx skills add redpeak-software/skills`
- **Support & Fixed-Scope Sprints:** `support@redpeaksoftware.com`

---

## Pick Your Path

| Need | Start Here | Pricing |
| :--- | :--- | :--- |
| **Free local CI / IDE / CLI checks** | GitHub Marketplace Actions, Open VSX extensions, and PyPI CLI/MCP tools below | Free (MIT) |
| **On-demand hosted REST API or remote MCP tool** | [5 Apify Store Actors](https://apify.com/redpeaksoftware) — 1-click Try-It or `mcp.apify.com` | `$0.05–$0.15/audit` |
| **Offline desktop, CLI, Blender & studio packs** | [9 Instant-Download Tools on itch.io](https://redpeaksoftware.itch.io/) | `$15–$39` one-time |
| **Done-for-you CI & ops guardrail rollout** | Fixed-scope engineering sprints below (direct B2B invoice) | `$1,250–$2,500` flat |

---

## Pay-Per-Audit Cloud APIs & Hosted MCP Actors (Apify Store)

Run deterministic static audits via REST API or attach directly to **Claude Desktop**, **Cursor**, or any MCP client via `https://mcp.apify.com`. Zero subscriptions and zero warehouse/store credentials required.

| Apify Actor | Pricing | What It Audits |
| :--- | :---: | :--- |
| [MCP Security Auditor](https://apify.com/redpeaksoftware/redpeak-mcp-security-auditor) | `$0.10/audit` | Static + synthetic canary security audit for MCP tool manifests, `SKILL.md` bundles, and tool-call traces. |
| [Snowflake SQL Cost Auditor](https://apify.com/redpeaksoftware/redpeak-sql-cost-auditor) | `$0.05/audit` | Static Snowflake SQL & dbt scan volume (`gb_scanned`) and projected monthly USD cost estimates. |
| [Merchant Catalog Feed Validator](https://apify.com/redpeaksoftware/redpeak-feed-qa) | `$0.10/audit` | Product feed CSV/JSON QA for missing fields, duplicate SKUs, invalid prices, bad URLs, and malformed GTINs. |
| [Supplier Price List Diff Auditor](https://apify.com/redpeaksoftware/redpeak-supplier-diff) | `$0.15/audit` | Supplier CSV/JSON price-sheet diffing to catch silent pack-size shrinkflation, cost hikes, and dropped SKUs. |
| [Marketplace Variant Matrix Gap Auditor](https://apify.com/redpeaksoftware/redpeak-variant-gaps) | `$0.10/audit` | Apparel and catalog variant QA for missing size/color pairings, unlisted attribute typos, and duplicate rows. |

**Connect to Claude Desktop or Cursor in 5 lines (`mcp.apify.com`):**

```json
{
  "mcpServers": {
    "apify-redpeak": {
      "url": "https://mcp.apify.com/?actors=redpeaksoftware/redpeak-mcp-security-auditor,redpeaksoftware/redpeak-sql-cost-auditor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

## Paid Offline Tools on itch.io (One-Time Purchase, Zero Subscriptions)

Instant ZIP downloads with 100% local execution at [redpeaksoftware.itch.io](https://redpeaksoftware.itch.io/).

| Tool | Price | License | What It Does |
| :--- | :---: | :--- | :--- |
| [KerbWright Shopify Liquid WCAG 2.1 Fixer](https://redpeaksoftware.itch.io/kerbwright-wcag-fixer) | `$39` | Commercial | Offline source-level WCAG 2.1 A/AA auditor and Shadow-Mode patcher for Shopify Liquid, HTML, and CSS themes. |
| [Game Asset Pre-Export QA Suite](https://redpeaksoftware.itch.io/game-asset-pre-export-qa-suite) | `$29` | GNU GPL-3.0-or-later | Blender add-on for automated pre-export mesh, UV, scale, naming, and material QA checks. |
| [CardiGauge Metrics Cardinality Guard](https://redpeaksoftware.itch.io/cardigauge-cardinality-guard) | `$29` | Commercial | Offline static cardinality auditor for Prometheus, OpenTelemetry, Datadog, and PromQL (CLI + stdio MCP). |
| [Studio Client Handoff Kit 5-Pack](https://redpeaksoftware.itch.io/studio-client-handoff-kit-5pack) | `$29` | Commercial | Five offline-editable studio client deliverables for brand handoff, packaging signoff, markup, and finish boards. |
| [Collection Catalog Turntable Renderer](https://redpeaksoftware.itch.io/collection-catalog-turntable-renderer) | `$24` | GNU GPL-3.0-or-later | Blender add-on for batch turntable and catalog preview rendering across asset collections. |
| [BenchSpool Pixel Pipeline 3-Pack](https://redpeaksoftware.itch.io/benchspool-pixel-pipeline-3pack) | `$19.99` | Commercial | Three offline pixel-art utilities for 47-tile terrain remapping, bitmap glyph patching, and sprite-sheet padding. |
| [Maker Shop Calculator Vault 8-in-1](https://redpeaksoftware.itch.io/maker-shop-calculator-vault) | `$19` | Commercial | Eight offline workshop and job-costing calculators packaged for local browser use. |
| [Data QA CLI Toolkit 5-in-1](https://redpeaksoftware.itch.io/data-qa-cli-toolkit) | `$19` | Commercial | Five zero-dependency Python 3.9+ CLI validators for product feeds, supplier diffs, variant gaps, schema drift, and manifests. |
| [Parametric Workshop Jigs 5-Pack](https://redpeaksoftware.itch.io/parametric-workshop-jigs-5pack) | `$15` | Commercial | Five parametric OpenSCAD and watertight STL craft alignment jigs for repeatable workshop setups. |

---

## Free MIT GitHub Marketplace Actions & Open-Source Repos

Run deterministic, offline checks in pull requests with zero external SaaS credentials.

| Action / Repo | Focus | Marketplace | Source |
| :--- | :--- | :--- | :--- |
| **QueryTroll SQL Cost Gate** | Snowflake & BigQuery SQL/dbt static cost & silent-correctness checks | [Marketplace](https://github.com/marketplace/actions/querytroll-sql-cost-gate) | [`querytroll-action`](https://github.com/redpeak-software/querytroll-action) |
| **CanaryCell Skill & MCP Security Gate** | Pre-install static + synthetic canary audit for `SKILL.md` and MCP servers | [Marketplace](https://github.com/marketplace/actions/canarycell-skill-mcp-security-gate) | [`canarycell-action`](https://github.com/redpeak-software/canarycell-action) |
| **TraceKeel Session Gate** | Local forensic flight recorder and CI gate for AI coding-agent transcripts | [Marketplace](https://github.com/marketplace/actions/tracekeel-session-gate) | [`tracekeel-action`](https://github.com/redpeak-software/tracekeel-action) |
| **WeightLock Model Integrity** | Offline SHA-256 model directory lockfile, airgap audit, and receipts | [Marketplace](https://github.com/marketplace/actions/weightlock-model-integrity) | [`weightlock-action`](https://github.com/redpeak-software/weightlock-action) |
| **CardiGauge Cardinality Gate** | Offline OpenTelemetry, Prometheus, Datadog, and PromQL cardinality risk gate | CLI + MCP | [`cardigauge-action`](https://github.com/redpeak-software/cardigauge-action) |

---

## Free IDE Extensions (Open VSX) & Python CLI / Local MCP Packages (PyPI)

### Open VSX Editor Extensions (VS Code, Cursor, Windsurf, VSCodium)

- **[QueryTroll SQL Cost Linter](https://open-vsx.org/extension/redpeak-software/querytroll-sql-cost-linter)** — Inline Snowflake, BigQuery & dbt SQL cost squigglies (`100%` local, zero warehouse credentials).
- **[CanaryCell MCP & Skill Security Linter](https://open-vsx.org/extension/redpeak-software/canarycell-mcp-security-linter)** — Inline prompt-injection, exfiltration & unpinned-launcher diagnostics for `SKILL.md`, `mcp.json`, and `claude_desktop_config.json`.

### PyPI CLI + Local stdio MCP Packages

| Package | Install / Run | Capabilities |
| :--- | :--- | :--- |
| [`querytroll`](https://pypi.org/project/querytroll/) | `pip install querytroll` · `uvx querytroll --help` | Snowflake/BigQuery SQL & dbt cost linter CLI + `querytroll-mcp` |
| [`canarycell`](https://pypi.org/project/canarycell/) | `pip install canarycell` · `uvx canarycell --help` | `SKILL.md` & MCP static + canary scanner CLI + `canarycell-mcp` |
| [`tracekeel`](https://pypi.org/project/tracekeel/) | `pip install tracekeel` · `uvx tracekeel --help` | Coding-agent session cost/secret/loop flight recorder + `tracekeel-mcp` |
| [`cardigauge`](https://pypi.org/project/cardigauge/) | `pip install cardigauge` · `uvx cardigauge --help` | OTel/Prometheus/Datadog/PromQL cardinality gate + `cardigauge-mcp` |

---

## Free Zero-Upload Browser Tools, Agent Skills & Public Benchmarks

- **Agent Skills (`SKILL.md`, MIT):** [`redpeak-software/skills`](https://github.com/redpeak-software/skills) — install across Claude Code, Codex, Cursor, Windsurf, and OpenCode via `npx skills add redpeak-software/skills`
- **Zero-Upload Browser Linters (`connect-src 'none'`):**
  - [QueryTroll SQL Cost Linter](https://querytroll.com/sql-cost-linter) — Snowflake & BigQuery SQL cost checks in your browser
  - [GroveMargin CSV Bleed Auditor](https://grovemargin.com/csv-bleed-auditor) — Shopify & supplier catalog CSV margin checks in your browser
  - [Red Peak MCP Security Scanner](https://redpeaksoftware.com/mcp-audit) — Inspect MCP client configs locally in your browser
  - [Red Peak OTel Cardinality Checker](https://redpeaksoftware.com/otel-check) — Flag unbounded OpenTelemetry & Prometheus labels locally
- **Open-Source Benchmarks (MIT):**
  - [`sql-cost-antipatterns`](https://github.com/redpeak-software/sql-cost-antipatterns) — 10 reproducible Snowflake & BigQuery SQL/dbt cost anti-patterns
  - [`mcp-security-benchmarks`](https://github.com/redpeak-software/mcp-security-benchmarks) — 55-fixture inert benchmark corpus for MCP security & supply-chain checks

---

## Fixed-Scope Engineering Sprints (Direct B2B Invoice)

Need deterministic guardrails wired directly into your repositories or operations without an ongoing retainer?

| Sprint | Fee | Turnaround | Scope |
| :--- | :---: | :---: | :--- |
| **QueryTroll FinOps SQL Cost Sprint** | `$2,500` | 5 business days | Offline SQL/dbt cost audit, rule baseline, and CI gate rollout for Snowflake or BigQuery repositories. |
| **MCP & Agent Security Sprint** | `$1,500` | 3 business days | Pre-install `SKILL.md`/MCP threat audit, canary test harness, and CI enforcement setup. |
| **Order EditLatch 3PL Ops Sprint** | `$1,250` | 3 business days | Shopify order-edit/3PL fulfillment guardrail audit and deterministic ops workflow hardening. |

Email **`support@redpeaksoftware.com`** with the sprint name and stack overview to request a scope sheet and invoice.

---

## Licensing & Independence

- **Website & Trust Docs:** [redpeaksoftware.com](https://redpeaksoftware.com) · [Product Directory](https://redpeaksoftware.com/products) · [Support](https://redpeaksoftware.com/support)
- **Open-Source Repositories, Actions, PyPI & Open VSX:** Licensed under the **MIT License** (see each repository's `LICENSE`).
- **Blender Add-Ons (`Game Asset Pre-Export QA Suite`, `Collection Catalog Turntable Renderer`):** Licensed under **GNU GPL-3.0-or-later** (`LICENSE` and full Python source included inside each download).
- **Commercial Offline Tools & Packs:** One-time purchase with license terms bundled inside each archive; no recurring subscription or telemetry required.
- **Independence:** Red Peak Software LLC is an independent software publisher and is not affiliated with, endorsed by, or sponsored by GitHub, Apify, itch.io, PyPI, Open VSX, Snowflake, Google Cloud, dbt Labs, Shopify, Blender Foundation, OpenTelemetry, CNCF, Prometheus, Datadog, Anthropic, OpenAI, or Cursor.
