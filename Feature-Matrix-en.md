# LocLens Feature Matrix

## 1. Core Analysis Features


| Feature | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| CSV / Excel data import | ✅ | ✅ | ✅ | ✅ |
| Parquet / Feather input/output | ✅ | ✅ | ✅ | ✅ |
| JSON / CSV import/export | ✅ | ✅ | ✅ | ✅ + API gateway push |
| Data ingestion robustness (encoding detection / delimiter inference / skip-bad-rows) | ✅ | ✅ | ✅ | ✅ |
| Descriptive statistics (mean/median/quartiles/skewness & kurtosis) | ✅ | ✅ | ✅ | ✅ + accelerated for large wide tables |
| Descriptive statistics — multi-type summary (numeric/string/date) | ✅ | ✅ | ✅ | ✅ |
| Pearson / Spearman correlation matrix | ✅ | ✅ | ✅ | ✅ + parallel computation |
| Cramér's V / VIF collinearity detection | ✅ | ✅ | ✅ | ✅ |
| t-test (independent/one-sample/paired) | ✅ | ✅ | ✅ + batch queue | ✅ |
| ANOVA / Kruskal-Wallis multi-group comparison | ✅ | ✅ | ✅ + batch queue | ✅ |
| Chi-square independence / goodness-of-fit tests | ✅ | ✅ | ✅ + batch queue | ✅ + FDR/Bonferroni correction |
| Multi-dimensional drill-down (multi_dimension_slice) | ✅ | ✅ | ✅ | ✅ + tree-shaped dimensions |
| Attribution decomposition (decompose_attribution) | ✅ | ✅ | ✅ | ✅ |
| Anomaly detector (proactive insight engine) | ✅ | ✅ | ✅ | ✅ + enterprise rules |
| Attribution scan (generate_report P9-09/10) | ✅ | ✅ | ✅ | ✅ + audit alignment |
| LLM-polished reports (generate_report_polished) | ✅ | ✅ | ✅ | ✅ |
| K-Means++ clustering (elbow method/silhouette coefficient) | ✅ Native | ✅ + Python Bridge | ✅ + incremental warm start | ✅ + distributed |
| DBSCAN native clustering | ✅ | ✅ | ✅ | ✅ |
| GMM clustering (BIC/AIC model selection) | ✅ | ✅ | ✅ | ✅ |
| Logistic Regression / Decision Tree | ❌ | ✅ Rust Native | ✅ | ✅ |
| XGBoost / Sklearn adapter | ❌ | ❌ | ✅ + Python Bridge | ✅ |
| ONNX Runtime inference and batch serving | ❌ | ❌ | ❌ | ✅ |
| Exponential smoothing forecasting (simple/double/triple) | ✅ | ✅ | ✅ | ✅ |
| MAE/RMSE/MAPE automatic model selection | ✅ | ✅ | ✅ | ✅ |
| ARIMA / ETS bridge | ❌ | ❌ | ✅ | ✅ |
| Prophet / custom model library | ❌ | ❌ | ❌ | ✅ |
| Feature engineering: standardization/binning/encoding | ❌ | ✅ Rust Native | ✅ | ✅ + UDF |
| Feature engineering: TF-IDF/polynomial/crossing/rolling windows | ❌ | ✅ Rust Native | ✅ | ✅ + UDF |
| Feature engineering: sklearn.feature_selection | ❌ | ❌ | ✅ + Python Bridge | ✅ |
| Inventory optimization (EOQ/safety stock/reorder point) | ✅ | ✅ | ✅ | ✅ + batch combinations |
| Pricing optimization / resource allocation | ✅ | ✅ | ✅ | ✅ |
| Optimization report generation (generate_optimization_report) | ✅ | ✅ | ✅ | ✅ |
| E-commerce analytics suite (A/B testing / market-basket Apriori / inventory turnover) | ✅ Native | ✅ | ✅ + custom dimensions | ✅ |
| Internet analytics suite (LTV/Cohort/Funnel) | ✅ | ✅ | ✅ + custom dimensions | ✅ + fraud risk control |
| Financial analytics suite (VaR/CVaR/credit scorecard WOE/IV/LR) | ✅ | ✅ | ✅ + custom dimensions | ✅ |
| Polars SQLContext queries | ✅ | ✅ + cancel/timeout | ✅ | ✅ |
| DuckDB complex query routing (JOIN/CTE/window functions) | ✅ | ✅ + cancel/timeout | ✅ + partition-aware | ✅ MPP + Pushdown |
| Rule-based NLQ (P8.2 parser / MetricDefinition) | ✅ | ✅ | ✅ | ✅ |
| LLM fallback queries (llm_nlq_fallback) | ❌ | ✅ OpenAI API | ✅ | ✅ + JOIN intent governance |
| Interactive chart exploration (filter/sort/aggregate) | ✅ | ✅ | ✅ | ✅ |
| Custom analysis templates (template.rs) | ✅ | ✅ | ✅ | ✅ |
| Data tables loaded concurrently | ◐ 1 | ◐ 3 | ◐ 5 | ✅ unlimited |
| UI multi-language (zh-CN/en-US, extensible) | ✅ | ✅ | ✅ | ✅ + white-label language packs |
| Performance benchmarking (benches/fixtures + criterion) | ◐ local scripts | ◐ CI comparison | ◐ | ✅ SLA baseline |

