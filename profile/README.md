# Red Peak Software

Deterministic developer tools, offline static auditors, CI security gates, and one-time-purchase utility packs — built for teams that want local execution, zero warehouse or store credentials, and predictable pricing.

- **Website & Live Catalog:** [redpeaksoftware.com](https://redpeaksoftware.com)
- **QueryTroll Founding Team (Live Now via Paddle):** [`querytroll.com/pricing`](https://querytroll.com/pricing) (`$199/mo` or `$1,990/yr` — automated Snowflake/BigQuery/dbt PR cost enforcement & budget caps)
- **Engineering Benchmarks (DEV.to):** [dev.to/redpeaksoftware](https://dev.to/redpeaksoftware)
- **Pay-Per-Audit Cloud APIs & MCP Tools:** [apify.com/redpeaksoftware](https://apify.com/redpeaksoftware) (`$0.05–$0.15/audit`)
- **Paid Offline Tools (Instant Download, Zero Subscriptions):** [redpeaksoftware.itch.io](https://redpeaksoftware.itch.io/) (`$15–$39` one-time)
- **Install Open-Source Agent Skills:** `npx skills add redpeak-software/skills`
- **Enterprise CI/Security Sprints & Support:** `support@redpeaksoftware.com`

---

## Live 2026 Catalog

| Suite | Live Free & Open-Source Channels (MIT) | Paid / Hosted & Research Channels |
| :--- | :--- | :--- |
| **QueryTroll SQL Cost Suite** | [GitHub Action (`querytroll-action`)](https://github.com/redpeak-software/querytroll-action) ([Marketplace](https://github.com/marketplace/actions/querytroll-sql-cost-gate)) · **Go Fast-CLI** ([`querytroll-go` v1.0.0](https://github.com/redpeak-software/querytroll-go/releases/tag/v1.0.0) — **14,054 SQL models/sec**, SARIF 2.1.0) · **ML Cost Predictor** ([`querytroll-ml` v1.0.0](https://github.com/redpeak-software/querytroll-ml) / [PyPI](https://pypi.org/project/querytroll-ml/) — CatBoost P50/P90 + SHAP) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=redpeak-software.querytroll-sql-cost-linter) & [Open VSX](https://open-vsx.org/extension/redpeak-software/querytroll-sql-cost-linter) · [PyPI `querytroll==1.0.1`](https://pypi.org/project/querytroll/) · [Official MCP Registry (`io.github.redpeak-software/querytroll-action`)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.redpeak-software%2Fquerytroll-action/versions/latest) · [Browser Linter](https://querytroll.com/sql-cost-linter) | **[Founding Team (`$199/mo` or `$1,990/yr` — Live Now via Paddle)](https://querytroll.com/pricing)** · [Apify SQL Cost Auditor (`$0.05/audit`)](https://apify.com/redpeaksoftware/redpeak-sql-cost-auditor) · [14,054/sec Go + CatBoost ML Benchmark (DEV.to)](https://dev.to/redpeaksoftware/scanning-14054-dbt-sql-modelssec-in-pure-go-local-catboost-cost-prediction-zero-warehouse-5h3p) · [30-Repo dbt Benchmark (DEV.to)](https://dev.to/redpeaksoftware/we-scanned-30-public-dbt-repos-with-an-offline-sql-cost-linter-here-is-what-actually-broke-1oc9) · [FinOps SQL Sprint (`$2,500`)](#fixed-scope-engineering-sprints-direct-b2b-invoice) |
| **AI & MCP Security Suite (`CanaryCell` + `WeightLock` + `TraceKeel`)** | **WeightLock Go** ([`weightlock-go` v1.0.0](https://github.com/redpeak-software/weightlock-go/releases/tag/v1.0.0) — **604 MB/s** `.safetensors`/`.gguf`/PyTorch pickle RCE & AI-SBOM scanner) + [`weightlock-action`](https://github.com/redpeak-software/weightlock-action) · **CanaryCell** [`canarycell-action`](https://github.com/redpeak-software/canarycell-action) ([Marketplace](https://github.com/marketplace/actions/canarycell-skill-mcp-security-gate)) + [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=redpeak-software.canarycell-mcp-security-linter) + [Open VSX](https://open-vsx.org/extension/redpeak-software/canarycell-mcp-security-linter) + [PyPI](https://pypi.org/project/canarycell/) + [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.redpeak-software%2Fcanarycell-action/versions/latest) · **TraceKeel** [`tracekeel-action`](https://github.com/redpeak-software/tracekeel-action) + [PyPI](https://pypi.org/project/tracekeel/) + [Glama (`B`)](https://glama.ai/mcp/servers/redpeak-software/tracekeel-action) + [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.redpeak-software%2Ftracekeel-action/versions/latest) | [Apify MCP Security Auditor (`$0.10/audit`)](https://apify.com/redpeaksoftware/redpeak-mcp-security-auditor) · [604 MB/s WeightLock Go Launch (DEV.to)](https://dev.to/redpeaksoftware/scanning-multi-gb-safetensors-gguf-pytorch-pickle-models-at-604-mbs-in-pure-go-zero-python-16lc) · [MCP Security Benchmark (DEV.to)](https://dev.to/redpeaksoftware/static-mcp-security-auditing-before-install-real-prompt-injection-exfiltration-fixtures-24i1) · [MCP Security Sprint (`$1,500`)](#fixed-scope-engineering-sprints-direct-b2b-invoice) |
| **Observability & Ecommerce Tools** | **CardiGauge** [`cardigauge-action`](https://github.com/redpeak-software/cardigauge-action) + [PyPI `cardigauge`](https://pypi.org/project/cardigauge/) + [OTel Browser Checker](https://redpeaksoftware.com/otel-check) · [GroveMargin CSV Bleed Auditor](https://grovemargin.com/csv-bleed-auditor) · [Agent Skills (`SKILL.md`)](https://github.com/redpeak-software/skills) | [CardiGauge Offline Pack (`$29`, itch.io)](https://redpeaksoftware.itch.io/cardigauge-cardinality-guard) · [Apify Ecommerce QA Actors (`$0.10–$0.15/audit`)](https://apify.com/redpeaksoftware) · [9 Offline Tools on itch.io (`$15–$39`)](https://redpeaksoftware.itch.io/) · [Ecommerce QA Guide (DEV.to)](https://dev.to/redpeaksoftware/automating-e-commerce-feed-qa-supplier-price-diffs-variant-gap-checks-before-launch-37p0) · [Enterprise CI/Security Sprints (`support@redpeaksoftware.com`)](#fixed-scope-engineering-sprints-direct-b2b-invoice) |

---

## Pick Your Path

| Need | Start Here | Pricing |
| :--- | :--- | :--- |
| **Automated SQL/dbt PR merge blocking & USD budget caps** | **[QueryTroll Founding Team](https://querytroll.com/pricing)** (Live Now via Paddle) | `$199/mo` or `$1,990/yr` |
| **Free local CI / Go CLI / ML / IDE / MCP checks** | GitHub Marketplace Actions, Go static binaries, VS Code Marketplace & Open VSX extensions, and PyPI CLI/MCP packages | Free (MIT) |
| **On-demand hosted REST API or remote MCP tool** | [5 Apify Store Actors](https://apify.com/redpeaksoftware) — 1-click Try-It or `mcp.apify.com` | `$0.05–$0.15/audit` |
| **Offline desktop, CLI, Blender & studio packs** | [9 Instant-Download Tools on itch.io](https://redpeaksoftware.itch.io/) | `$15–$39` one-time |
| **Done-for-you CI & security guardrail rollout** | Fixed-scope engineering sprints below (direct B2B invoice) | `$1,250–$2,500` flat |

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

## Free MIT GitHub Actions, Go Static Binaries & ML Packages

Run deterministic, offline checks in pull requests or local terminals with zero external SaaS credentials.

| Tool / Repo | Focus | Release / Listing | Source |
| :--- | :--- | :--- | :--- |
| **QueryTroll Go Fast-CLI** | Zero-dependency Go SQL & dbt scanner (**14,054 SQL models/sec**, SARIF 2.1.0) | [`v1.0.0` Binary](https://github.com/redpeak-software/querytroll-go/releases/tag/v1.0.0) | [`querytroll-go`](https://github.com/redpeak-software/querytroll-go) |
| **QueryTroll ML Predictor** | Offline CatBoost + SQLGlot P50/P90 USD cost predictor + SHAP drivers | [PyPI `querytroll-ml==1.0.0`](https://pypi.org/project/querytroll-ml/) | [`querytroll-ml`](https://github.com/redpeak-software/querytroll-ml) |
| **WeightLock Go Scanner** | Pure-Go **604 MB/s** `.safetensors`/`.gguf`/PyTorch pickle RCE & AI-SBOM scanner | [`v1.0.0` Binary](https://github.com/redpeak-software/weightlock-go/releases/tag/v1.0.0) | [`weightlock-go`](https://github.com/redpeak-software/weightlock-go) |
| **QueryTroll SQL Cost Gate** | Snowflake & BigQuery SQL/dbt static cost & silent-correctness Action | [Marketplace](https://github.com/marketplace/actions/querytroll-sql-cost-gate) | [`querytroll-action`](https://github.com/redpeak-software/querytroll-action) |
| **CanaryCell Skill & MCP Security Gate** | Pre-install static + synthetic canary audit for `SKILL.md` and MCP servers | [Marketplace](https://github.com/marketplace/actions/canarycell-skill-mcp-security-gate) | [`canarycell-action`](https://github.com/redpeak-software/canarycell-action) |
| **TraceKeel Session Gate** | Local forensic flight recorder and CI gate for AI coding-agent transcripts | [Marketplace](https://github.com/marketplace/actions/tracekeel-session-gate) · [Glama (`B`)](https://glama.ai/mcp/servers/redpeak-software/tracekeel-action) | [`tracekeel-action`](https://github.com/redpeak-software/tracekeel-action) |
| **WeightLock Model Integrity** | Offline SHA-256 model directory lockfile, airgap audit, and receipts | [Marketplace](https://github.com/marketplace/actions/weightlock-model-integrity) | [`weightlock-action`](https://github.com/redpeak-software/weightlock-action) |
| **CardiGauge Cardinality Gate** | Offline OpenTelemetry, Prometheus, Datadog, and PromQL cardinality risk gate | CLI + MCP | [`cardigauge-action`](https://github.com/redpeak-software/cardigauge-action) |

---

## Free IDE Extensions (VS Code Marketplace & Open VSX) & PyPI / MCP Packages

### Editor Extensions (VS Code, Cursor, Windsurf, VSCodium)

- **QueryTroll SQL Cost Linter:** [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=redpeak-software.querytroll-sql-cost-linter) · [Open VSX](https://open-vsx.org/extension/redpeak-software/querytroll-sql-cost-linter) — Inline Snowflake, BigQuery & dbt SQL cost squigglies (`100%` local, zero warehouse credentials).
- **CanaryCell MCP & Skill Security Linter:** [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=redpeak-software.canarycell-mcp-security-linter) · [Open VSX](https://open-vsx.org/extension/redpeak-software/canarycell-mcp-security-linter) — Inline prompt-injection, exfiltration & unpinned-launcher diagnostics for `SKILL.md`, `mcp.json`, and `claude_desktop_config.json`.

### PyPI CLI + Local stdio MCP Packages & Official MCP Registry

| Package | Install / Run | Official MCP Registry / Capabilities |
| :--- | :--- | :--- |
| [`querytroll` (`1.0.1`)](https://pypi.org/project/querytroll/) | `pip install querytroll` · `uvx querytroll --help` | [`io.github.redpeak-software/querytroll-action`](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.redpeak-software%2Fquerytroll-action/versions/latest) · SQL/dbt CLI + `querytroll-mcp` |
| [`querytroll-ml` (`1.0.0`)](https://pypi.org/project/querytroll-ml/) | `pip install querytroll-ml` | Offline CatBoost + SQLGlot P50/P90 USD predictor + SHAP drivers |
| [`canarycell` (`1.0.1`)](https://pypi.org/project/canarycell/) | `pip install canarycell` · `uvx canarycell --help` | [`io.github.redpeak-software/canarycell-action`](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.redpeak-software%2Fcanarycell-action/versions/latest) · `SKILL.md` & MCP scanner + `canarycell-mcp` |
| [`tracekeel` (`1.0.1`)](https://pypi.org/project/tracekeel/) | `pip install tracekeel` · `uvx tracekeel --help` | [`io.github.redpeak-software/tracekeel-action`](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.redpeak-software%2Ftracekeel-action/versions/latest) · [Glama (`B`)](https://glama.ai/mcp/servers/redpeak-software/tracekeel-action) · `tracekeel-mcp` |
| [`cardigauge` (`1.0.1`)](https://pypi.org/project/cardigauge/) | `pip install cardigauge` · `uvx cardigauge --help` | OTel/Prometheus/Datadog/PromQL cardinality gate + `cardigauge-mcp` |

---

## Free Zero-Upload Browser Tools, Agent Skills, Benchmarks & DEV.to Research

- **Agent Skills (`SKILL.md`, MIT):** [`redpeak-software/skills`](https://github.com/redpeak-software/skills) — install across Claude Code, Codex, Cursor, Windsurf, and OpenCode via `npx skills add redpeak-software/skills`
- **Zero-Upload Browser Linters (`connect-src 'none'`):**
  - [QueryTroll SQL Cost Linter](https://querytroll.com/sql-cost-linter) — Snowflake & BigQuery SQL cost checks in your browser
  - [GroveMargin CSV Bleed Auditor](https://grovemargin.com/csv-bleed-auditor) — Shopify & supplier catalog CSV margin checks in your browser
  - [Red Peak MCP Security Scanner](https://redpeaksoftware.com/mcp-audit) — Inspect MCP client configs locally in your browser
  - [Red Peak OTel Cardinality Checker](https://redpeaksoftware.com/otel-check) — Flag unbounded OpenTelemetry & Prometheus labels locally
- **Open-Source Benchmarks (MIT) & Engineering Write-Ups ([DEV.to](https://dev.to/redpeaksoftware)):**
  - [`querytroll-go`](https://github.com/redpeak-software/querytroll-go) + [`querytroll-ml`](https://github.com/redpeak-software/querytroll-ml) · [Scanning 14,054 dbt SQL Models/sec in Pure Go + Local CatBoost Cost Prediction](https://dev.to/redpeaksoftware/scanning-14054-dbt-sql-modelssec-in-pure-go-local-catboost-cost-prediction-zero-warehouse-5h3p)
  - [`sql-cost-antipatterns`](https://github.com/redpeak-software/sql-cost-antipatterns) · [We Scanned 30 Public dbt Repos With an Offline SQL Cost Linter](https://dev.to/redpeaksoftware/we-scanned-30-public-dbt-repos-with-an-offline-sql-cost-linter-here-is-what-actually-broke-1oc9)
  - [`mcp-security-benchmarks`](https://github.com/redpeak-software/mcp-security-benchmarks) · [Static MCP Security Auditing Before Install: Real Prompt-Injection & Exfiltration Fixtures](https://dev.to/redpeaksoftware/static-mcp-security-auditing-before-install-real-prompt-injection-exfiltration-fixtures-24i1)
  - [`weightlock-go`](https://github.com/redpeak-software/weightlock-go) · [Scanning Multi-GB Safetensors, GGUF & PyTorch Pickle Models at 604 MB/s in Pure Go](https://dev.to/redpeaksoftware/scanning-multi-gb-safetensors-gguf-pytorch-pickle-models-at-604-mbs-in-pure-go-zero-python-16lc)
  - [Automating E-Commerce Feed QA, Supplier Price Diffs & Variant Gap Checks Before Launch](https://dev.to/redpeaksoftware/automating-e-commerce-feed-qa-supplier-price-diffs-variant-gap-checks-before-launch-37p0)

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
- **Open-Source Repositories, Actions, Go CLIs, PyPI, VS Code Marketplace & Open VSX:** Licensed under the **MIT License** (see each repository's `LICENSE`).
- **Blender Add-Ons (`Game Asset Pre-Export QA Suite`, `Collection Catalog Turntable Renderer`):** Licensed under **GNU GPL-3.0-or-later** (`LICENSE` and full Python source included inside each download).
- **Commercial Offline Tools & Packs:** One-time purchase with license terms bundled inside each archive; no recurring subscription or telemetry required.
- **AS-IS Notice:** All diagnostics, cost predictions, security triage signals, and integrity receipts are provided **AS IS** without warranty of any kind.
- **Independence:** Red Peak Software LLC is an independent software publisher and is not affiliated with, endorsed by, or sponsored by GitHub, Microsoft (Visual Studio Marketplace), Apify, itch.io, PyPI, Open VSX, Glama, DEV.to, Snowflake, Google Cloud, dbt Labs, Shopify, Blender Foundation, OpenTelemetry, CNCF, Prometheus, Datadog, Anthropic, OpenAI, or Cursor.
