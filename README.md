# LocLens — 本地数据分析平台

**LocLens（本地数据分析平台）**是一款基于 **Rust + Tauri 2 + Vue 3** 构建的桌面级数据分析软件，内置纯 Rust / Polars 分析内核与机器学习流水线，覆盖「数据接入 → 清洗建模 → 统计与 ML 分析 → 报告交付 → 自动化集成」全链路。支持实时流式管道（Kafka / MQTT / HTTP Ingest）与 gRPC 分布式计算集群，所有核心运算均在本地完成——**数据不出机，隐私可自证**。

---

## 目录

- [一、为什么选 LocLens](#一-为什么选-loclens)
- [二、LocLens 能解决哪些数据分析问题](#二-loclens-能解决哪些数据分析问题)
- [三、功能清单](#三-功能清单)
- [四、系统架构](#四-系统架构)
- [五、版本与定价](#五-版本与定价)
- [六、下载与安装](#六-下载与安装)
- [七、快速开始](#七-快速开始)
- [八、系统要求](#八-系统要求)
- [九、Beta 测试版权限与到期处理](#九-beta-测试版权限与到期处理)
- [十、相关文档](#十-相关文档)
- [十一、许可与支持](#十一-许可与支持)

---

## 一、为什么选 LocLens

### 1. 功能：从单表探索到企业级数据平台的一体化

- **全格式数据接入**：CSV / TSV、Excel(多 Sheet)、Parquet / Feather、JSON / NDJSON、SAS、SQLite，以及 DuckDB / PostgreSQL / MySQL 等数据库直连；内置编码检测、分隔符推断、流式读取与错误行提示/跳过策略。
- **完整的统计与 ML 工具箱**：描述性统计、相关性矩阵、单/双变量分析、假设检验（T / 卡方 / ANOVA）、特征工程、聚类（KMeans / GMM / 层次 + K 值自动优化）、时间序列预测（多模型对比 + STL 分解）、ONNX 模型推理，以及库存 EOQ / 定价 / 线性规划等**业务优化引擎**。
- **自然语言查询（NLQ）+ SQL 双通道**：Monaco SQL 编辑器与规则引擎驱动的 NLQ 并存，支持 BYO-KEY 接入任意 OpenAI 兼容 LLM（OpenAI / Azure / vLLM / Ollama），甚至完全离线的本地 GGUF 模型推理。
- **交付即报告**：CSV / PNG / Excel(.xlsx) / Parquet / HTML 报告 / **纯 Rust 原生渲染 PDF** / PPTX 幻灯片导出，可配 Logo、配色与元数据水印策略。
- **自动化与企业集成**：CLI、本地 REST API（OpenAPI 契约）、Cron 风格调度器、Webhook 进出站触发、邮件/IM 报告推送、企业 API 网关——分析师不必离开工具即可完成生产化管道。
- **协作与治理按需解锁**：LAN 共享工作区（文件锁）、角色权限（RBAC）、多级审批流、防篡改审计日志、数据目录 / 血缘 / 术语表、SSO（SAML/OIDC）、SCIM、白标定制，一路延伸到 SSO + SIEM 的企业合规闭环。
- **实时与分布式扩展**：同一流式内核支持 Kafka / MQTT / RabbitMQ / Kinesis 等 Broker 接入与窗口聚合（T-Digest / HyperLogLog）；gRPC 集群（Coordinator + Worker）提供 Leader 选举、故障切换与配额守卫。

> 一句话：**Excel 的易用性 × Polars 的处理规模 × KNIME 的管道思想 × 本地优先的隐私模型**。

### 2. 性能：纯 Rust 内核，为「大文件」而生

| 维度 | LocLens 设计/公开基准（v0.2.0） |
|------|--------------------------------|
| 计算内核 | 纯 Rust + Polars 向量化引擎，零 Python 运行时依赖即可完成核心分析；线程池自动利用全部 CPU 核心 |
| 冷启动 | 桌面端冷启动约 **0.2–0.3 s**（基准机：40C Xeon / 63 GB RAM，Ubuntu 22.04） |
| 大文件读取 | ~1.4 GB CSV 全量读取 p50 ≈ 46.8 s（基准机）、~480 MB Parquet 秒级；Pro/Team/Enterprise 版提供**公开基准与版本回归保障**，可选合同性能基线 |
| 内存占用 | 列式 + 惰性执行 + 流式读取路径，支持远超物理内存的数据集（分块 / 磁盘落盘） |
| 实时吞吐 | 单节点 ingest 10k（Pro）/ 50k（Team）RPS；Enterprise 集群 200k RPS、128 并发流 |
| 报告生成 | PDF 采用纯 Rust 原生渲染（无 headless 浏览器依赖），启动与内存开销远小于 Web 渲染方案 |

对性能敏感的场景，LocLens 将**基准数据随版本发布并做回归卡控**，而不是只写一句「很快」。

### 3. 安全：本地优先 + 企业级合规能力栈

- **本地优先（Privacy by Design）**：核心分析全程在本机完成，数据文件不出机器；无强制云账号、无遥测上传。
- **数据加密存储**：AES-256 本地数据存储加密——Pro/Team 默认开启，Enterprise 可对接 HSM/KMS。
- **审计与防篡改**：操作时间戳 + 哈希链的审计日志（Team 起可检索导出、SIEM 集成），支持 GDPR / SOX 保留策略模板。
- **访问控制**：密码 + TOTP 双因素 → SAML/OIDC SSO → SCIM 用户生命周期；RBAC 细粒度权限对象与多租户业务单元隔离（Enterprise）。
- **敏感数据安全**：脱敏规则引擎、按角色加密的共享凭据管理与轮换。
- **许可即签名**：RSA 签名的 License 文件 + Base64 离线激活，单设备指纹绑定 / MAC 绑定（Enterprise），防克隆扩散。
- **供应链与更新安全**：自动更新走增量分发 + 签名校验；发布产物附带 SHA256 权威清单（MANIFEST.json）供逐包验签。
- **合规路线**：SOC 2 / ISO 27001 证据包与认证路线图（Enterprise，按合同披露）。

| 安全能力 | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| AES-256 本地加密存储 | ◐ 可选 | ✅ 默认 | ✅ | ✅ + HSM/KMS |
| 审计日志（哈希链） | ❌ | ◐ 本地只读 | ✅ 检索/导出 | ✅ 防篡改 + SIEM |
| 双因素 / SSO | ❌ | 密码 + PIN | + TOTP | SAML/OIDC + SCIM |
| 敏感字段脱敏 | ❌ | ✅ | ✅ | ✅ 企业规则集 |
| 气隙部署 | ◐ 离线安装包 | ◐ 离线激活 | ◐ 离线激活 | ✅ 完整气隙 |

---

## 二、LocLens 能解决哪些数据分析问题

### 核心定位：回答「发生了什么 → 为什么 → 怎么办」三类问题

| 问题层级 | 典型业务问句 | LocLens 对应能力 |
|---------|-------------|-----------------|
| **发生了什么**（发现异常） | 「哪个区域的销售出现了异常？」 | 主动洞察引擎（检测器 + 异常标记）、相关性/分布对比、时间序列趋势告警 |
| **为什么**（定位根因） | 「原因是什么？是渠道、产品还是价格变化导致的？」 | 归因分析（Attribution Scan）、逐层下钻、「为什么」双变量拆解、假设检验 |
| **怎么办**（给出方案） | 「有哪些解决方案？补货还是调价？」 | 优化引擎（EOQ/定价/线性规划）、聚类细分人群、时序预测量化影响、一键导出决策报告 |

下面用一个贯穿示例具体说明：

### 场景示例：「华南区 3 月销售为什么突然下跌 18%？」

**第一步 · 发现——哪个区域异常？**
- 导入月度销售明细（CSV/Excel/Parquet），描述性统计自动生成各区域营收分布；
- 「主动式洞察 → 检测器（Detectors）」对时间序列做自动异常检测，定位到 **华南区 3 月环比 -18%** 偏离正常波动带，并打上异常标记；
- 时间序列趋势图 + 滚动基准线直接呈现异常点位，无需手写一行 SQL。

**第二步 · 归因——原因是什么？**
- 「为什么」下钻：自动按 **渠道 → 省份 → 产品类别 → SKU** 逐层拆解贡献度；
- **归因分析（Attribution Scan）** 量化每个维度切片的增量贡献，例如输出「`region = 华南` 且 `category = 家电` 的 3 月订单量下滑贡献了总跌幅的 62%」；
- 双变量对比验证假设——是需求端问题还是供给端问题：
  - 假设检验（T 检验 / 卡方 / ANOVA）对比「华南 vs 其他区域 × 同产品」的客单价、退货率分布，确认差异显著性；
  - 「缺货率」与「跌幅」的相关性矩阵 + 散点图揭示强正相关 → 指向供应链断货而非需求萎缩。

**第三步 · 方案——有哪些解决方案？**
- **预测量化影响**：对华南区历史序列做时间序列预测（ARIMA/SARIMAX/Prophet 多模型对比），分别模拟「立即补货」「补货延迟 2 周」两条路径的营收恢复曲线，估算损失金额；
- **优化给出决策参数**：库存优化引擎输入真实需求波动、订货成本与持有成本，直接算出 EOQ 经济订购批量与安全库存水位；若怀疑定价问题，用「定价优化」对比相邻价格带转化率给出建议调价区间；
- **细分人群**：K-Means/RFM 聚类识别受冲击最大的客户群（高价值老客 vs 新客），评估挽回优先级；
- **交付决策报告**：一键导出含异常点位、归因贡献表、预测曲线与方案对比表的 **PDF / Excel 报告**（Pro+，可加公司 Logo 去水印），直接发管理层评审；Team 版可经审批流流转归档，审计日志留痕。

> 全程无需把数据上传任何云平台——销售明细、库存、客户 ID 等敏感字段始终留在本机磁盘，加密存储（AES-256）与脱敏规则引擎可选启用。

### 更多可解决的业务问题

| 业务问题 | LocLens 解法路径 |
|---------|----------------|
| 「哪些客户最值得挽留？」 | RFM / K-Means 聚类 → 价值分层 → 下钻流失前特征 → 导出 CRM 明细 |
| 「该备多少货、压多少库存？」 | 时序预测需求曲线 + EOQ/安全库存优化器 → 分仓库批量建议 |
| 「新价格方案对毛利影响多大？」 | 定价优化引擎 + 假设检验验证弹性显著性 + 多情景对比图 |
| 「这个指标波动到底由谁贡献的？」 | 归因分析（按维度切片量化增量贡献）替代人工拆表猜 |
| 「数据里有没有埋着我没注意的异常？」 | 检测器自动扫描全字段异常点 + HTML/PDF 巡检报告定时推送 |
| 「每天的销售监控要不要人盯着？」 | REST API + Cron 调度 + Webhook/邮件告警（Pro+），阈值触发即推送 |
| 「1.4GB 的流水明细 Excel 打不开」 | Polars 内核列式读入 + 内存外溢，大文件交互分析不再依赖服务器 |

---

## 三、功能清单

### 核心分析（全版本，配额不同）

- 描述性统计（均值 / 中位数 / 四分位等）、相关性分析与矩阵视图
- 单变量分布分析、双/多变量对比分析、「为什么」下钻归因
- 数据清洗与质量扫描、验证规则引擎、全自动清洗流水线
- 特征工程：数值转换、分类编码、分箱、文本/日期特征、交叉特征、特征选择与重要性排名
- 聚类分析：KMeans / GMM / 层次聚类（K 值自动优化）、RFM 客户价值模型
- 时间序列预测：多模型对比 + STL 分解
- 机器学习：Python Bridge 训练流水线、ONNX 导出与本地推理
- 优化引擎：库存 EOQ + 安全库存、定价优化、线性规划资源调配
- 主动洞察：异常检测器（Detectors）+ 归因扫描（Attribution Scan）
- Notebook 交互环境（Python REPL，直接调用已加载的 DataFrame）

### 数据接入与查询

- CSV / TSV / Excel / Parquet / Feather / JSON / NDJSON / SAS / SQLite 多格式读写
- 数据库连接：DuckDB（内置）、SQLite、PostgreSQL、MySQL（+ Enterprise Oracle / Snowflake 等）
- SQL 编辑器（Monaco）+ NLQ 自然语言查询（BYO-KEY 或离线 GGUF 模型）

### 输出与交付

| 导出项 | 说明 |
|------|------|
| CSV / PNG | 全版本；Community 带品牌水印 |
| Excel(.xlsx) 格式化导出 | Pro 起 |
| HTML 报告 / PDF 报告（纯 Rust 渲染）/ PPTX 幻灯片 | Pro 起；Enterprise 白标定制 |
| Parquet / Feather 输出 | 全版本 |
| 批量导出（多文件 / 定时）、导出元数据配置、去水印 / 自定义 Logo 配色 | Pro 起 |

### 自动化与集成（Pro 起）

- CLI 命令行接口、REST API（本地 HTTP Server，OpenAPI + 版本化契约）
- Cron 风格任务调度器（重试 / 持久化；Team + 指数退避补偿 / DAG 依赖）
- Webhook 进出站触发（HMAC / JWT 签名）、邮件 / IM 报告推送
- Kafka / MQTT / RabbitMQ / Kinesis 实时流接入、窗口聚合、断点续传

### 协作与治理

- 本机多账号切换（Pro）→ LAN 共享工作区 + 文件锁冲突解决 + 角色审批流（Team）
- RBAC 细粒度权限、多级审批链、SCIM（Enterprise）
- 数据目录 / 资产清单、数据血缘与影响分析、业务术语表、企业级数据质量规则集（Enterprise）

### 实时数据流（v0.2.0 重点能力）

| 维度 | Community | Pro | Team | Enterprise |
|------|-----------|-----|------|------------|
| 并发流 | 1 | 5 | 20 | 128 |
| ingest_rps | 10–100 | 10,000 | 50,000 | 200,000 |
| 指标维度（ingest_keys） | 2 | 10 | 50 | ≤500（>500 列入 Phase 2） |
| 数据源 | 本地文件 / 目录监控 | + Socket/HTTP/Kafka | + Kinesis/Pub-Sub/CDC | + 全部连接器 |
| 数据保留 | 1 小时 / 100 MB | 7 天 / 10 GB | 30 天 / 100 GB | 不限（冷热分层） |

### 分布式计算集群（Team+）

- Coordinator + Worker gRPC 微服务、Leader 选举、故障切换、配额守卫
- Team：1–5 节点小集群；Enterprise：≤64 节点（>64 列入 Phase 2）、MPP 并行执行 + Predicate Pushdown
- Docker Compose / K8s 编排就绪，Prometheus / Grafana / ELK 监控接入

完整逐条对照见[功能矩阵](#九相关文档)。

---

## 四、系统架构

```
┌──────────────────────────────────────────────────────────────────────┐
│                        LocLens Desktop (Tauri 2)                     │
│                                                                      │
│   Vue 3 + Ant Design Vue + ECharts        Rust 后端（单进程内嵌）      │
│   （视图/图表/i18n/JIT Monaco SQL）      ├─ 分析引擎（统计/ML/优化器）  │
│                                          ├─ Polars 计算内核（本地）    │
│   前端 ─── Webview IPC (Tauri invoke) ── →├─ License / Quota Guard     │
│                                          ├─ 实时流引擎（窗口/Join）    │
│                                          └─ REST API (:3030, Pro+)    │
└──────────────┬───────────────────────────────┬───────────────────────┘
               │                               │ gRPC (mTLS)
               ▼                               ▼
   ┌──────────────────────┐      ┌──────────────────────────────────┐
   │ loc-lens-cli         │      │ 分布式集群（Team+）                │
   │ 无头 CLI：load/query │      │  Coordinator (:50051 + :8080 HC)  │
   │ /export/sessions     │      │  Worker ×N（数据分片/并行执行）     │
   └──────────────────────┘      └──────────────────────────────────┘
               │
               ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ Team / Enterprise 管理后台（local-team-d, :7890，可选）         │
   │ 席位 · 授权签发 · 审批流 · 计费 · 审计导出                       │
   └──────────────────────────────────────────────────────────────┘

技术栈：Rust (Polars / Tonic gRPC) + Tauri 2 + Vue 3 + Vite
        + Ant Design Vue + ECharts + Monaco Editor
存储：SQLite（本地状态）→ RocksDB（Team+）→ ClickHouse/ES（Enterprise）
```

**架构要点**

1. **单二进制桌面端**：GUI、分析引擎、流引擎、REST Server 全部编译进一个 Rust 进程，无 Node 运行时依赖前端以外的任何服务端组件。
2. **Headless 可拆分**：同一套后端能力裁剪出 `loc-lens-server`（无头 REST）与 `loc-lens-cli`（命令行），便于 CI / 容器 / 服务器部署。
3. **水平扩展可选**：集群走独立 gRPC 微服务 + Docker/K8s，桌面端可直连 Coordinator 提交分布式任务。
4. **许可内嵌**：RSA 签名 License + Quota Guard 在所有组件（GUI/CLI/API）统一执行配额与版本门控。

---


## 六、下载与安装

> **获取方式**：闭源发布模型——不开放 git clone 安装。请前往 [GitHub Releases](https://github.com/ceevas/loc/releases) 或官方渠道下载对应平台安装包，每个 Release 附带 `MANIFEST.json`（SHA256 权威清单）用于完整性校验。

### 1. 版本 × 组件矩阵

| 组件 | Community | Pro | Team | Enterprise |
|------|:---:|:---:|:---:|:---:|
| **LocLens Desktop**（GUI 桌面程序，~150 MB） | ✅ | ✅ | ✅ | ✅ |
| **loc-lens-server**（无头 REST Server，默认 :3030，~96 MB） | ❌ | ✅ | ✅ | ✅ |
| **loc-lens-cli**（命令行：load/query/export/sessions，~52 MB） | ❌ | ✅ | ✅ | ✅ |
| **local-team-d**（Team/席位管理后台，:7890，~6.3 MB） | ❌ | 本机多账号 | ✅ 席位后台 + License Server(LAN) | ✅ 集中许可管理台 |
| **Coordinator / Worker**（gRPC 集群微服务，Docker 镜像） | ❌ | ❌ | ✅ 1–5 节点 | ✅ ≤64 节点 |

### 2. 桌面端安装包（v0.2.0 实际交付产物）

| 平台 | 格式 | 安装命令示例 |
|------|------|-------------|
| Debian / Ubuntu (amd64) | `.deb`（~81 MB） | `sudo dpkg -i Loclens_0.2.0_amd64.deb`（安装后桌面菜单出现入口） |
| Linux 通用 | `.AppImage`（~75 MB） | `chmod +x Loclens_0.2.0_amd64.AppImage && ./Loclens_0.2.0_amd64.AppImage` |
| Windows 10+ | NSIS Installer / MSI (.exe) | 双击安装；MSI 支持静默 `msiexec /i loclens.msi /qn` |
| macOS 12+ | `.dmg`（arm64 + x86_64） | 拖入 Applications；如需绕过 Gatekeeper：`xattr -dr com.apple.quarantine /Applications/Loclens.app` |

### 3. 服务端组件安装（Pro+）

```bash
# REST Server（无头，常驻服务）
./loc-lens-server --port 3030 &          # 或写入 systemd unit

# CLI（Pro 功能如 query 需授权文件）
./loc-lens-cli load /path/to/data.csv
./loc-lens-cli query "SELECT * FROM t LIMIT 5" --license-file <path>

# Team/SaaS 管理后台（Docker，Team+）
docker build -f deploy/docker/Dockerfile.server -t localteam/team-local ./server-teamlocal
docker run -d --name team-local -p 7890:7890 -v /var/lib/localteam:/app/data localteam/team-local:latest

# 分布式集群（Team+，Docker Compose）
cd distributed && docker compose up -d coordinator worker-1 worker-2
# Coordinator: gRPC :50051 · 健康检查 :8080
```

> ⚠️ **安全提示**：管理后台首启内置 `admin/admin`，上线前必须改密并用环境变量覆盖密钥/端口；REST Server 对外暴露须配网关做 IP 白名单/限流（应用层已内置 per-key 限速）。

### 4. 离线 / 气隙安装

- Community / Pro：单机离线安装包 + 离线激活（RSA 签名 License，Base64 + `public.pem` 校验）。
- Enterprise：完整气隙部署包（含离线激活、License Server 批量签发、代理/DMZ 架构文档），实施为独立服务 SKU。

---

## 七、快速开始

**3 分钟上手（桌面 GUI）**

1. **下载安装**：按上文对应平台安装包执行一次（`.deb` / AppImage / `.exe` / `.dmg`）。
2. **首次引导**：启动后依次选择——① 数据目录 → ② （可选）配置 REST API key → ③ 界面语言（中/英）。
3. **导入数据**：拖入或浏览选择 CSV / Excel / Parquet / JSON，自动完成编码检测与结构推断。
4. **开始分析**：侧栏进入「描述性统计 → 相关性矩阵 → 分布对比」；图表支持筛选、排序、聚合交互探索。
5. **交付结果**：`导出` 为 CSV / PNG（Community）；Pro+ 可选 Excel / HTML / PDF / PPTX，并可去水印。

**命令行（Pro+）**

```bash
./loc-lens-cli load data.csv
./loc-lens-cli query "SELECT mean(revenue), count(*) FROM t GROUP BY region"
./loc-lens-cli export --format excel --out report.xlsx
```

**REST API（Pro+）**

```bash
curl -H "X-API-Key: <your-key>" http://localhost:3030/v1/datasets
curl -H "X-API-Key: <your-key>" -d 'SELECT * FROM t LIMIT 5' \
     http://localhost:3030/v1/query
```

**激活授权**：设置 → 版本与授权 → 粘贴 License 文件（`.json`）或离线码；Community 无需激活。

---

## 八、系统要求

### 运行时

| 项目 | 最低配置 | 推荐配置（大文件场景） |
|------|---------|----------------------|
| 操作系统 | Linux x86_64 / Windows 10+ / macOS 12+ | Ubuntu 22.04+/Windows 11/macOS 14+ |
| CPU | x86_64 4 核（集群/K8s 场景要求 amd64） | 8 核以上（Rust 内核自动占用全部核心） |
| 内存 | 4 GB | 16 GB+（>2 GB 数据集建议 32 GB+） |
| 磁盘 | ≥ 10 GB 可用 | ≥ 50 GB（留足缓存与数据保留配额） |
| Python | 无依赖即可用核心功能；3.9+ 用于 ML Bridge / Notebook REPL | 3.10+ |
| 网络 | 离线可运行（核心分析零联网） | 激活 License / 自动更新需一次联网；企业内网可用代理或离线激活 |

### 集群部署（Team+）额外要求

- Docker 24+ / containerd，或 K8s 1.26+（Enterprise K8s 只读监控 + HPA 为 Phase 2）
- Coordinator 端口：50051 (gRPC)、8080 (health)；管理后台：7890
- 节点间 gRPC 走 mTLS，证书随部署包签发工具生成

> Community 版数据规模参考：文件 ~200 MB / 内存 ~1 GB；Pro ~2 GB / 4 GB；Team ~8 GB / 16 GB；Enterprise 不限（配额与计费详见功能矩阵第十/十一节）。

---

## 九、Beta 测试版权限与到期处理

### Beta License 权限范围

| 项目 | Beta（90 天）策略 |
|------|------------------|
| 有效期 | **90 天**（自激活日起算），RSA 签名 License，单设备绑定 |
| 功能面 | 解锁 Pro/Team 级能力用于评估：CLI / REST API / 无水印导出 / 自定义模板 / 流式管道等（按签发的版本档位生效） |
| 配额 | 沿用对应档位配额上限（QuotaGuard 统一执行，超限返回 `QuotaGuard` 错误码并弹窗提示升级） |
| 商用限制 | Beta 期仅限内部评估用途，不构成正式商用授权；正式商用需转付费 License |
| 查看位置 | 设置 → 版本与授权（可查有效期、到期日、设备指纹绑定状态） |

### 到期后的处理方式

1. **非破坏性降级**：到期后 **不删除、不锁定任何用户数据**，自动回退为永久免费的 **Community 版**能力集——已有工作区、数据集与分析历史完整保留，仅开始应用 Community 配额限制（并发流/吞吐/导出水印等）。
2. **到期前提醒**：剩余 **14 天 / 7 天 / 3 天** 三个节点弹出醒目提醒对话框（BetaExpiryDialog），同时「设置 → 版本与授权」持续显示倒计时。
3. **续期路径**：
   - Beta → Pro 享早鸟价 **¥499**（正常 ¥699）/ $149 首年；
   - 付费 License 支持 12 个月租约 + **15–30 天宽限期**，宽限期内功能完整可用并持续提醒；宽限结束后进入**只读模式**（可打开、可导出已有结果，新建分析需续期），数据依然安全留存。
   - Team/Enterprise 支持自助/批量续期与离线换发 License，无需重新录入数据。
4. **数据主权兜底**：无论到期与否，本地数据目录完全归用户所有，可随任意时点用 CLI / 导出功能整体迁出。

---

## 十、相关文档

| 文档 | 内容 |
|------|------|
| 《用户手册》(Docs/用户手册.md) | 全量功能操作指南：数据源、分析模块、NLQ、Report、授权与 Beta 须知（第 2.5 节） |
| 《使用教程与示例》(Docs/使用教程与示例.md) | 面向新用户的任务式教程与实战样例 |
| 《功能矩阵》(功能矩阵new.md) | Community / Pro / Team / Enterprise 逐条能力对照（含实时流、集群维度） |
| 《定价表》(定价表.md) | 国内/国外全档位价格、买断规则、独立服务 SKU |
| 《用户协议》(Docs/用户协议.md) | 许可条款、商用权利、数据保留与 SLA 细则 |
| API 文档 (Docs/api-surface.md / api-error-codes.md / api-compatibility-promise.md) | REST 端点目录、错误码契约、版本兼容性承诺（Pro+） |
| Ingest API (Docs/ingest-api_zh.md) | 实时流 HTTP Push Ingest 接入手册 |
| 集群部署 (Docs/cluster-deployment_zh.md / deploy-port-matrix.md) | Coordinator/Worker 拓扑、端口矩阵、滚动升级 runbook |
| Pro 性能基线 (Docs/pro-performance-baseline.md) | 公开基准与版本回归说明 |
| 用户支持 | GitHub Issues（全版本）· 邮件工单（Pro 工作日响应 / Enterprise 7×24 + SLA） |

---


| 渠道 | 说明 |
|------|------|
| GitHub Releases | https://github.com/ceevas/loc/releases （安装包 + MANIFEST 校验清单） |
| GitHub Issues | Bug / 功能请求（全版本可用） |
| 邮件工单 | Pro：工作日响应；Team：工作日 + TAM；Enterprise：7×24 + SLA |

---

**LocLens — 数据在你手里，结果立刻可见。**

*Copyright © 2026 LocLens Team · v0.2.0 · 闭源商业发布模型（源码不对外）*