## 2. Data Governance and Metadata


| Feature | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| Data catalog / data asset inventory | ❌ | ❌ | ❌ | ✅ |
| Data lineage and impact analysis | ❌ | ❌ | ❌ | ✅ |
| Business glossary / metric definition management | ❌ | ❌ | ❌ | ✅ |
| Data quality rules and anomaly flagging | ❌ | ◐ basic validation | ◐ team rules | ✅ enterprise rule set + audit |
| Metadata search with permission awareness | ❌ | ❌ | ❌ | ✅ |

## 3. Data Output and Delivery

| Feature | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| CSV / PNG export | ✅ | ✅ | ✅ | ✅ |
| Excel (.xlsx) formatted export | ❌ | ✅ | ✅ | ✅ |
| Parquet / Feather output | ✅ | ✅ | ✅ | ✅ |
| HTML report generation | ❌ | ✅ | ✅ | ✅ |
| PDF report export | ❌ | ✅ | ✅ | ✅ |
| PPT (.pptx) slide export | ❌ | ◐ manual template | ✅ automated templates | ✅ white-label customization |
| Export fidelity contract (Excel formulas/charts/conditional formatting, PDF vector output, PNG resolution caps) | ◐ basic CSV/PNG | ✅ explicit fidelity documentation | ✅ | ✅ |
| Batch export (multi-file / scheduled) | ❌ | ✅ | ✅ | ✅ |
| Output branding watermark removal | ❌ (watermarked) | ✅ | ✅ | ✅ |
| Custom logo / color scheme | ❌ | ✅ | ✅ | ✅ white-label |
| Export file metadata (author, timestamp) | ◐ fixed values | ✅ configurable | ✅ | ✅ |

## 4. Automation and Integration

| Feature | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| CLI command-line interface | ❌ | ✅ | ✅ | ✅ |
| REST API (local HTTP server) | ❌ | ✅ | ✅ | ✅ |
| REST API stability contract (OpenAPI, versioning, deprecation policy, error-code documentation) | ❌ | ◐ OpenAPI + versioning | ✅ + rate limiting | ✅ + API gateway/developer portal |
| Python / JS plugin SDK | ❌ | ◐ read-only | ◐ read/write | ✅ full access + signature verification |
| Task scheduler (Cron-style) | ❌ | ✅ local scheduling | ✅ central queue | ✅ enterprise scheduling integration |
| Scheduler reliability semantics (failure retry, task persistence, crash recovery, missed-run compensation) | ❌ | ◐ basic retry + persistence | ✅ exponential backoff + compensation strategy | ✅ + DAG dependencies + checkpointing |
| Batch processing pipeline (multi-step ETL) | ❌ | ◐ single-file pipeline | ✅ multi-source pipeline | ✅ DAG visual orchestration |
| Webhook triggers (outbound/inbound) | ❌ | ◐ outbound | ✅ inbound/outbound | ✅ |
| Webhook authentication (HMAC / JWT / signature verification) | ❌ | ◐ outbound signing | ✅ inbound HMAC/shared secret | ✅ JWT/signature verification + dead-letter queue |
| Email / IM report push | ❌ | ◐ SMTP | ✅ + multi-channel | ✅ + SSO-authenticated push |
| Scheduled snapshots / data archiving | ❌ | ✅ | ✅ | ✅ + compliance retention policies |
| External database connections (JDBC/ODBC) | ❌ | ◐ PostgreSQL | ✅ + MySQL/MSSQL | ✅ Oracle/Snowflake — **connector framework** complete (command + audit); 🗺️ **roadmap**: native drivers (oraclesql/snowflake connectorx) + integration tests |
| Third-party ecosystem integrations (ServiceNow / Jira / Slack / Teams / Tableau / Power BI) | ❌ | ◐ outbound Webhook/SMTP | ◐ basic Webhook/IM | ✅ Webhook/IM push implemented; 🗺️ **roadmap**: native ServiceNow/Jira/Tableau/PowerBI connectors (zero implementation across the repo, not delivered this cycle) |
| Enterprise API gateway (quotas, developer portal, lifecycle management) | ❌ | ❌ | ◐ basic quotas | ✅ |

