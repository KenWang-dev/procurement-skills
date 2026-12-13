# procurement-skills · 采购与供应链 AI Skill 体系（21 Skills）

> 一套面向采购与供应链从业者的 Claude Code Skill 体系：覆盖 **CEA 认知（7）→ MGT 管理（5）→ PUR 执行（9）** 三层 21 个专业场景，把采购岗位隐性经验蒸馏为可调用、可复用、可路由的数字专家库。
>
> MIT License · 适配 Claude Code（及其他支持 `SKILL.md` 规范的 AI Agent 工具）

---

## 为什么做这套 Skill 体系

通用聊天工具回答采购问题常见四个短板：缺行业与岗位判断力、散点输出无框架、没有上下文记忆、好结果难以复用给团队。

本仓库用 **「岗位蒸馏」** 的方式，将电子制造与工业采购的核心方法论沉淀为 21 个结构化 Skill：

- **Know-how**：内嵌采购与供应链一线判断框架与检查点
- **系统框架**：以第一性原理 × MECE × 帕累托构建分析矩阵（如 `8D × 3I`、`6D × 3I`）
- **智能路由**：每个 Skill 的 YAML `description` 明确界定触发边界，日常直接用自然语言提问即可自动分派；输入模糊时由 `target-research`（c0 综合门诊）先扫描再分诊
- **沉淀复用**：纯 Markdown 文件组织，一次写好、团队共享、`git pull` 持续演进

---

## 三层架构全景（CMP · 21 Skills）

```
看懂市场（CEA 认知层 · 7） ──▶ 管好内部（MGT 管理层 · 5） ──▶ 做好落地（PUR 执行层 · 9）
       环境雷达 / 扫描仪                 决策管理                         执行有法
```

### 1. CEA 认知层（Cognition · 7 个）— 看懂市场

| 编号 | 中文名 | Skill 目录 / 调用名 | 核心框架 | 典型场景 |
|---|---|---|---|---|
| c0 | 综合门诊（调度中枢） | `target-research` | 6 层 × 3 指标扫描与分诊 | 输入模糊、不确定该用哪个 Skill 时 |
| c1 | 行业研究 | `industry-research` | 8 维度行业全景格局 | 进新行业、看市场规模 / 竞争 / 趋势 |
| c2 | 技术研究 | `technology-research` | 6D × 3I 技术壁垒与路线 | 评估元器件技术壁垒、技术路线与国产替代 |
| c3 | 公司研究 | `company-research` | 8D × 3I 公司 DNA 画像 | 对已知公司做深度背调 / 供应商尽调 |
| c5 | 产品分析 | `product-analyze` | 8 维拆解产品本质属性 | 产品选型对比、摸清规格与生态 |
| c6 | 成本认知 | `cost-analyze` | 8D × 3I 理论成本与基准 | 建陌生产品的成本 / TCO 理论框架 |
| c7 | 质量认知 | `quality-analyze` | 8D × 3I 质量体系基准 | 建元器件失效与质量控制理论认知 |

### 2. MGT 管理层（Management · 5 个）— 管好内部

| 编号 | 中文名 | Skill 目录 / 调用名 | 核心框架 | 典型场景 |
|---|---|---|---|---|
| m1 | 项目管理 | `project-management` | 10 维 NPI 全生命周期 | 新项目启动、延期救火、跨职能协调 |
| m2 | 风险管理 | `risk-management` | 8 维风险 + ISO 31000 | 供应商风险、BCP、ESG 合规审查 |
| m3 | 供应商管理 | `supplier-management` | 8 阶段全生命周期（S01–S08） | 准入审核、绩效考评、退出切换 |
| m4 | 支出战略 | `spend-strategy` | 8D × 25I 年度品类作战地图 | 年度大盘、品类战略、跨 BU 集采 |
| m5 | 供应链金融 | `payment-finance` | 6D 工具 + 25 个实战手段 | 账期 / DPO / 汇率 / SCF / 返利操盘 |

### 3. PUR 执行层（Procurement · 9 个）— 做好落地

