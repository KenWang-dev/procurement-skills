---
name: company-research
description: "Comprehensive company analysis framework for supplier evaluation, commercial due diligence, and business research. Use when users ask to research or research a company, evaluate suppliers or vendors, assess company creditworthiness or business risk, conduct commercial due diligence, compare companies for supplier selection, or investigate company background, ownership, or financial health. The skill provides an 8-dimension structured framework (Identity, Scale, Governance, Capability, Market, Financial, Reputation, Trend) with 3 key indicators per dimension."
---

# Company Research

---

## Overview

Perform deep company analysis using a structured 8-dimension framework derived from first principles. This skill transforms company research from ad-hoc information gathering into a systematic evaluation process suitable for supplier selection, commercial due diligence, and investment assessment.

## Analysis Framework

The framework follows three fundamental questions:

1. **Why does it exist?** (Dimensions 1-2: Identity & Scale)
2. **How does it exist?** (Dimensions 3-6: Governance, Capability, Market, Financial)
3. **How does it sustain existence?** (Dimensions 7-8: Reputation & Trend)

### Quick Reference Card

```
8 Dimensions × 3 Indicators = 24 Key Data Points

身份: 业务定义 · 地理版图 · 所有权
规模: 营收 · 人员 · 资产
治理: 高管背景 · 治理结构 · 关键人依赖
能力: 技术壁垒 · 产品矩阵 · 研发投入
市场: 份额排名 · 竞争格局 · 生态位
财务: 盈利 · 现金流 · 偿付力
信誉: 客户质量 · 行业口碑 · 合规记录
趋势: 发展阶段 · 增长引擎 · 风险与机会
```

## Workflow

### Step 1: Gather Basic Information

Ask the user for the company name and any specific analysis focus (e.g., supplier evaluation, investment research, competitor analysis).

### Step 2: Select Analysis Depth

| Mode | Duration | When to Use | Dimensions Covered |
|------|----------|-------------|-------------------|
| **初筛 (Quick Screen)** | 5 min | Initial filtering, "is it worth deeper look?" | 1, 2, 6 |
| **精筛 (Detailed Screen)** | 30 min | Supplier candidate evaluation | 1, 2, 4, 5, 6, 7 |
| **深度评审 (Deep Dive)** | 2-4 hrs | Final supplier selection, major partnership | All 8 dimensions |

### Step 3: Execute Analysis

For each dimension, collect 3 key indicators following the priority in [framework.md](references/framework.md).

**⚠️ DATA FRESHNESS REQUIREMENT (CRITICAL):**

- **Default time baseline**: Use the most recently completed full year data (e.g., if current year is 2026, use 2025 data; if Q1-Q2 2026, 2025 full-year is preferred with 2026 interim when available)
- **Search with time filters**: Always add time constraints when searching (e.g., "2025年", "2025财报", "last 12 months", "past year")
- **Explicitly label data year**: Every data point MUST include its time reference (e.g., "2025年营收", "2024年数据")
- **Reject stale data**: If found data is >2 years old without justification, mark as ⚠️ 过时数据 and seek newer sources
- **Trend emphasis**: Always provide year-over-year comparison (e.g., "vs 2024年 +X%")

**Information Source Priority:**
1. Official disclosures (年报, 招股书, 监管公告) — **优先获取最新年度财报**
2. Authoritative third-party (Gartner/IDC, 信用评级) — **使用最新报告**
3. Financial data platforms (新浪财经, 东方财富, Bloomberg) — **筛选最新数据**
4. Business databases (天眼查, 企查查) — **关注近期变更**
5. Media and reputation (行业媒体, Glassdoor, 脉脉) — **最近12个月动态**
6. Inference and estimation (mark with ⚠️) — **仅当最新数据不可得时使用**

### Step 4: Output Structure

```
📋 公司 DNA 画像：[公司名称]
├── 一句话速写（30字内概括）
├── 维度 1-8 逐项分析（含数据引用）
├── 🔴 风险雷达（Top 3 潜在风险）
├── 🟢 机会窗口（Top 3 潜在机会）
└── 💡 合作建议（评级 + 关键关注点）
```

### Step 5: Cross-Validation Check

Review the analysis against cross-validation signals in [framework.md](references/framework.md):

| Signal Pattern | Meaning |
|----------------|---------|
| 营收高增长 + 经营现金流持续为负 | 可能"烧钱换规模" |
| 技术壁垒强 + 客户高度集中 | 商业化路径狭窄 |
| 管理层频繁更替 + 诉讼记录增多 | 内部治理问题 |
| 市场份额领先 + 研发投入下降 | 吃老本阶段 |
| 高负债 + 处于衰退阶段 | 供应中断风险高 |

## Output Principles

- **数据时效优先** - All data MUST be from the most recent available year (default: last completed full year). Explicitly label data year (e.g., "2025年营收"). Reject data >2 years old.
- **有数据说数据，没数据说逻辑，没逻辑说假设** - Clearly label all inferences
- **不追求面面俱到，追求关键信号** - Focus on differentiating indicators
- **静态画像 + 动态趋势** - Both current state and trajectory

## Resources

### references/framework.md

Complete framework documentation including:
- Detailed explanation of all 8 dimensions with 3 indicators each
- Cross-validation signals and warning patterns
- Quick screening vs. deep dive guidance
- Information source priorities

Load this reference when executing any company analysis to ensure comprehensive coverage.

---

*Based on Company DNA Extractor v1.1 — 让每一次供应商评审都有迹可循*