## 5. Collaboration and Multi-User

| Feature | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| Single-user local use | ✅ | ✅ | ✅ | ✅ |
| Multi-account switching on one machine (isolated workspaces) | ❌ | ✅ | ✅ | ✅ |
| LAN shared workspace (file-lock mode) | ❌ | ❌ | ◐ 5 seats | ❌ |
| File-lock conflict resolution (conflict detection, prompts, lock timeout, preemption rules) | ❌ | ❌ | ✅ detect/prompt/timeout/preempt | ✅ stronger conflict auditing |
| Role definitions (analyst / approver / admin) | ❌ | ❌ | ✅ | ✅ RBAC (fine-grained permission objects) |
| Team & seat management UI (invite, remove, role changes, reclamation) | ❌ | ◐ local multi-account | ✅ self-service management | ✅ + SCIM |
| Approval workflow for analysis tasks | ❌ | ❌ | ◐ single approver | ✅ multi-level approval chain |
| Approval workflow notifications & tracking (pending items, history, timeout reminders) | ❌ | ❌ | ✅ | ✅ + audit alignment |
| Team-level template sharing (template library, versioning, reuse) | ❌ | ◐ personal templates | ✅ team template library | ✅ + white-label templates |
| Real-time collaborative editing | ❌ | ❌ | ❌ | ◐ P2P sync (Beta) |
| SSE / WebSocket notification channels | ❌ | ❌ | ✅ | ✅ + SSO Token authentication |

## 6. Security and Compliance

| Feature | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| Local data storage encryption (AES-256) | ◐ optional | ✅ enabled by default | ✅ | ✅ + HSM/KMS integration |
| Audit logs (operation timestamps + hash chain) | ❌ | ◐ local read-only | ✅ exportable | ✅ + tamper-proof + centralized export |
| Audit log search (time/user/action filters, full-text search) | ❌ | ◐ basic filters | ✅ filters + search + export | ✅ + SIEM integration |
| Login protection (password + TOTP two-factor) | ❌ | ◐ password + PIN | ✅ + TOTP | ✅ + SSO |
| SSO (SAML / OIDC) | ❌ | ❌ | ❌ | ✅ OIDC (discovery) + offline LDAP binding implemented; 🗺️ **roadmap**: enterprise-grade IdP adapter pack (SAML assertion signature mutual recognition / multi-IdP policies, requires a test IdP sandbox) |
| SCIM user lifecycle management | ❌ | ❌ | ❌ | ✅ (Identity Broker component) |
| IP allowlist / MAC-address-bound licensing | ❌ | ◐ single-machine fingerprint | ❌ | ✅ + centralized control center |
| Data retention policies and automatic purging | ❌ | ✅ | ✅ | ✅ + GDPR / SOX compliance templates |
| Sensitive-field masking rule engine | ❌ | ✅ | ✅ | ✅ + enterprise custom rule sets |
| Operation rollback (analysis task versioning) | ❌ | ◐ manual snapshots | ◐ automatic snapshots | ✅ + audit-aligned traceability |
| Secure management of shared data-source credentials (role-based access, encrypted storage, rotation) | ❌ | ◐ OS keychain, single user | ✅ role-based encrypted storage + rotation | ✅ + HSM/KMS |
| SIEM integration (Splunk / QRadar, etc.) | ❌ | ❌ | ❌ | ✅ |
| Compliance certification support (SOC 2 / ISO 27001 evidence packages and certification roadmap) | ❌ | ❌ | ❌ | ◐ evidence packages + roadmap (certification status disclosed per contract) |
| License usage audit reports (annual compliance report) | ❌ | ❌ | ◐ usage statistics export | ✅ annual license compliance report |
| Security incident response process and alerting | ❌ | ❌ | ◐ basic alerting | ✅ incident response + SIEM alerts |