| 编号 | 中文名 | Skill 目录 / 调用名 | 核心框架 | 典型场景 |
|---|---|---|---|---|
| p1 | 供应商寻源 | `supplier-analyze` | 6 维 × 3 指标寻源评估 | 找新供应商、候选筛查、市场扫描 |
| p2 | P2P 替代料 | `p2p-analyze` | 8D × 3I 替代可行性评估 | 换料评审、Cross Ref、AVL 新增 |
| p3 | 需求管理 | `demand-analyze` | 6 维需求风险与合规 | 紧急 / 口头需求留痕、识别伪紧急 |
| p4 | 交付追踪 | `delivery-track` | 催 / 增 / 替 / 调 / 谈 / 防六维 | 延误、缺料停线、客户催货应对 |
| p5 | 供应商谈判 | `negotiation-supplier` | 六维谈判体系（D1–D6） | 年降、涨价应对、索赔、新导入谈判 |
| p6 | 合同管理 | `contract-management` | 七维合同全周期（M1–M7） | 起草审核、风险条款、争议索赔 |
| p7 | 财务对账 | `payment-execution` | 对账 / 发票 / 款项实操 | 三单匹配、增值税专票、红冲 / Debit Note |
| p8 | 成本执行 | `cost-execution` | 6D × 3I 核价与降本战术 | Should-Cost 核价、BOM 扒皮、Open-Book |
| p9 | 质量执行 | `quality-execution` | 6D × 3I 来料风控与 8D 审核 | 来料索赔、AQL 抽样、审 8D 真伪、PCN 防守 |

---

## 快速上手（4 步跑起来）

### 方式一：直接克隆整个仓库使用（推荐）

```bash
git clone https://github.com/KenWang-dev/procurement-skills.git
cd procurement-skills
claude
```

进入 Claude Code 后，`.claude/skills/` 下的 21 个项目级 Skill 会自动加载，支持三种调用方式：

1. **直接提问（智能路由）**：`帮我背调一下某家开关电源供应商，看看交付和财务风险`
2. **显式命令调用**：`/company-research 某目标企业，用于新项目电源供应商准入背调`
3. **自然语言点名**：`请使用 cost-execution 帮我拆解这份 PCB 报价单`

### 方式二：按需挑选单个 Skill 放到你的项目

1. 下载本仓库（`Code → Download ZIP` 或 `git clone`）
2. 将需要的技能文件夹（例如 `company-research/`）及公共协议目录 `_shared/` 复制到你工作目录的 `.claude/skills/` 下
3. 在该项目根目录启动 `claude` 即可调用

> 提示：每个 Skill 文件夹里的 `SKILL.md` 是入口说明，`references/` 存放完整方法论框架；调用结果请务必核对**业务问题是否答准、事实是否有来源和日期、观点与事实是否区分**。

---

## 仓库目录结构

```text
procurement-skills/
├── .claude/
│   └── skills/
│       ├── _shared/                  # 跨 Skill 共用协议（context_bridge / input-protocol / output-protocol）
│       │
│       ├── target-research/          # c0 综合门诊（调度中枢）
│       ├── industry-research/        # c1 行业研究
│       ├── technology-research/      # c2 技术研究
│       ├── company-research/         # c3 公司研究（每个 Skill 内含 SKILL.md + references/）
│       ├── product-analyze/          # c5 产品分析
│       ├── cost-analyze/             # c6 成本认知
│       ├── quality-analyze/          # c7 质量认知
│       │
│       ├── project-management/       # m1 项目管理
│       ├── risk-management/          # m2 风险管理
│       ├── supplier-management/      # m3 供应商管理（含 references/industries/ 行业适配参考）
│       ├── spend-strategy/           # m4 支出战略
│       ├── payment-finance/          # m5 供应链金融
│       │
│       ├── supplier-analyze/         # p1 供应商寻源
│       ├── p2p-analyze/              # p2 P2P 替代料
│       ├── demand-analyze/           # p3 需求管理
│       ├── delivery-track/           # p4 交付追踪
│       ├── negotiation-supplier/     # p5 供应商谈判
│       ├── contract-management/      # p6 合同管理
│       ├── payment-execution/        # p7 财务对账
│       ├── cost-execution/           # p8 成本执行
│       └── quality-execution/        # p9 质量执行
├── .gitignore                        # 保留 !.claude/ 追踪项目级 Skill
├── LICENSE                           # MIT License
└── README.md
```

---

## 免责声明与数据安全

- 本仓库仅包含通用采购与供应链方法论框架，不含任何真实企业商业机密或个人身份信息。
- 在实际工作中使用时，请**先对真实报价、BOM、合同与供应商敏感信息脱敏**，并遵守所在企业的信息安全规范。

## License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork、提 Issue 交流或按你所在行业二次蒸馏。
