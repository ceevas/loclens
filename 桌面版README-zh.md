# LocLens — 本地数据分析平台（桌面版 Beta）


**LocLens** 是一款基于 **Rust + Tauri 2 + Vue 3** 构建的桌面级数据分析软件，内置纯 Rust / Polars 分析内核与机器学习流水线，覆盖「数据接入 → 清洗建模 → 统计/ML 分析 → 报告交付」全链路。核心运算全部在本地完成——**数据不出机，隐私可自证**。

- **平台**：Linux x86_64 / Windows 10+ / macOS（见 §5 安装）
- **内核**：纯 Rust + Polars 向量化引擎；ML 部分由 Python Bridge 可选调用
- **单机零依赖**：核心分析不需要联网、不依赖外部服务即可完整运行

---

## 目录

1. [发布策略与当前范围](#一发布策略与当前范围)
2. [Beta 版权限说明](#二beta-版权限说明)
3. [桌面版能独立完成的任务](#三桌面版能独立完成的任务)
4. [需要其他组件协同才能完成的任务](#四需要其他组件协同才能完成的任务)
5. [安装（Beta 桌面版）](#五安装beta-桌面版)
6. [使用手册 —— 傻瓜式分步骤](#六使用手册)
7. [常见问题 FAQ](#七常见问题-faq)
8. [许可与支持](#八许可与支持)

---

## 一、发布策略与当前范围

**目前只发布桌面版（LocLens Desktop，Beta）**。其他组件将在后续 Release 中陆续提供，请通过官方渠道获取对应平台安装包与完整性校验清单（MANIFEST.json）。

### 1.1 已发布（本 README 交付）

| 组件 | 形态 | 说明 |
|------|--------|------|
| **loc-lens Desktop** | Tauri 2 GUI | 单二进制，内置分析引擎、流式管道与 REST Server；用户直接双击启动即可使用本文所有功能 |

Beta 版权限在守卫层（`src-tauri/src/edition/guard.rs`）被放行全部功能（"all features unlocked"），单机零联网即可完成核心数据分析。到期后自动降级为 Community（见 §2）。

### 1.2 后续陆续发布的组件（当前版本**不可用**，本手册不覆盖其用法）

以下组件已在源码树中实现并编译通过（详见仓库 `发布组件/` 目录与 `组件使用说明.md`），但将作为独立交付物单独发布。**在你拿到相应安装包之前，桌面版里对应页面会提示"需要 X 服务"或无法完成**：

| # | 组件 | Crate / 位置 | 用途 |
|---|--------|--------------|------|
| 1 | **loc-lens-server** | `src-tauri/bin/loclens-server.rs`（feature `rest-api`） | Headless REST，供 Web 前端 / CI / 其它语言调用 |
| 2 | **loc-lens-cli** | `src-tauri/bin/loclens-cli.rs`（feature `cli-mode`） | 命令行列式数据操作（DuckDB 引擎） |
| 3 | **loc-lens-coordinator** | `distributed/coordinator/` | gRPC 集群调度，任务派发与状态同步 |
| 4 | **loc-lens-worker** | `distributed/worker/` | 集群 Worker，执行 coordinator 派发的任务 |
| 5 | **team-server** | `server/team-server/` | 团队席位池 + 审批链 + 协同（WebSocket / HTTP） |

> **含义**：桌面版里所有标注「✅ Beta」的单机功能都能用；凡是需要上述远程组件的功能，请等待对应组件发布后再启用（§4 有详细清单）。

---

## 二、Beta 版权限说明

**Beta 版在守卫层被放行全部功能**。核心依据：

- `src-tauri/src/edition/edition.rs` 定义 `LicenseVersion::{Beta, Community, Pro, Team, Enterprise}`，Beta 为最低档。
- `src-tauri/src/edition/guard.rs` 中所有 `guard_*` / `require_edition(...)` 检查对 Beta **一律短路放行**："Beta — full Enterprise parity, always allowed (u8::MAX, short-circuit)"、"Beta has full access"（见 guard.rs:174, 565–680）。
- `quota_for(Beta)` 在数字字段上返回 0，但该 0 **不是**上限——它由守卫层的 edition-branch 短路覆盖。实际使用 Beta 时不受项目数 / 模型数 / 导出次数等限制（Beta-only path，详见 `edition.rs:92–160`）。

### Beta 到期行为

- `BETA_EXPIRES_AT`（编译期注入的时间戳）控制 Beta 有效期；由 feature `beta-expiry` 启用。
- `usage.rs::is_beta_expired()` 在每次启动与命令入口被调用；一旦到期，自动降级为 **Community**（详见 `edition.rs:393–397`、`resolve_effective_tier`）。
- 未编译 `beta-expiry` feature 的构建：`is_beta_expired()` 恒返回 false，即永不过期。

> **对普通用户**：Beta 期内所有页面 / 功能均可用。到期后应用会自动切到 Community（部分 Pro/Team/Enterprise 专属功能将被守卫拒绝），此时建议切换到正式 License。详见 §7 FAQ-Q1。

---

## 三、桌面版能独立完成的任务（Beta ✅）

以下任务**单机零联网即可完成**，是"本发布版本的核心交付范围"。每一项都可直接对照前端导航进入对应页面：

### 3.1 数据接入与准备

| 任务 | 前端入口 |
|------|-----------|
| 导入本地文件（CSV / JSON / Parquet / Excel / SAS） | `侧栏 → 数据基础 → 数据源` |
| 连接本地 SQLite / DuckDB | `侧栏 → 数据基础 → 数据源` |
| 项目与数据集统一管理、归档复用 | `侧栏 → 数据基础 → 项目管理` |
| 拖拽式六步清洗流（类型转换 → 诊断 → 清理 → 验证 → 存储 → 规则迭代） | `侧栏 → 数据基础 → 数据清洗` |

> **注**：远程数据库（MySQL / Postgres / MongoDB / ClickHouse / Oracle）在 Beta 守卫层也可调用，但需要目标数据库可达；属"本地文件以外的扩展"。

### 3.2 查询与探索

| 任务 | 前端入口 |
|------|-----------|
| SQL 交互式查询（本地嵌入式引擎） | `侧栏 → 数据基础 → SQL 查询` |
| Polars DataFrame 脚本式操作（filter/group/sort/merge/pivot…） | `侧栏 → 数据基础 → Polars 查询` |
| ECharts 可视化（柱 / 折线 / 饼 / 热力 / 散点 / 地图等） | `侧栏 → 数据产品 → 可视化` |
| Jupyter-like Notebook，交互式代码片段 + 图表混排 | `侧栏 → 数据产品 → 笔记本` |

### 3.3 分析与建模（Beta 全开）

| 任务 | 前端入口 |
|------|-----------|
| **描述性统计**：频数 / 集中度 / 离散度 / 分布形态 + 图表 | `侧栏 → 分析与建模 → 描述性分析` |
| **特征工程**：筛选（方差/互信息/RFE）、重要性、日期提取与分箱编码 | `侧栏 → 分析与建模 → 特征工程` |
| **ML Studio**：创建模型 → 训练 → 评估 → 预测（含 K-Means++ / GMM / DBSCAN 无监督 + logistic/svm/树系等） | `侧栏 → 分析与建模 → ML 工作室` |
| **工作流编排**：可视化 DAG，把"清洗→特征→模型→导出"串成可复用流水线 | `侧栏 → 分析与建模 → 工作流` |
| **时序预测**：Prophet / ARIMA / ETS + 时滞分解（STL/Holt-Winters） | `侧栏 → 分析与建模 → 时序预测` |
| **时序诊断**：ACF/PACF、白噪声 Ljung-Box、季节性检验 | `侧栏 → 分析与建模 → 时序诊断` |
| **聚类分析**：K-Means++、GMM、DBSCAN + silhouette 评估 | `侧栏 → 分析与建模 → 聚类分析` |
| **统计推断**：t 检验 / 方差 ANOVA / Kruskal-Wallis / χ² / Fisher 精确率 / 多重比较校正 | `侧栏 → 分析与建模 → 统计推断` |
| **PCA / SVD 分解** + 载荷矩阵解释 | `侧栏 → 分析与建模 → PCA/主成分` |
| **正态性检验**：Shapiro-Wilk / Anderson-Darling / D'Agostino-Pearson | `侧栏 → 分析与建模 → 正态性检验` |
| **模型评估中心**：分类（PR-RO/AUC/KS）、回归（RMSE/MAE/R²）、聚类轮廓、时序 MAPE | `侧栏 → 分析与建模 → 模型评估` |
| **优化建议**：面向业务目标的规则库式推荐 | `侧栏 → 分析与建模 → 优化建议` |

### 3.4 行业方案（Beta ✅）

- 电商零售：A/B 测试 + 购物篮分析 + 库存周转 —— `侧栏 → 行业方案 → ecommerce`
- 金融风控：评分卡建模 + VaR / Monte-Carlo + 反欺诈评估 —— `侧栏 → 行业方案 → finance`
- 互联网产品：漏斗 / 留存 cohort / LTV —— `侧栏 → 行业方案 → internet`

### 3.5 数据治理与合规（Beta ✅）

| 任务 | 前端入口 |
|------|-----------|
| 数据目录、字段血缘追踪 | `侧栏 → 数据治理 → 数据目录 / 数据血缘` |
| 数据质量仪表盘（覆盖率/空值/重复率/分布漂移） | `侧栏 → 数据治理 → 数据质量仪表盘` |
| 合规与隐私：证据包导出、行级敏感标记 | `侧栏 → 数据治理 → 合规与数据隐私` |

### 3.6 自动化（Beta ✅）

| 任务 | 前端入口 |
|------|-----------|
| 报告生成器（Markdown/PDF/HTML/SVG/PNG）+ 分析中心汇总 | `侧栏 → 自动化与流式 → 报告生成器 / 分析中心` |
| 定时调度（Cron 表达式，触发本地管道或 ML 训练） | `侧栏 → 自动化与流式 → 调度中心` |
| 实时流处理：HTTP Ingest + StreamHub Kafka/MQTT 桥接（本机进程内消费）—— `侧栏 → 自动化与流式 → StreamHub / 实时` |

### 3.7 系统 / 账户

| 任务 | 前端入口 |
|------|-----------|
| 本地多用户 + RBAC（admin/approver/reader） | `侧栏 → 协作与多用户 → 角色管理` |
| 审批面板（本地审批，无需 team-server） | `侧栏 → 协作与多用户 → 审批面板` |
| 通知中心 / 文件锁 / 工作区发现（同局域网 P2P） | `侧栏 → 协作与多用户 → …` |
| 安全中心：密码策略、TOTP、审计日志 | `侧栏 → 系统 → 安全` |
| License 管理、ROI / TCO 测算、入门教程与帮助中心 | `侧栏 → 系统 → 产品与购买 / 帮助中心` |

> **一键核对命令**（研发侧自检用，用户可跳过）：
```bash
# 验证 Beta 守卫层短路（grep "all features unlocked" guard.rs）
grep -nE "full access|short-circuit" src-tauri/src/edition/guard.rs | head
```

---

## 四、需要其他组件协同才能完成的任务（本发布版本**不覆盖**）

以下任务桌面版 UI 中存在，但**依赖后续单独发布的组件**。在对应组件发布并部署前，相关页面会提示"不可用 / 未连接服务 / License 不足"。这是产品规划的一部分，**不是 Beta 版功能缺陷**。

| 能力 | 所需外部组件 | 当前桌面版状态 |
|------|-----------------|--------------------|
| **分布式集群计算**（跨节点大表 join、并行 ML 训练） | `loc-lens-coordinator` + ≥1 `loc-lens-worker`（gRPC / mTLS 可选） | 侧栏"集群管理"、"任务监控"可用，但需先部署 coordinator/worker 并指向其地址 |
| **团队席位池授权**（多人共用一份 License、席位租约 1h TTL、并发限制） | `team-server`（HTTP + WebSocket） | "团队中心 → 我的席位 / 任务看板"页面存在，Beta 单机下无席位概念 |
| **跨节点审批链**（多步骤审批，服务端状态机） | `team-server`（T0 子服务） | 本地"审批面板"可单步；多级链路依赖 team-server |
| **Web / CI 远程调用**（把 LocLens 当 HTTP 服务用） | `loc-lens-server`（headless REST，feature `rest-api`） | Beta 桌面版默认未开启该进程模式 |
| **命令行批量作业**（脚本化 ETL、cron 批跑） | `loc-lens-cli`（DuckDB + Pro/Team License） | 不在本发布交付范围 |
| **激活码签发 / License 运维** | `license-gen`（工具，非用户端组件） | 面向管理员；用户端在"产品与购买"里走离线激活 |

> **识别原则**：凡是需要"连接另一台主机上的服务"的任务 → 等对应组件发布。凡是可以"本机内跑起来"的任务 → Beta 直接用。

---

## 五、安装（Beta 桌面版）

**获取方式**：闭源发布模型，不开放 `git clone` 安装。请通过官方渠道下载对应平台的安装包，每个 Release 附带 `MANIFEST.json`（SHA256 权威清单）用于完整性校验。

### 5.1 系统要求

| 项 | 最低要求 |
|----|-----------|
| Linux | x86_64，glibc 2.31+，约 500 MB 可用磁盘 |
| Windows | Windows 10 / 11（x64） |
| macOS | Apple Silicon / Intel（见官方发布页面） |
| 内存 | 建议 ≥ 8 GB（大表 ML 训练建议 ≥ 32 GB） |
| 网络 | **核心分析零联网**；仅当启用 Team 席位 / 自动更新时需一次联网 |（均支持离线部署）

### 5.2 分平台安装步骤

#### Linux x86_64（`.deb` / AppImage）
1. 下载安装包并校验：
   ```bash
   sha256sum -c MANIFEST.json        # OK 再执行下一步
   sudo dpkg -i loclens_0.3.0_amd64.deb    # .deb 方式
   # 或 AppImage：
   chmod +x LocLens-0.3.0.AppImage && ./LocLens-0.3.0.AppImage
   ```
2. 从"应用程序"菜单启动 **LocLens**。

#### Windows 10+（`.exe` NSIS / `.msi`）
1. 双击 `loclens-installer.exe`，按向导一路 Next。
2. 或静默安装：
   ```powershell
   msiexec /i loclens.msi /qn        # 管理员终端执行
   ```
3. 桌面 / 开始菜单启动 **LocLens**。

#### macOS（`.dmg`）
1. 打开 `.dmg`，把 **LocLens** 拖入 `Applications`。
2. 首次启动若被 Gatekeeper 拦截：`系统设置 → 隐私与安全性 → 仍要打开`。

### 5.3 首次运行

- 桌面版在首次启动时于用户目录生成配置与 License：
  - Linux / macOS：`~/.config/loclens/license.json`（Beta 默认自动签发的本机 license）
  - Windows：`%APPDATA%/loclens/license.json`
- Beta 授权由编译期 `BETA_EXPIRES_AT` 决定有效期，无需激活码。详见 §2。


---

## 六、使用手册 

> **总原则**：每一步都是"侧栏点哪个 → 页面上填什么 / 点什么按钮 → 看到什么结果"。遇到报错先看该功能右上角的 `📖 操作指南`（每个分析页面自带一份内建帮助，直接抄它即可）。Beta 版所有页面默认可用。

### 6.0 启动与首次界面

1. 启动 **LocLens** 桌面应用。
2. 左侧侧栏自上而下有九大分组：`概览 · 数据基础 · 分析与建模 · 数据产品 · 行业方案 · 数据治理 · 自动化与流式 · 协作与多用户 · 团队中心 · 系统`（见 `App.vue navItems`）。
3. 右侧是内容区，顶部是当前页面的工作标题。
4. 底部状态栏显示 License 版本（Beta）与当前用户。

### 6.1 第一步 —— 把数据导进来（所有分析的前提）

> 对应侧栏：`数据基础 → 数据源`

**场景 A：本机文件（推荐）**
| 步 | 你在屏幕上要做的 | 结果 |
|---|------------------|------|
| 1 | 点右上角 **「添加数据源」** | 弹出表单 |
| 2 | 填 **名称**（如 `my_data`） | — |
| 3 | 选 **类型**：csv / json / parquet / excel / sas | — |
| 4 | 填 **文件路径**（如 `/home/user/data.csv`，Windows 用 `C:\data\a.csv`） | — |
| 5 | 点 **提交** | 列表里多出一行 |
| 6 | 点该行的 **「预览」** | 弹出前 50 行；核对列名与值 |
| 7 | 点该行的 **「加载」** | 把文件读入内存，其它页可用 |

> ⚠️ Beta 下本地文件**免费、不限次数**。MySQL/Postgres/MongoDB/ClickHouse 等远程库在 Beta 守卫也可用（datasource.rs:41 的 Pro gate 只作用于"外部数据库连接"；Beta 走 guard 短路放行）。

**场景 B：SQLite / DuckDB**
类型选 `sqlite`，路径填 `.db` 文件即可，同样 **预览 → 加载**。

### 6.2 第一步（续）—— 清洗脏数据

> 对应侧栏：`数据基础 → 数据清洗`

页面顶部给出六步工作流（i18n `cleaning.subtitle` 权威原文）：**手动转换数据类型 → 诊断 → 清理 → 验证 → 存储回溯 → 规则迭代**。每一步都是独立卡片：填参数 → 点 **Run** → 右侧看到结果统计与前后行数对比。清洗完点 **Save / 应用** 让后续页面拿到干净数据集。

### 6.3 第一步（续）—— 交互式查询

两条路可二选一（都能跑、都支持导出）：

| 入口 | 适合场景 |
|------|----------|
| `SQL 查询` | 一句 SELECT/FROM/WHERE 就搞定；页面自带 **📖 SQL 操作指南**抽屉，点开抄示例即可 |
| `Polars 查询` | 不会写 SQL？点选 filter / group / sort / select / export 五块卡片，填控件 → Run |

> 📌 Polars 页面典型示例（i18n `polars.gExampleText` 原文）：切到 **过滤** Tab → age 列 + gt + 30 → 执行 → 预览前 100 行 → 选 CSV + 路径 `/tmp/result.csv` → 导出。

### 6.4 建模 —— 一条命令跑完 ML Pipeline

> 对应侧栏：`分析与建模 → ML 工作室（工作流）`

| 步 | 操作 |
|---|------|
| 1 | 顶部 **名称** = `sales_predict`（会作为模型注册名） |
| 2 | 下拉选 **数据源**（6.1 已加载的那个，如 `my_data`） |
| 3 | 填 **目标列**（要预测的列；分类任务如 `label`，回归如 `price`） |
| 4 | 选 **任务类型**：classification / regression |
| 5 | 选 **算法**：随机森林 / 逻辑回归 / 决策树 / XGBoost / 线性回归（官方建议：分类→随机森林，回归→线性回归） |
| 6 | **测试集比例** 调 0.1–0.5，默认 0.20 |
| 7 | 先点 **自动检测特征**：系统会给出候选特征列与 JSON 面板 |
| 8 | 点 **Run** |

执行后按序跑 6 步（页面有进度条 + pending/running/completed/failed 状态灯）：

1. 特征选择 → 2. 数据拆分 → 3. 模型训练 → 4. 模型评估 → 5. ONNX 导出 → 6. 模型注册

任一步失败会进 **🚨 Dead Letter 队列**，点开可看错误消息与重试。全部完成后在 **工作流结果** 卡片看到 JSON 评估分数（分类：acc / F1；回归：R² / MSE）。

### 6.5 描述性分析 —— 快速了解数据长什么样

> `分析与建模 → 描述性分析`

典型操作：选数据集 → 勾选数值列 + 类别列 → 点 **Compute** → 页面展示六大 Tab（频数、集中趋势、离散度、分布形态、相关性、异常值）。每个 Tab 自带 ECharts 图。右上角 **导出** 可一键 Markdown / PNG / PDF。

### 6.6 统计推断 —— t / ANOVA / χ² / Kruskal-Wallis

> `分析与建模 → 统计检验`

选数据集与两/多列 → 选择检验方法卡片（t one-tail / paired-t / ANOVA / Kruskal-Wallis / Fisher exact / χ²）→ **Run** → 结果表含 p-value、效应量、多重校正 (BH/FDR)。p < 0.05 标绿，p ≥ 0.1 标红。

### 6.7 时序预测 —— Prophet / ARIMA / ETS

> `分析与建模 → 时序预测`

1. 选数据集 + **日期列** + **值列**。
2. 选算法（Prophet / ARIMA / Holt-Winters / ETS）+ **频率**（D/W/M）。
3. **分解 Tab**：STL/Holt 给出 Trend / Seasonal / Residual 三曲线。
4. **预测 Tab**：填 horizon → Run → 输出未来 N 期点估计 + 95% CI 带。
5. **对比 Tab**：多模型同窗画线，看哪个拟合最好。

### 6.8 聚类分析 —— K-Means++ / GMM / DBSCAN

> `分析与建模 → 聚类分析`

选数据集与数值列 → 算法下拉（含初始质心采样参数）→ **Run** → 输出：
- 轮廓系数 silhouette（衡量簇质量，越大越好）
- ELBO / BIC（GMM）
- 散点图带簇色 + KMeans 中心红叉

Beta 里聚类走 `commands/clustering.rs`，不检查 edition，任何 License 都能用。

### 6.9 PCA / 主成分

> `分析与建模 → PCA/主成分`

选数据 + 数值列数 → 填保留成分（如 0.85 累计解释率）→ **Run** → 输出特征向量载荷矩阵、scree plot、前二成分的散点图。

### 6.10 行业方案 —— 电商 / 金融 / 互联网三大模板

> `行业方案` 组下三个入口，每个都是"预置数据契约 + 一键 Run"：

- **电商**（`/industry/ecommerce`）：A/B 实验显著性 · 购物篮关联规则 · RFM 分群
  - i18n 内建指南 `ecom.guideHeadline`「📖 电商零售行业方案操作指南」
- **金融**（`/industry/finance`）：评分卡（Logistic/Poisson + Weight of Evidence）· VaR（蒙特卡罗 / 参数法，含压力测试）· 反欺诈（规则命中 + 异常分数）
- **互联网**（`/industry/internet`）：漏斗（Funnel）· 留存 Cohort · LTV

操作套路都是三步：**填数据列映射 → Run → 读结论卡**。每页右侧面板直接抄 i18n `guide*` 原文即可，不猜测。

### 6.11 报告交付 —— 一键出 PDF / Markdown / PNG

| 入口 | 作用 |
|------|------|
| `自动化与流式 → 分析中心` | 汇总所有已跑过的分析，按主题归档 |
| `自动化与流式 → 报告生成器` | 选模板（KPI/图表/Markdown）→ 填标题与受众 → **Export** 选 PDF / HTML / SVG / PNG / Markdown |

### 6.12 定时调度 —— 让任务自己跑

> `自动化与流式 → 调度中心`

1. 点 **新建计划**。
2. 名称 + 触发方式（一次性 / Cron）。
3. Cron 例：`0 9 * * 1` = 每周一 9:00。
4. 任务内容：指向任意 ML 工作流 / 分析中心条目 / Polars 脚本。
5. **启用** → 状态栏看到下次执行时间。

### 6.13 多用户 / RBAC（Beta ✅）

| 入口 | 权限要点 |
|------|----------|
| `协作与多用户 → 角色管理`（仅 admin 可见） | 建账号、分配 admin / approver / reader 三个预设角色 |
| `协作与多用户 → 审批面板`（approver/admin） | 单步本地审批；多级链路需 team-server（§4） |
| `协作与多用户 → 文件锁管理` | 同一文件的共享/排他读锁，租约 TTL 自动过期 |
| `协作与多用户 → 工作区发现` | 同局域网 UDP 广播注册 / Ping / 申请加入（P2P） |

> ⚠️ 本地审批 ≠ team-server 服务端审批：前者进程内状态机、Beta 即开即用；后者依赖 §4 中的 **team-server** 组件，跨人审批链需等待。

### 6.14 License / 激活管理

- `系统 → 产品与购买`：查看当前 Beta 到期日（若编译时未设 `BETA_EXPIRES_AT` 则为"永久"）。
- 收到正式激活码后：点 **激活** → 粘贴 Base64 字符串 → RSA 校验通过即生效（guard.rs 走 `verify_paid_signature`）。
- 离线激活无需联网，仅用本地公钥 + `public.pem`。

### 6.15 帮助与教程（Beta ✅）

- `系统 → 帮助中心`：内置图文教程，覆盖本文所有页面。
- `系统 → 入门教程`：admin 视角的分步演练。
- `仪表盘`：**ROI 计算器 / TCO 建模器**（admin）——用于向上汇报的量化论证工具。

---

## 七、常见问题 FAQ

**Q1. Beta 版和正式正式版（Pro / Team / Enterprise）有什么区别？**
- **权限**：Beta ≥ 全部档位，`edition_level(Beta) = u8::MAX`（`src-tauri/src/edition/edition.rs:1260`），所有 `require_edition(min)` 对 Beta 一律通过。换句话说：**你能用 Pro / Team 用的，Beta 都能用**。
- **有效期**：由编译期 `BETA_EXPIRES_AT` 决定；到期后自动降级为 Community（部分 Pro/Team/E 专属功能拒绝）。详见 §2。

**Q2. 为什么"集群管理 / 团队席位 / Web API"页面点不响？**
Beta 版**授权能过守卫**，但真正执行任务时**需要对应的外部进程在线**：coordinator + worker（`§1.2 #3/#4`）、team-server（`#5`）、loc-lens-server（`#1`）。这不是 Bug，是"单机 Beta + 远端组件尚未发布"的产品状态；见 §4。

**Q3. ML Studio 里的分类 / 回归 / 聚类算法都算在 Beta 里吗？**
- **都在**：`ml.rs / clustering.rs / commands/*.rs` 对 Beta 放行（Beta=u8::MAX）。
- 区别是"能力 vs 硬件成本"：小数据集 (< 10M 行) 单机秒级；大表建议 ≥32 GB RAM 或等待 **coordinator + worker** 集群组件发布后再切分布式。

**Q4. 数据在本地会泄露吗？**
- 核心分析（Polars / SQL / ML）全在本进程 + 本机 RAM；无外发请求。
- REST Server (`feature rest-api`) 默认只监听 localhost；LAN 广播仅限工作区发现（UDP）。
- 详见 `Docs/` 目录下的《合规与数据隐私》章节。

**Q5. 我能不能自己编译开发版？**
可以，但**不建议终端用户这么做**——官方 Release 已含完整优化（fat LTO + strip symbols）+ Beta License 注入（`BETA_EXPIRES_AT`）。研发侧请走内部构建流水线；相关脚本见 `scripts/`。

**Q6. Linux deb 装完打不开 / Windows UAC 弹窗？**
- Linux：确认 `glibc ≥ 2.31`、安装依赖 `libgtk-3 libwebkit2gtk-4.0`（Tauri GUI）。
- Windows：右键管理员运行一次，或把 `%APPDATA%/loclens/` 加入杀毒白名单。

**Q7. Beta License 的到期日怎么查？**
`系统 → 产品与购买` 里会显示 `expires_at`；或在终端 `cat ~/.config/loclens/license.json | grep expires_at`（Windows: `%APPDATA%/loclens/license.json`）。若返回 `0`，表示由 feature `beta-expiry` 编译时未注入 → 永不过期。

**Q8. 我已有 Pro license，能同时享受 Beta 的功能吗？**
可以。Beta ≥ Pro ≥ Team 的 level；正式 license 到期前一切照旧，且 Beta 短路（u8::MAX）保证不会因"档位回退"掉功能。

---

**README 版本**：随 LocLens v0.3.0 · workspace v0.2.0 · 生成于 2026-12-03。

*— End of README —*