## 7. Deployment and Administration

| Feature | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| Desktop installers (Win / macOS / Linux) | ✅ | ✅ | ✅ | ✅ |
| Offline license activation | ◐ single device | ✅ self-service, single device | ✅ self-service/bulk, 5–25 seats | ✅ seat pool + floating licenses + centralized management |
| Offline license lease & expiry degradation (12-month lease, 15–30-day grace, read-only after expiry) | — free forever | ✅ self-service renewal | ✅ bulk renewal | ✅ contract-term based + audit export |
| Automatic updates & security patch distribution | ✅ basic | ✅ incremental updates + signature verification | ✅ + version consistency checks | ✅ + centralized control/MDM |
| Air-gapped deployment (full offline install/upgrades/proxy/DMZ) | ◐ single-machine offline package | ◐ offline activation | ◐ offline activation (not full air-gap) | ✅ complete air-gapped deployment |
| Floating licensing (License Server) | ❌ | ❌ | ✅ LAN License Server | ✅ + centralized license management console |
| Silent install / MSI / PKG deployment | ❌ | ❌ | ◐ GPO bulk push | ✅ + SCCM/Intune integration |
| Version pinning and rollback | ❌ | ✅ | ✅ | ✅ + release after approval |
| Upgrade/migration tooling & compatibility commitments | — | ◐ version pinning/rollback | ◐ version consistency checks | ✅ data migration tooling + backward-compatibility commitment + rollback drills |
| Version consistency across multi-machine deployments | — | — | ✅ version checks / coordinated upgrades | ✅ centralized distribution/rollback |
| Multi-tenancy / business-unit isolation | ❌ | ❌ | ❌ | ✅ |
| Centralized configuration distribution (policy files) | ❌ | ❌ | ◐ LAN shared JSON | ✅ + MDM push |
| Remote control (enable/disable feature switches) | ❌ | ❌ | ❌ | ✅ administrator console |

> **Offline activation pricing note:** Offline activation is included in every paid tier and not priced separately; air-gapped deployment implementation, bulk issuance, and MLPS/crypto-assessment compliance support are offered as separate service SKUs.

## 8. Support and SLA

| Item | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| Community forum / GitHub Issues | ✅ | ✅ | ✅ | ✅ |
| Email tickets (7×24) | ❌ | ◐ weekdays support | ◐ weekdays support | ✅ 7×24 + SLA |
| Dedicated technical support manager | ❌ | ❌ | ◐ shared TAM | ✅ dedicated TAM |
| Remote training / video courses (hours) | ❌ | ◐ basic pack (3h) | ◐ standard pack (10h) | ✅ custom (unlimited) |
| New-feature preview access | ❌ | ❌ | ✅ Beta channel | ✅ Early Access |
| SLA-guaranteed availability | — | 95% (online docs) | 99% | 99.9% (contractually binding) |
| RTO / RPO commitments | — | ❌ | ◐ active-standby failover target, no contractual commitment | ✅ contract SLA with explicit RTO/RPO |
| On-site implementation / custom development | ❌ | ❌ | ◐ day-rate billing | ✅ dedicated team |

## 9. Licensing and Pricing Anchors

| Dimension | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| Use case | Personal learning / non-commercial exploration | Professional analyst (individual/freelance) | Small teams (≤25 people) | Organizational deployment at mid/large enterprises |
| Commercial rights | ❌ commercial use prohibited | ✅ internal business analytics allowed | ✅ + white-label delivery to clients | ✅ + client delivery / SaaS embedding |
| License type | Free (perpetual) | Annual (one-time buyout optional) | Annual/seat | Annual contract (1–5 year locked pricing) |
| Offline activation | ◐ single device | ✅ self-service | ✅ self-service + bulk | ✅ centrally managed |
| Invoice / procurement process support | — | ◐ standard e-invoice | ✅ formal invoice + PO | ✅ full compliance procurement process + SO |
| ROI analysis toolkit | ❌ | ◐ basic templates | ✅ industry benchmark reports | ✅ custom TCO model |

## 10. Tier Selection Quick Reference

| Your scenario | Recommended tier |
|----------|----------|
| Personal learning, exploring data, using your own CSV/Excel files | Community |
| Daily production analysis, need API/CLI/scheduling, watermark-free export, auto-updates & API contract | Pro |
| 3–25 person small team, multi-role collaboration + file-lock conflict resolution + audit search + team seat management | Team |
| SSO / RBAC / white-label / SLA / air-gapped deployment governance / data governance / multi-tenancy / SIEM | Enterprise |

