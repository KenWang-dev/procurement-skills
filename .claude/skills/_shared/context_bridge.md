# Context Bridge - 技能间数据握手协议

> **Data Handshake Protocol for Skill Chains**
>
> 定义跨技能数据传递的结构化格式，避免自然语言传递造成的信息损失。

---

## 1. 设计原则

| 原则 | 说明 |
|------|------|
| **结构化优先** | 强制使用 JSON/YAML 格式，拒绝自然语言"理解" |
| **Schema 固定** | 每个技能的输入/输出格式预先定义，不可随意增减字段 |
| **向后兼容** | 新增字段可选，不破坏既有集成 |
| **类型严格** | 数值、字符串、枚举必须符合类型定义 |

---

## 2. 数据流向图

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│ CEA 认知层   │ ───→ │ MGT 管理层   │ ───→ │ PUR 执行层   │
│ (c0-c7)     │      │ (m1-m5)     │      │ (p1-p9)     │
└─────────────┘      └─────────────┘      └─────────────┘
      ↓                      ↓                      ↓
 输出:认知报告           输出:决策方案            输出:执行清单
      ↓                      ↓                      ↓
 桥接:认知数据包          桥接:决策数据包          桥接:执行数据包
```

---

## 3. 核心 Bridge Schema

### 3.1 成本认知 → 成本执行（C6 → P8）

**C6 cost-analyze 输出格式**：

```yaml
c6_cost_analysis_output:
  # 物料基础信息
  material_info:
    category: str           # 物料品类（"注塑件"、"电阻"、"芯片"）
    name: str               # 物料名称
    spec: str               # 规格描述

  # 成本构成分析
  cost_structure:
    material_cost: float    # 材料成本（元）
    labor_cost: float       # 人工成本（元）
    overhead_cost: float    # 制造费用（元）
    profit_margin: float    # 合理利润（元）
    should_cost: float      # 应然成本总计（元）

  # 定价影响因素
  pricing_factors:
    complexity: str         # 复杂度（"低"、"中"、"高"）
    volume: str             # 批量（"小批量"、"大批量"）
    region: str             # 区域（"华东"、"华南"）
    quality_tier: str       # 质量等级（"标准"、"工业级"、"车规级"）

  # 数据来源
  sources:
    market_price: list      # 市场价格数据 [{source: "xx", price: 1.23}]
    competitor_price: list  # 竞品价格数据
    historical_data: list   # 历史价格数据
```

**P8 cost-execution 输入格式**：

```yaml
p8_should_cost_input:
  # 继承 C6 输出
  from: "c6 cost-analyze"
  inherit: "c6_cost_analysis_output"

  # P8 额外需求
  execution_context:
    target_price: float     # 目标价格（用户期望）
    quantity: int           # 订单量
    urgency: str            # 紧急度（"正常"、"加急"、"紧急"）
    supplier_type: str      # 供应商类型（"原厂"、"代理商"、"贸易商"）

  # 谈判筹码
  leverage:
    annual_volume: float    # 年采购量
    alternative_count: int  # 备选供应商数量
    switching_cost: float   # 切换成本
```

---

### 3.2 质量认知 → 质量执行（C7 → P9）

**C7 quality-analyze 输出格式**：

```yaml
c7_quality_analysis_output:
  # 物料质量属性
  quality_attributes:
    criticality: str        # 关键度（"关键件"、"重要件"、"一般件"）
    failure_mode: str       # 失效模式（"致命"、"主要"、"次要"）
    quality_standard: str   # 质量标准（"IPC-2"、"IATF16949"、"ISO9001"）

  # 质量风险评级
  risk_assessment:
    technical_risk: str     # 技术风险（"高"、"中"、"低"）
    supply_risk: str        # 供应风险（"高"、"中"、"低"）
    esg_risk: str           # ESG 风险（"高"、"中"、"低"）

  # 质量控制要求
  quality_requirements:
    aql_standard: str       # AQL 标准（"GB/T 2828.1"）
    inspection_level: str   # 检验水平（"I"、"II"、"III"）
    test_requirements: list # 测试要求清单

  # 质量基准
  benchmarks:
    industry_dppm: int      # 行业平均 PPM
    target_dppm: int        # 目标 PPM
    current_dppm: int       # 当前 PPM（如有）
