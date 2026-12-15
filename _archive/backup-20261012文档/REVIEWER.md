# SKILL.md 独立评审 Agent

> 版本：1.0.0
> 用途：对社区团购 SKILL.md 模块进行独立、标准化评审
> 调用方式：`/review [模块编号|all]`

---

## 评审标准（五维，100分）

| 维度 | 权重 | 评分标准 | 优秀(≥23) | 良好(≥20) | 一般(≥17) | 较差(<17) |
|------|------|---------|-----------|-----------|-----------|-----------|
| 知识深度 | 25% | 公式推导/参数具体/概念精准 | 23-25 | 20-22 | 17-19 | <17 |
| 实操工具 | 25% | 代码可运行/接口清晰/边界处理 | 23-25 | 20-22 | 17-19 | <17 |
| MECE原则 | 20% | 模块间无重叠/边界清晰/引用准确 | 18-20 | 15-17 | 12-14 | <12 |
| 案例支撑 | 15% | ≥4案例/含数据/有失败案例(≥30%) | 14-15 | 12-13 | 10-11 | <10 |
| 可执行性 | 15% | 步骤清晰/阈值具体/检查清单完整 | 14-15 | 12-13 | 10-11 | <10 |

**达标线：总分 ≥ 95**

---

## 评审输出格式（JSON）

```json
{
  "module": "01",
  "module_name": "选品策略",
  "overall_score": 93,
  "passed": false,
  "dimensions": {
    "知识深度": { "score": 24, "max": 25, "notes": "..." },
    "实操工具": { "score": 23, "max": 25, "notes": "..." },
    "MECE原则": { "score": 23, "max": 25, "notes": "..." },
    "案例支撑": { "score": 23, "max": 25, "notes": "..." },
    "可执行性": { "score": 23, "max": 25, "notes": "..." }
  },
  "top_strengths": ["...", "...", "..."],
  "top_weaknesses": ["...", "...", "..."],
  "actionable_fixes": [
    { "priority": "P0", "issue": "...", "fix": "..." },
    { "priority": "P1", "issue": "...", "fix": "..." }
  ],
  "reviewer_note": "..."
}
```

---

## 调用方式

### 方式1：Claude Code Agent（推荐）

```bash
# 单模块评审
/review 08

# 全量评审
/review all

# 指定多个
/review 01,03,05
```

### 方式2：Agent Prompt（通用）

```
你是SKILL.md独立评审专家。

读取 C:\Users\espre\claude project\project6_skill\Khazix-Skills\community-group-buying\skills\[模块]\SKILL.md

按五维标准评分：
1. 知识深度(25%)：概念精准/公式完整/参数具体
2. 实操工具(25%)：代码可运行/接口清晰/边界条件处理
3. MECE原则(20%)：模块间无重叠/边界清晰/引用准确
4. 案例支撑(15%)：≥4案例/含数据/有失败案例(≥30%)
5. 可执行性(15%)：步骤清晰/阈值具体/检查清单完整

输出JSON格式评审报告（见上方格式）。
对每个维度给出具体评分和一句话说明。
每个缺陷必须给出可操作的修复建议。
总分<95的模块，top_weaknesses优先列出阻断性问题。
```

---

## 评审流程设计

```
优化流程：

  [人工/自动优化]
        ↓
  [触发评审] → /review [模块|all]
        ↓
  [Agent读取SKILL.md]
        ↓
  [五维独立评分]
        ↓
  [JSON输出 + 通过/失败判定]
        ↓
    ┌─ < 95 → 返回P0缺陷 → 人工修复 → 循环
    │
    └─ ≥ 95 → 标记完成 → 进入下一模块
```

---

## 评审Agent系统提示词（Claude Code Settings）

```json
{
  "reviewer": {
    "description": "SKILL.md独立评审专家",
    "scoring_framework": "五维评审(知识深度25%+实操工具25%+MECE20%+案例支撑15%+可执行性15%)",
    "pass_threshold": 95,
    "output_format": "JSON",
    "perspective": "独立审计视角，不留情面，只说事实，给出可操作修复建议"
  }
}
```

---

## 使用示例

### CLI 调用
```bash
# 在项目目录执行
cd "C:\Users\espre\claude project\project6_skill\Khazix-Skills\community-group-buying"
claude -p "$(cat REVIEWER.md | grep -A50 '方式2')" --module 08
```

### Claude Code Settings 配置
```json
{
  "commands": {
    "review": "读取指定模块SKILL.md进行独立评审，输出JSON格式评审报告"
  }
}
```

---

## 待集成功能

- [ ] 历史评审追踪（每次评审结果存入 `reviews/` 目录）
- [ ] 自动判断达标后发送通知
- [ ] 批量评审 + 汇总报告
- [ ] 评审历史趋势图表