## 11. Real-Time Stream Configuration

| Dimension | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| Concurrent streams | ◐ 1 | ✅ 5 | ✅ 20 | ✅ 128 |
| ingest_rps | ◐ 10–100 | ✅ 10,000 | ✅ 50,000 | ✅ 200,000 |
| ingest_keys (metric dimensions) | ◐ 2 | ✅ 10 | ✅ 50 | ◐ ≤500 (current quota; >500 deferred to Phase 2) |
| Stream templates | ◐ 2 | ✅ 10 | ✅ 50 | ✅ custom library |
| Data source types | ◐ local files / directory watch / sample generators | ✅ + local Socket/HTTP | ✅ + stream connector (basic) | ✅ + all connectors |
| Kafka / MQTT / RabbitMQ | ❌ | ✅ | ✅ | ✅ + cluster failover |
| Kinesis / Pub/Sub / CDC | ❌ | ❌ | ✅ advanced connectors | ✅ native integration + Schema Registry (Beta) |
| Webhook input | ❌ | ❌ | ✅ | ✅ + JWT/signature verification |
| Data retention window | ◐ 1 hour / 100 MB | ✅ 7 days / 10 GB | ✅ 30 days / 100 GB | ✅ unlimited (hot/cold tiering) |
| Storage backend | ◐ in-memory / temp files | ✅ local disk + SQLite | ✅ + RocksDB | ✅ + ClickHouse/Elasticsearch |
| Window computation | ◐ basic rolling windows | ✅ rolling + sliding + session | ✅ + global windows + triggers | ✅ built-in aggregations (watermark/checkpoint) implemented; 🗺️ **roadmap**: custom Python UDFs (sandbox reuse, separate milestone) |
| State management | ❌ no stateful processing | ◐ single-node in-memory state | ✅ persistent state | ✅ distributed state + checkpointing |
| Scheduling / automatic retry | ❌ | ✅ local scheduling | ✅ queue scheduling + exponential backoff | ✅ + DAG dependency graph |
| Alerting rules | ◐ 1/month (basic) | ✅ 50 rules | ✅ 200 rules + channel management | ✅ unlimited + PagerDuty/OpsGenie |
| API/Webhook output | ❌ | ✅ outbound to REST | ✅ + multi-target routing | ✅ + signing + encryption + dead-letter queue |
| Export watermark | ❌ Community watermark | ✅ no watermark | ✅ no watermark | ✅ white-label customization |
| Licensed usage | ❌ single-machine / non-commercial | ✅ single-node production | ✅ cluster production (≤25 nodes) | ✅ enterprise-grade clusters |

## 12. Clusters and Distributed Computing

| Dimension | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| cluster_nodes | ◐ 1 (single machine) | ✅ 1 | ✅ 1–5 | ◐ ≤64 (current quota; >64 deferred to Phase 2) |
| Distributed compute engine | ❌ | ❌ | ❌ | ◐ Ray/Dask **external cluster bridge** implemented (dc_connect_*); 🗺️ **roadmap**: elastic autoscaling / multi-tenant quotas (no built-in engine) |
| Multi-node communication / RPC | ❌ | ❌ | ❌ | ✅ gRPC + mTLS |
| High availability (HA) / failover | ❌ | ❌ | ◐ active-standby switch | ✅ automatic election + seamless migration |
| Central management console | ❌ | ❌ | ❌ | ✅ unified multi-cluster dashboard + topology |
| Resource pooling / elastic scaling | ❌ | ❌ | ❌ | ◐ K8s read-only monitoring + HPA/GPU resource pooling (Phase 2) |
| Monitoring & logging | ◐ local log files | ✅ structured logs | ✅ + Logstash/Fluentd export | ✅ structured logs + SSE/ws implemented; 🗺️ **roadmap**: Prometheus/Grafana/OTLP metric endpoints (no existing exporters implemented) |
| Distributed data sharding | ❌ | ❌ | ❌ | ✅ Range/Hash automatic partitioning |
| Cross-node query optimization | ❌ | ❌ | ❌ | ✅ MPP parallel execution + predicate pushdown |
| Teaching simulation (pseudo-cluster) | ◐ single machine simulating multiple nodes | ❌ | ❌ | — |
| Licensing model | ❌ single-machine / non-commercial | ✅ single node | ✅ small-cluster license | ✅ floating licenses + per-node metered billing |
