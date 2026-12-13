# 输出协议标准（Output Protocol）

> **Standardized Output Format for All Skills**
>
> 统一的输出格式规范，确保技能输出数据的一致性和可复用性。

---

## 1. 通用输出字段

所有技能必须包含以下通用字段：

```yaml
common_output:
  # 元数据
  metadata:
    skill_name: str         # 技能名称（如 "c6 cost-analyze"）
    version: str            # 输出格式版本（如 "v1.0"）
    timestamp: str          # 输出时间（ISO 8601）
    processing_time: float  # 处理耗时（秒）

  # 数据质量
  quality:
    completeness: str       # 完整性（"完整"、"部分"、"缺失"）
    confidence: str         # 置信度（"高"、"中"、"低"）
    data_sources: list      # 数据来源列表

  # 状态
  status:
    code: int               # 状态码（200=成功，400=错误，500=异常）
    message: str            # 状态消息
    warnings: list          # 警告列表（可选）
```

---

## 2. 结构化数据输出

核心分析结果必须以结构化格式输出：

```yaml
structured_output:
  # 核心结论
  conclusion:
    summary: str            # 结论摘要（1-2句话）
    recommendation: str      # 建议（"Go"、"No-Go"、"有条件Go"等）
    key_insights: list      # 关键洞察列表

  # 详细分析
  analysis:
    # 根据技能不同，包含不同的分析维度
    # 如成本分析包含 cost_breakdown，质量分析包含 risk_assessment
    ...

  # 行动建议
  action_items:
    immediate: list        # 立即行动项
    short_term: list       # 短期行动项（1-3个月）
    long_term: list         # 长期行动项（3个月以上）

  # 支持数据
  supporting_data:
    calculations: dict     # 计算过程（如适用）
    assumptions: list      # 假设条件
    references: list       # 参考资料
```

---

## 3. Bridge Schema 输出

当输出需要被其他技能使用时，必须输出 Bridge Schema：

```yaml
bridge_output:
  schema_name: str         # Bridge Schema 名称（如 "c6_cost_analysis_output"）
  schema_version: str      # Schema 版本（如 "v1.0"）
  data:                    # 符合 Bridge Schema 定义的数据
    # ... 具体字段 ...
```

---

## 4. 使用示例

### 示例 1：C6 成本分析输出

```yaml
metadata:
  skill_name: "c6 cost-analyze"
  version: "v1.0"
  timestamp: "2026-04-11T10:05:00Z"
  processing_time: 2.3

quality:
  completeness: "完整"
  confidence: "高"
  data_sources: ["市场询价", "历史数据", "行业基准"]

status:
  code: 200
  message: "分析完成"

structured_output:
  conclusion:
    summary: "该注塑件应然成本为 8.5 元，供应商报价 15 元偏高 76%。"
    recommendation: "建议进入 P8 成本执行模块进行详细拆解谈判。"
    key_insights:
      - "材料成本占比 60%，为主要成本驱动因素"
      - "工艺复杂度为中等，可通过优化模具降低成本"
      - "批量每增加 1 万件，单位成本可降约 5%"

  analysis:
    cost_breakdown:
      material_cost: 5.1
      labor_cost: 1.7
      overhead_cost: 1.0
      profit_margin: 0.7
      should_cost: 8.5

    pricing_factors:
      complexity: "中"
      volume: "大批量"
      region: "华东"
      quality_tier: "工业级"

  action_items:
    immediate:
      - "发起 P8 cost-execution 进行 Should-Cost 拆解"
      - "准备报价单审查话术"
    short_term:
      - "寻找备选供应商"
      - "与研发讨论国产替代方案"

bridge_output:
  schema_name: "c6_cost_analysis_output"
  schema_version: "v1.0"
  data:
    material_info:
      category: "注塑件"
      name: "ABS 外壳"
      spec: "100mm x 50mm x 20mm"
    cost_structure:
      material_cost: 5.1
      labor_cost: 1.7
      overhead_cost: 1.0
      profit_margin: 0.7
      should_cost: 8.5
    # ... 其他字段 ...
```

### 示例 2：错误输出

```yaml
metadata:
  skill_name: "p8 cost-execution"
  version: "v1.0"
  timestamp: "2026-04-11T10:10:00Z"
  processing_time: 0.5

status:
  code: 400
  message: "输入数据不完整"
  errors:
    - "缺少必填字段：material_info.category"
    - "cost_structure.should_cost 必须大于 0"

structured_output:
  conclusion:
    summary: "无法完成分析，请补充必要信息。"
    recommendation: "请提供物料品类、数量等基本信息。"
```

---

## 5. 输出质量标准

### 5.1 完整性等级

| 等级 | 定义 | 示例 |
|------|------|------|
| 完整 | 所有字段已填写，数据来源可靠 | 成本拆解包含所有成本项 |
| 部分 | 核心字段已填写，部分字段缺失 | 成本拆解缺少利润数据 |
| 缺失 | 核心字段缺失，无法得出结论 | 仅知道价格，不知道成本构成 |

### 5.2 置信度等级

| 等级 | 定义 | 判断标准 |
|------|------|----------|
| 高 | 数据来源可靠，分析逻辑完整 | 有多个独立数据源交叉验证 |
| 中 | 数据来源部分可靠，分析有一定假设 | 有历史数据但缺少当前数据 |
| 低 | 数据来源不可靠或缺失 | 仅凭经验估算，无数据支撑 |

---

*Output Protocol v1.0*
