# 输入协议标准（Input Protocol）

> **Standardized Input Format for All Skills**
>
> 统一的输入格式规范，确保技能接收数据的一致性。

---

## 1. 通用输入字段

所有技能必须支持以下通用字段：

```yaml
common_input:
  # 用户信息
  user:
    name: str               # 用户姓名（可选）
    role: str               # 用户角色（"采购"、"研发"、"质量"等）
    department: str         # 部门（可选）

  # 会话上下文
  context:
    conversation_id: str    # 会话 ID（系统生成）
    timestamp: str          # 时间戳（ISO 8601）
    previous_skills: list   # 之前调用过的技能列表

  # 紧急度
  urgency:
    level: str             # 紧急度（"正常"、"加急"、"紧急"）
    deadline: str           # 截止时间（如适用，ISO 8601）
    reason: str             # 紧急原因（可选）
```

---

## 2. 数据来源引用

当数据来自其他技能时，必须引用 Bridge Schema：

```yaml
data_source:
  from_skill: str           # 来源技能（如 "c6 cost-analyze"）
  bridge_schema: str        # 使用的 Bridge Schema 名称
  timestamp: str            # 数据生成时间
  version: str              # Schema 版本（如 "v1.0"）
```

---

## 3. 错误处理

### 3.1 缺失必填字段

当必填字段缺失时的处理策略：

| 字段类别 | 处理方式 |
|---------|---------|
| 关键业务数据 | 拒绝处理，要求用户补充 |
| 上下文信息 | 使用默认值，提示用户可优化 |
| 可选元数据 | 忽略，不影响核心功能 |

### 3.2 数据验证

- **类型验证**：int/float/str/bool 必须匹配
- **范围验证**：枚举值必须在预定义范围内
- **业务验证**：数值必须在合理业务范围内（如成本不能为负）

---

## 4. 使用示例

### 示例 1：直接输入（无数据来源）

```yaml
# 用户直接提问："帮我拆解这个注塑件的成本"
user_input:
  query: "帮我拆解这个注塑件的成本"
  attachments:
    - type: "image"
      url: "part_photo.jpg"
    - type: "document"
      url: "spec.pdf"
```

### 示例 2：带数据来源的输入

```yaml
# C6 已分析过，P8 继承数据
user_input:
  query: "根据 C6 的分析，给我 Should-Cost 拆解"
  data_source:
    from_skill: "c6 cost-analyze"
    bridge_schema: "c6_cost_analysis_output"
    timestamp: "2026-04-11T10:00:00Z"
    version: "v1.0"
  additional_context:
    target_price: 10.0
    quantity: 50000
```

---

*Input Protocol v1.0*
