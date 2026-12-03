# LocLens — Local Data Analysis Platform (Desktop Edition, Beta)


**LocLens** is a desktop-grade data analysis application built on **Rust + Tauri 2 + Vue 3**, featuring a pure-Rust / Polars analytics core and machine-learning pipelines that cover the full chain: "data ingestion → cleaning & modeling → statistical/ML analysis → report delivery". All core computations run locally — **your data never leaves your machine, and privacy is self-provable**.

- **Platforms**: Linux x86_64 / Windows 10+ / macOS (see §5 Installation)
- **Core engine**: pure Rust + Polars vectorized engine; the ML portion can optionally call into a Python Bridge
- **Zero-dependency on a single machine**: core analysis runs fully without network access and with no external services

---

## Table of Contents

1. [Release Strategy & Current Scope](#1-release-strategy-and-current-scope)
2. [Beta Edition License Notes](#2-beta-edition-license-notes)
3. [Tasks the Desktop App Handles Standalone](#3-tasks-the-desktop-app-handles-standalone)
4. [Tasks Requiring Companion Components (not covered in this release)](#4-tasks-requiring-companion-components-not-covered-in-this-release)
5. [Installation (Beta desktop)](#5-installation-beta-desktop)
6. [User Manual (Step by Step)](#6-user-manual-step-by-step)
7. [FAQ (Frequently Asked Questions)](#7-faq-frequently-asked-questions)
8. [Licensing and Support](#8-licensing-and-support)

---

## 1. Release Strategy and Current Scope

**Only the desktop edition (LocLens Desktop, Beta) is being released at this time.** Other components will be provided in subsequent releases; obtain the installers for your platform and the integrity manifest (MANIFEST.json) through official channels.

### 1.1 Released (delivered with this README)

| Component | Form | Notes |
|------|--------|------|
| **loc-lens Desktop** | Tauri 2 GUI | Single binary, shipping the analytics engine, streaming pipelines and a REST server; users just double-click to launch and can use every feature described in this document |

In the Beta edition the guard layer (`src-tauri/src/edition/guard.rs`) unlocks all features ("all features unlocked"); core data analysis is fully operable on a single machine with no network. On expiry the app automatically degrades to Community (see §2).

### 1.2 Components to be released later (**unavailable** in the current version; this manual does not cover their usage)

The following components are already implemented and compile cleanly in the source tree (see the `release-components/` directory and `component-usage-guide.md` in the repository), but they will be shipped as separate deliverables. **Until you receive the corresponding installer, the related pages in the desktop app will show "requires service X" or fail to complete**:

| # | Component | Crate / Location | Purpose |
|---|--------|--------------|------|
| 1 | **loc-lens-server** | `src-tauri/bin/loclens-server.rs` (feature `rest-api`) | Headless REST server for web front ends / CI / other language integrations |
| 2 | **loc-lens-cli** | `src-tauri/bin/loclens-cli.rs` (feature `cli-mode`) | Command-line data operations (DuckDB engine) |
| 3 | **loc-lens-coordinator** | `distributed/coordinator/` | gRPC cluster scheduling: task dispatch and state synchronization |
| 4 | **loc-lens-worker** | `distributed/worker/` | Cluster worker that executes tasks dispatched by the coordinator |
| 5 | **team-server** | `server/team-server/` | Team seat pool + approval chain + collaboration (WebSocket / HTTP) |

> **In other words**: every feature marked "✅ Beta" in the desktop edition is usable as-is; any feature that depends on the remote components above should be enabled only after that component has been released (a detailed list is in §4).

---

## 2. Beta Edition License Notes

**The Beta edition unlocks all features at the guard layer.** Key facts:

- `src-tauri/src/edition/edition.rs` defines `LicenseVersion::{Beta, Community, Pro, Team, Enterprise}`; Beta is the lowest tier value-wise.
- In `src-tauri/src/edition/guard.rs`, every `guard_*` / `require_edition(...)` check **short-circuits and allows** Beta: "Beta — full Enterprise parity, always allowed (u8::MAX, short-circuit)", "Beta has full access" (see guard.rs:174, 565–680).
- `quota_for(Beta)` returns 0 for numeric fields, but that 0 is **not** a cap — it is overridden by the edition-branch short-circuit in the guard layer. In practice, using Beta imposes no limits on number of projects / models / exports, etc. (Beta-only path, see `edition.rs:92–160`).

### Beta Expiry Behavior

- `BETA_EXPIRES_AT` (a compile-time-injected timestamp) controls the Beta validity window; enabled by feature `beta-expiry`.
- `usage.rs::is_beta_expired()` is called on every startup and at command entry points; once expired, the app automatically degrades to **Community** (see `edition.rs:393–397`, `resolve_effective_tier`).
- Builds without the `beta-expiry` feature: `is_beta_expired()` always returns false, i.e. it never expires.

> **For end users**: during the Beta window, all pages / features are available. After expiry, the app automatically switches to Community (some Pro/Team/Enterprise-only features will be rejected by the guards); at that point we recommend switching to an official license. See FAQ Q1 in §7.

---

## 3. Tasks the Desktop App Completes On Its Own (Beta ✅)

The following tasks are completable on a **single machine with no network** — this is the core delivery scope of the current release. Each item maps directly to an entry in the front-end navigation:

### 3.1 Data Ingestion & Preparation

| Task | Front-end entry point |
|------|-----------|
| Import local files (CSV / JSON / Parquet / Excel / SAS) | `Sidebar → Data Foundation → Data Sources` |
| Connect to local SQLite / DuckDB | `Sidebar → Data Foundation → Data Sources` |
| Unified project & dataset management, archiving & reuse | `Sidebar → Data Foundation → Project Management` |
| Drag-and-drop six-step cleaning flow (type conversion → diagnosis → cleanup → validation → save → rule iteration) | `Sidebar → Data Foundation → Data Cleaning` |

> **Note**: Remote databases (MySQL / Postgres / MongoDB / ClickHouse / Oracle) are also callable under the Beta guard layer, but the target database must be reachable; this counts as an "extension beyond local files".

### 3.2 Querying & Exploration

| Task | Front-end entry point |
|------|-----------|
| Interactive SQL queries (local embedded engine) | `Sidebar → Data Foundation → SQL Query` |
| Polars DataFrame scripting (filter/group/sort/merge/pivot…) | `Sidebar → Data Foundation → Polars Query` |
| ECharts visualization (bar / line / pie / heatmap / scatter / map, etc.) | `Sidebar → Data Products → Visualization` |
| Jupyter-like Notebook: interactive code cells mixed with charts | `Sidebar → Data Products → Notebook` |

### 3.3 Analysis & Modeling (fully enabled in Beta)

| Task | Front-end entry point |
|------|-----------|
| **Descriptive statistics**: frequency / central tendency / dispersion / distribution shape + charts | `Sidebar → Analysis & Modeling → Descriptive Analysis` |
| **Feature engineering**: selection (variance/mutual information/RFE), importance, date extraction and binning/encoding | `Sidebar → Analysis & Modeling → Feature Engineering` |
| **ML Studio**: create model → train → evaluate → predict (including K-Means++ / GMM / DBSCAN unsupervised + logistic/SVM/tree families, etc.) | `Sidebar → Analysis & Modeling → ML Studio` |
| **Workflow orchestration**: visual DAG chaining "cleaning → features → model → export" into a reusable pipeline | `Sidebar → Analysis & Modeling → Workflows` |
| **Time-series forecasting**: Prophet / ARIMA / ETS + time-lag decomposition (STL/Holt-Winters) | `Sidebar → Analysis & Modeling → Time Series Forecasting` |
| **Time-series diagnostics**: ACF/PACF, white-noise Ljung-Box, seasonality tests | `Sidebar → Analysis & Modeling → Time Series Diagnosis` |
| **Clustering analysis**: K-Means++, GMM, DBSCAN + silhouette evaluation | `Sidebar → Analysis & Modeling → Clustering` |
| **Statistical inference**: t-test / ANOVA / Kruskal-Wallis / χ² / Fisher exact / multiple-comparison correction | `Sidebar → Analysis & Modeling → Statistical Inference` |
| **PCA / SVD decomposition** + loading-matrix interpretation | `Sidebar → Analysis & Modeling → PCA / Principal Components` |
| **Normality tests**: Shapiro-Wilk / Anderson-Darling / D'Agostino-Pearson | `Sidebar → Analysis & Modeling → Normality Tests` |
| **Model evaluation center**: classification (PR-ROC/AUC/KS), regression (RMSE/MAE/R²), cluster silhouette, time-series MAPE | `Sidebar → Analysis & Modeling → Model Evaluation` |
| **Optimization advice**: rule-library-style recommendations aimed at business objectives | `Sidebar → Analysis & Modeling → Optimization Advice` |

### 3.4 Industry Solutions (Beta ✅)

- E-commerce retail: A/B testing + market-basket analysis + inventory turnover — `Sidebar → Industry Solutions → ecommerce`
- Financial risk: scorecard modeling + VaR / Monte-Carlo + fraud detection evaluation — `Sidebar → Industry Solutions → finance`
- Internet products: funnel / retention cohort / LTV — `Sidebar → Industry Solutions → internet`

### 3.5 Data Governance & Compliance (Beta ✅)

| Task | Front-end entry point |
|------|-----------|
| Data catalog, field lineage tracking | `Sidebar → Data Governance → Data Catalog / Data Lineage` |
| Data quality dashboard (coverage/nulls/duplication rate/distribution drift) | `Sidebar → Data Governance → Data Quality Dashboard` |
| Compliance & privacy: evidence-package export, row-level sensitivity tagging | `Sidebar → Data Governance → Compliance & Data Privacy` |

### 3.6 Automation (Beta ✅)

| Task | Front-end entry point |
|------|-----------|
| Report generator (Markdown/PDF/HTML/SVG/PNG) + analysis-center aggregation | `Sidebar → Automation & Streaming → Report Generator / Analysis Center` |
| Scheduled jobs (Cron expressions, triggering local pipelines or ML training) | `Sidebar → Automation & Streaming → Scheduling Center` |
| Real-time stream processing: HTTP Ingest + StreamHub Kafka/MQTT bridgeing (in-process local consumption) — `Sidebar → Automation & Streaming → StreamHub / Realtime` |

### 3.7 System / Account

| Task | Front-end entry point |
|------|-----------|
| Local multi-user + RBAC (admin/approver/reader) | `Sidebar → Collaboration & Multi-User → Role Management` |
| Approval panel (local approval, no team-server required) | `Sidebar → Collaboration & Multi-User → Approval Panel` |
| Notification center / file locks / workspace discovery (same-LAN P2P) | `Sidebar → Collaboration & Multi-User → …` |
| Security center: password policy, TOTP, audit logs | `Sidebar → System → Security` |
| License management, ROI/TCO estimation, getting-started tutorials and help center | `Sidebar → System → Product & Purchase / Help Center` |

> **One-line self-check command** (for development-side verification; users can skip):
```bash
# Verify the Beta guard-layer short-circuit (grep "all features unlocked" guard.rs)
grep -nE "full access|short-circuit" src-tauri/src/edition/guard.rs | head
```

---

## 4. Tasks Requiring Companion Components (not covered in this release)

The tasks below exist in the desktop UI but **depend on components that will be released separately later**. Until those components are released and deployed, the relevant pages will show "unavailable / service not connected / insufficient license". This is part of the product plan, **not a Beta feature defect**.

| Capability | Required external component | Current desktop status |
|------|-----------------|--------------------|
| **Distributed cluster compute** (large-table join across nodes, parallel ML training) | `loc-lens-coordinator` + at least 1 `loc-lens-worker` (gRPC / optional mTLS) | The "Cluster Management" and "Task Monitoring" sidebar pages work, but you must first deploy coordinator/worker and point the app to their addresses |
| **Team seat-pool licensing** (multiple people sharing one license, 1h-TTL seat lease, concurrency limits) | `team-server` (HTTP + WebSocket) | The "Team Center → My Seats / Task Board" pages exist; standalone Beta has no concept of seats |
| **Cross-node approval chains** (multi-step approvals, server-side state machine) | `team-server` (T0 sub-service) | The local "Approval Panel" supports single-step only; multi-level chains depend on team-server |
| **Web / CI remote calls** (using LocLens as an HTTP service) | `loc-lens-server` (headless REST, feature `rest-api`) | Not enabled by default in the Beta desktop edition |
| **Command-line batch jobs** (scripted ETL, cron batch runs) | `loc-lens-cli` (DuckDB + Pro/Team license) | Out of scope for this release |
| **Activation-code issuance / license ops** | `license-gen` (a tooling component, not a user-facing one) | For administrators; end users activate offline via "Product & Purchase" |

> **Rule of thumb**: any task that needs to "connect to a service on another host" → wait for the corresponding component release. Any task that can "run locally in-process" → usable directly in Beta.

---

## 5. Installation (Beta desktop)

**How to obtain**: closed-source release model; `git clone` installation is not offered. Download the installer for your platform from official channels. Every Release ships a `MANIFEST.json` (authoritative SHA256 list) for integrity verification.

### 5.1 System Requirements

| Item | Minimum requirement |
|----|-----------|
| Linux | x86_64, glibc 2.31+, ~500 MB free disk space |
| Windows | Windows 10 / 11 (x64) |
| macOS | Apple Silicon / Intel (see the official release page) |
| Memory | ≥ 8 GB recommended (≥ 32 GB recommended for large-table ML training) |
| Network | **Zero network needed for core analysis**; a one-time connection is only required when enabling Team seats / auto-updates (all support offline deployment) |

### 5.2 Per-Platform Installation Steps

#### Linux x86_64 (`.deb` / AppImage)
1. Download the installer and verify it:
   ```bash
   sha256sum -c MANIFEST.json        # proceed to the next step only if OK
   sudo dpkg -i loclens_0.3.0_amd64.deb    # .deb method
   # Or AppImage:
   chmod +x LocLens-0.3.0.AppImage && ./LocLens-0.3.0.AppImage
   ```
2. Launch **LocLens** from the "Applications" menu.

#### Windows 10+ (`.exe` NSIS / `.msi`)
1. Double-click `loclens-installer.exe` and click Next through the wizard.
2. Or silent install:
   ```powershell
   msiexec /i loclens.msi /qn        # run in an administrator terminal
   ```
3. Launch **LocLens** from the desktop / Start menu.

#### macOS (`.dmg`)
1. Open the `.dmg` and drag **LocLens** into `Applications`.
2. If Gatekeeper blocks the first launch: `System Settings → Privacy & Security → Open Anyway`.

### 5.3 First Run

- On first launch, the desktop edition generates its configuration and license in the user's home directory:
  - Linux / macOS: `~/.config/loclens/license.json` (Beta auto-issues a local license by default)
  - Windows: `%APPDATA%/loclens/license.json`
- The Beta validity window is determined by the compile-time `BETA_EXPIRES_AT`; no activation code is required. See §2.


---

## 6. User Manual (Step by Step)

> **Guiding principle**: every step follows "which sidebar item to click → what to fill in / which button to press on the page → what result you see". If something goes wrong, first check the `📖 Guide` panel at the top-right of that feature (every analysis page ships with its own built-in help — just copy it). All pages are available by default in the Beta edition.

### 6.0 Launch & First Look

1. Start the **LocLens** desktop app.
2. The left sidebar has nine major groups from top to bottom: `Overview · Data Foundation · Analysis & Modeling · Data Products · Industry Solutions · Data Governance · Automation & Streaming · Collaboration & Multi-User · Team Center · System` (see `App.vue navItems`).
3. The right side is the content area; the top shows the working title of the current page.
4. The bottom status bar shows the license edition (Beta) and the current user.

### 6.1 Step one — Import your data (the prerequisite for all analysis)

> Corresponds to sidebar: `Data Foundation → Data Sources`

**Scenario A: local file (recommended)**
| Step | What you do on screen | Result |
|---|------------------|------|
| 1 | Click **"Add Data Source"** at the top-right | A form pops up |
| 2 | Fill in **Name** (e.g. `my_data`) | — |
| 3 | Pick a **Type**: csv / json / parquet / excel / sas | — |
| 4 | Fill in **File path** (e.g. `/home/user/data.csv`; on Windows use `C:\data\a.csv`) | — |
| 5 | Click **Submit** | A new row appears in the list |
| 6 | Click **"Preview"** on that row | First 50 rows pop up; verify column names and values |
| 7 | Click **"Load"** on that row | The file is read into memory and available on other pages |

> ⚠️ Under Beta, local files are **free, with unlimited uses**. Remote databases such as MySQL/Postgres/MongoDB/ClickHouse are also usable under the Beta guard (the Pro gate at datasource.rs:41 only applies to "external database connections"; Beta is short-circuited and allowed by the guard).

**Scenario B: SQLite / DuckDB**
Pick type `sqlite` and enter the path of the `.db` file; then **Preview → Load** in the same way.

### 6.2 Step one (cont.) — Clean dirty data

> Corresponds to sidebar: `Data Foundation → Data Cleaning`

The top of the page presents a six-step workflow (authoritative text from i18n key `cleaning.subtitle`): **manually convert data types → diagnose → clean → validate → save & rollback → iterate rules**. Each step is an independent card: fill parameters → click **Run** → see result statistics and before/after row counts on the right. After cleaning, click **Save / Apply** so that downstream pages can work from the clean dataset.

### 6.3 Step one (cont.) — Interactive querying

Pick either of two paths (both fully functional, both support export):

| Entry point | Fits the scenario of… |
|------|----------|
| `SQL Query` | When a single SELECT/FROM/WHERE statement does the job; the page has a built-in **📖 SQL Guide** drawer — open it and copy an example |
| `Polars Query` | Don't know SQL? Click through the five cards filter / group / sort / select / export, fill in the controls → Run |

> 📌 Typical Polars-page example (verbatim from i18n key `polars.gExampleText`): switch to the **Filter** tab → age column + gt + 30 → run → preview the first 100 rows → choose CSV + path `/tmp/result.csv` → export.

### 6.4 Modeling — Run a full ML pipeline with one command

> Corresponds to sidebar: `Analysis & Modeling → ML Studio (Workflows)`

| Step | Action |
|---|------|
| 1 | Top **Name** = `sales_predict` (used as the model registration name) |
| 2 | Pick **Data source** in the dropdown (the one loaded in 6.1, e.g. `my_data`) |
| 3 | Fill in the **target column** (the column to predict; classification e.g. `label`, regression e.g. `price`) |
| 4 | Pick **Task type**: classification / regression |
| 5 | Pick an **algorithm**: Random Forest / Logistic Regression / Decision Tree / XGBoost / Linear Regression (official suggestion: classification → Random Forest, regression → Linear Regression) |
| 6 | Set the **test-set ratio** between 0.1–0.5; default 0.20 |
| 7 | Click **Auto-detect features** first: the system proposes candidate feature columns and shows a JSON panel |
| 8 | Click **Run** |

Execution proceeds through 6 steps in order (the page shows a progress bar plus pending/running/completed/failed status lights):

1. Feature selection → 2. Data split → 3. Model training → 4. Model evaluation → 5. ONNX export → 6. Model registration

Any failed step lands in the **🚨 Dead Letter queue**; open it to see the error message and retry. When everything finishes, the **Workflow Result** card shows JSON evaluation scores (classification: acc / F1; regression: R² / MSE).

### 6.5 Descriptive Analysis — Quickly learn what your data looks like

> `Analysis & Modeling → Descriptive Analysis`

Typical flow: select a dataset → tick numeric + categorical columns → click **Compute** → the page displays six tabs (frequency, central tendency, dispersion, distribution shape, correlation, outliers). Each tab carries its own ECharts chart. Use **Export** at the top-right for one-click Markdown / PNG / PDF output.

### 6.6 Statistical Inference — t / ANOVA / χ² / Kruskal-Wallis

> `Analysis & Modeling → Statistical Tests`

Select a dataset and two/multiple columns → choose a test-method card (t one-tailed / paired-t / ANOVA / Kruskal-Wallis / Fisher exact / χ²) → **Run** → the result table includes p-values, effect sizes, and multiple-comparison correction (BH/FDR). p < 0.05 is highlighted green; p ≥ 0.1 is highlighted red.

### 6.7 Time-Series Forecasting — Prophet / ARIMA / ETS

> `Analysis & Modeling → Time Series Forecasting`

1. Select a dataset + **date column** + **value column**.
2. Choose an algorithm (Prophet / ARIMA / Holt-Winters / ETS) + **frequency** (D/W/M).
3. **Decomposition tab**: STL/Holt produces Trend / Seasonal / Residual curves.
4. **Forecast tab**: fill in the horizon → Run → outputs point forecasts for the next N periods + a 95% CI band.
5. **Compare tab**: plots multiple models over the same window so you can see which fits best.

### 6.8 Clustering — K-Means++ / GMM / DBSCAN

> `Analysis & Modeling → Clustering`

Select a dataset and numeric columns → algorithm dropdown (including initial-centroid sampling parameters) → **Run** → output:
- silhouette score (a measure of cluster quality; higher is better)
- ELBO / BIC (GMM)
- scatter plot with cluster colors + red crosses marking K-Means centroids

Under Beta, clustering goes through `commands/clustering.rs` with no edition check — usable under any license.

### 6.9 PCA / Principal Components

> `Analysis & Modeling → PCA / Principal Components`

Select data + the number of numeric columns → set retained components (e.g. 0.85 cumulative explained variance) → **Run** → outputs the eigenvalue/loading matrix, a scree plot, and a scatter plot of the first two principal components.

### 6.10 Industry Solutions — The three big templates: E-commerce / Finance / Internet

> Three entries under the `Industry Solutions` group; each is "preset data contract + one-click Run":

- **E-commerce** (`/industry/ecommerce`): A/B experiment significance · market-basket association rules · RFM segmentation
  - Built-in i18n guide `ecom.guideHeadline` — "📖 E-commerce Retail Industry Solution Guide"
- **Finance** (`/industry/finance`): scorecards (Logistic/Poisson + Weight of Evidence) · VaR (Monte Carlo / parametric, incl. stress testing) · anti-fraud (rule hits + anomaly scores)
- **Internet** (`/industry/internet`): Funnel · Retention Cohort · LTV

The operating pattern is always three steps: **fill in the data-column mapping → Run → read the conclusion card**. The right-hand panel on each page quotes the i18n `guide*` text verbatim — no guessing needed.

### 6.11 Report Delivery — One-click PDF / Markdown / PNG

| Entry point | Purpose |
|------|------|
| `Automation & Streaming → Analysis Center` | Aggregates every analysis you've run, archived by topic |
| `Automation & Streaming → Report Generator` | Choose a template (KPI/charts/Markdown) → fill in title and audience → **Export** as PDF / HTML / SVG / PNG / Markdown |

### 6.12 Scheduled Jobs — Let tasks run themselves

> `Automation & Streaming → Scheduling Center`

1. Click **New Schedule**.
2. Name + trigger mode (one-shot / Cron).
3. Cron example: `0 9 * * 1` = every Monday at 9:00.
4. Task body: point to any ML workflow / Analysis Center entry / Polars script.
5. **Enable** → the status bar shows the next run time.

### 6.13 Multi-User / RBAC (Beta ✅)

| Entry point | Key permissions |
|------|----------|
| `Collaboration & Multi-User → Role Management` (admin only) | Create accounts; assign one of the three preset roles: admin / approver / reader |
| `Collaboration & Multi-User → Approval Panel` (approver/admin) | Single-step local approval; multi-level chains require team-server (§4) |
| `Collaboration & Multi-User → File Lock Management` | Shared/exclusive read locks on the same file; leases expire by TTL automatically |
| `Collaboration & Multi-User → Workspace Discovery` | Same-LAN UDP broadcast registration / ping / join requests (P2P) |

> ⚠️ Local approval ≠ team-server server-side approval: the former is an in-process state machine, ready to use in Beta; the latter depends on the **team-server** component in §4 — cross-person approval chains must wait.

### 6.14 License / Activation Management

- `System → Product & Purchase`: shows the current Beta expiry date (if `BETA_EXPIRES_AT` was not set at compile time, it displays "permanent").
- After receiving an official activation code: click **Activate** → paste the Base64 string → once RSA verification passes it takes effect immediately (guard.rs uses `verify_paid_signature`).
- Offline activation requires no network; it only uses the local public key + `public.pem`.

### 6.15 Help & Tutorials (Beta ✅)

- `System → Help Center`: built-in illustrated tutorials covering every page in this manual.
- `System → Getting Started`: a step-by-step walkthrough from an admin perspective.
- Dashboard: **ROI Calculator / TCO Modeler** (admin) — quantitative argumentation tools for reporting upward.

---

## 7. FAQ (Frequently Asked Questions)

**Q1. What's the difference between Beta and the official editions (Pro / Team / Enterprise)?**
- **Permissions**: Beta ≥ all tiers; `edition_level(Beta) = u8::MAX` (`src-tauri/src/edition/edition.rs:1260`), so every `require_edition(min)` check passes for Beta. Put differently: **anything you could use on Pro / Team, you can use on Beta**.
- **Validity**: determined by compile-time `BETA_EXPIRES_AT`; after expiry it automatically degrades to Community (some Pro/Team/E-only features are rejected). See §2.

**Q2. Why do the "Cluster Management / Team Seats / Web API" pages not respond when I click them?**
In Beta, **authorization passes the guard layer**, but actually executing the task **requires the corresponding out-of-process component to be online**: coordinator + worker (`§1.2 #3/#4`), team-server (`#5`), loc-lens-server (`#1`). This is not a bug — it is the product state of "standalone Beta + remote components not yet released"; see §4.

**Q3. Do the classification / regression / clustering algorithms in ML Studio all count as part of Beta?**
- **Yes, all of them**: `ml.rs / clustering.rs / commands/*.rs` allow Beta (Beta = u8::MAX).
- The difference is "capability vs hardware cost": small datasets (< 10M rows) complete on a single machine in seconds; for large tables we recommend ≥ 32 GB RAM, or waiting for the **coordinator + worker** cluster components to be released before switching to distributed mode.

**Q4. Will my data leak locally?**
- Core analysis (Polars / SQL / ML) all happens inside this process and in local RAM; no outbound requests are made.
- The REST Server (`feature rest-api`) listens on localhost only by default; LAN broadcasts are limited to workspace discovery (UDP).
- See the "Compliance & Data Privacy" chapter under `Docs/`.

**Q5. Can I build my own development version?**
Yes, but **we do not recommend end users do this** — official Releases already ship full optimizations (fat LTO + stripped symbols) with a Beta license injected (`BETA_EXPIRES_AT`). Development-side builds should go through the internal CI pipeline; see `scripts/` for the relevant scripts.

**Q6. Linux .deb won't open after install / Windows UAC prompt?**
- Linux: make sure `glibc ≥ 2.31` and that dependencies `libgtk-3 libwebkit2gtk-4.0` are installed (Tauri GUI).
- Windows: right-click → run once as administrator, or add `%APPDATA%/loclens/` to your antivirus allowlist.

**Q7. How do I check the Beta license expiry date?**
`System → Product & Purchase` shows `expires_at`; or in a terminal run `cat ~/.config/loclens/license.json | grep expires_at` (Windows: `%APPDATA%/loclens/license.json`). If it returns `0`, that means feature `beta-expiry` was not set at compile time → never expires.

**Q8. I already have a Pro license — can I still enjoy the Beta features alongside it?**
Yes. The tier level is Beta ≥ Pro ≥ Team; everything keeps working until your official license expires, and the Beta short-circuit (u8::MAX) guarantees no feature loss from any "tier rollback".

---

**README version**: shipped with LocLens v0.3.0 · workspace v0.2.0 · generated on 2026-12-03.

*— End of README —*