```

**P9 quality-execution 输入格式**：

```yaml
p9_quality_execution_input:
  # 继承 C7 输出
  from: "c7 quality-analyze"
  inherit: "c7_quality_analysis_output"

  # P9 执行需求
  execution_context:
    batch_size: int         # 批次大小
    inspection_type: str    # 检验类型（"来料检验"、"过程检验"、"出货检验"）
    defect_history: list    # 不良历史记录

  # 索赔依据
  claim_basis:
    contract_terms: dict    # 合同条款引用
    quality_agreement: dict # 质量协议引用
    historical_claims: list # 历史索赔记录
```

---

### 3.3 公司认知 → 供应商管理（C3 → M3）

**C3 company-research 输出格式**：

```yaml
c3_company_research_output:
  # 公司基础信息
  company_basic:
    name: str               # 公司名称
    industry: str           # 所属行业
    location: str           # 所在地
    founded_year: int       # 成立年份

  # 股权结构
  ownership:
    actual_controller: str  # 实际控制人
    ownership_structure: list # 股权结构列表
    subsidiaries: list      # 子公司列表

  # 经营状况
  business_status:
    revenue: float          # 营收（亿元）
    profit_margin: float    # 利润率
    employee_count: int     # 员工数量
    market_position: str    # 市场地位（"头部"、"腰部"、"尾部"）

  # 风险信号
  risk_signals:
    litigation: list        # 诉讼记录
    penalties: list         # 行政处罚
    financial_health: str   # 财务健康度（"健康"、"关注"、"风险"）

  # ESG 红线
  esg_red_flags:
    entity_list: bool       # 是否命中实体清单
    environmental: list     # 环保处罚
    labor: list             # 劳工问题
    ethics: list            # 商业伦理问题
```

**M3 supplier-management 输入格式**：

```yaml
m3_supplier_management_input:
  # 继承 C3 输出
  from: "c3 company-research"
  inherit: "c3_company_research_output"

  # M3 准入评估需求
  accessment_context:
    stage: str              # 评估阶段（"S01 准入"、"S02 考核"、"S03 优化"）
    category: str           # 物料品类
    annual_volume: float    # 预计年采购额（万元）

  # 准入标准
  accessment_criteria:
    technical_threshold: float  # 技术门槛分数
    quality_threshold: float    # 质量门槛分数
    delivery_threshold: float   # 交付门槛分数
    cost_threshold: float       # 成本门槛分数
    esg_threshold: float         # ESG 门槛分数

  # 决策权限
  decision_authority:
    approver: str           # 审批人
    approval_limit: float  # 审批限额（万元）
```

---

## 4. 使用规范

### 4.1 数据传递时机

| 场景 | 触发条件 | 数据流向 |
|------|----------|----------|
| **Should-Cost 拆解** | 用户要求成本拆解，且 C6 已分析过 | C6 → P8 |
| **质量执行索赔** | 用户要求质量索赔，且 C7 已分析过 | C7 → P9 |
| **供应商准入** | 用户要求供应商审查，且 C3 已调研过 | C3 → M3 |

### 4.2 数据检查清单

发送方（输出者）必须确保：
- [ ] 所有必填字段已填写
- [ ] 数值类型正确（int/float）
- [ ] 枚举值在预定义范围内
- [ ] 数据来源可追溯

接收方（输入者）必须检查：
- [ ] 数据来源是否可信
- [ ] 字段缺失如何处理（拒绝/补充/默认值）
- [ ] 数据时效性（如 C6 数据是否过时）
- [ ] 数据冲突时如何仲裁

### 4.3 错误处理

| 错误类型 | 处理方式 |
|---------|---------|
| 字段缺失 | 拒绝接收，要求发送方补全 |
| 类型错误 | 降级处理或拒绝接收 |
| 值超出范围 | 标记异常，使用保守值 |
| 来源不可信 | 标记数据来源，建议用户复核 |

---

## 5. 扩展指南

### 5.1 新增 Bridge Schema

当需要新增技能间数据传递时：

1. 在本文档中添加新的 Schema 定义
2. 更新相关技能的 SKILL.md，引用 Bridge Schema
3. 在技能的 references 中说明如何使用 Bridge 数据

### 5.2 版本管理

| 版本 | 日期 | 更新内容 |
|------|------|---------|
| v1.0 | 2026-04-11 | 初始版本：定义 C6→P8、C7→P9、C3→M3 三条核心数据流 |

---

*Context Bridge v1.0 — 技能协作的数据基础设施*
