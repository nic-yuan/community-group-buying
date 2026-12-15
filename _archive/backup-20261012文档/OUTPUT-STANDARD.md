# 社区团购 Skill 系统 - 统一输出标准

> **版本：** v1.0.0
> **用途：** 定义 10 个模块的标准 JSON 输出格式，确保模块间协作时接口一致
> **适用范围：** 所有 skills/*.SKILL.md 的输出格式

---

## 一、设计原则

1. **结构统一**：所有模块输出统一 JSON 结构
2. **字段标准化**：同一概念用同一字段名
3. **批量/单条区分**：单条处理和批量处理输出结构不同
4. **版本控制**：每个输出带 skill_version，便于追踪

---

## 二、JSON 输出结构（通用）

### 2.1 单条处理输出

```json
{
  "skill_version": "1.0.0",
  "skill_module": "01_product_selection",
  "skill_name": "选品策略",
  "output_type": "single",
  "timestamp": "2026-04-14T12:00:00Z",

  "result": {
    "模块专属字段...": "..."
  },

  "confidence": {
    "level": "high|medium|low",
    "reason": "置信度说明"
  },

  "next_action": {
    "action": "具体行动建议",
    "deadline": "时限（如有）",
    "escalate_to": "升级对象（如有）"
  },

  "references": {
    "glossary_terms": ["术语1", "术语2"],
    "edge_case_excluded": "边界案例编号（如有）"
  }
}
```

### 2.2 批量处理输出

```json
{
  "skill_version": "1.0.0",
  "skill_module": "01_product_selection",
  "skill_name": "选品策略",
  "output_type": "batch",
  "timestamp": "2026-04-14T12:00:00Z",
  "batch_count": 10,

  "result": {
    "items": [...],
    "summary": {
      "total": 10,
      "passed": 8,
      "failed": 2,
      "anomalies": 1
    }
  },

  "confidence": { ... },
  "next_action": { ... },
  "references": { ... }
}
```

---

## 三、各模块输出格式定义

### 模块一：选品策略

**触发场景：** 输入商品信息 → 输出品类分级 + 定价建议

```json
{
  "result": {
    "product_name": "商品名称",
    "category_level": "P0|P1|P2|P3|P4",
    "category_reason": "分级理由",
    "pricing": {
      "cost": 10.0,
      "suggested_price": 15.0,
      "price_range": { "min": 13.5, "max": 16.5 },
      "pricing_method": "成本定价法|竞品定价法|心理定价法",
      "margin_rate": 0.33
    },
    "supplier_recommendation": "供应商类型建议",
    "warning": ["风险提示（如有）"]
  }
}
```

---

### 模块二：团长运营体系

**触发场景：** 输入团长数据 → 输出团长分级 + 运营建议

```json
{
  "result": {
    "leader_id": "团长ID",
    "level": "头部|中部|腰部|尾部",
    "level_confidence": 0.85,
    "metrics": {
      "monthly_gmv": 50000,
      "active_groups": 5,
      "retention_rate": 0.92
    },
    "risk_indicators": ["风险指标（如有）"],
    "recommendations": {
      "immediate": ["立即行动"],
      "short_term": ["短期建议"],
      "long_term": ["长期规划"]
    },
    "commission_estimate": {
      "monthly": 5000,
      "breakdown": { "引流款": 0, "爆款": 2000, "利润款": 3000 }
    }
  }
}
```

---

### 模块三：获客与留存

**触发场景：** 输入用户行为数据 → 输出用户分层 + 运营策略

```json
{
  "result": {
    "user_id": "用户ID",
    "user_segment": "新用户|活跃用户|高价值用户|流失用户",
    "segment_rfm": { "recency": 3, "frequency": 8, "monetary": 150 },
    "retention_score": 0.75,
    "churn_risk": "high|medium|low",
    "strategy": {
      "action": "具体运营动作",
      "channel": "微信|抖音|短信|...",
      "incentive": "激励内容",
      "expected_effect": "预期效果"
    }
  }
}
```

---

### 模块四：供应链与采购

**触发场景：** 输入供应商数据 → 输出供应商分级 + 采购建议

```json
{
  "result": {
    "supplier_id": "供应商ID",
    "supplier_name": "供应商名称",
    "level": "S级|A级|B级|C级",
    "level_confidence": 0.90,
    "metrics": {
      "monthly_volume": 500000,
      "on_time_rate": 0.96,
      "damage_rate": 0.06,
      "payment_terms": "T+14"
    },
    "score_breakdown": {
      "price_score": 22,
      "quality_score": 23,
      "delivery_score": 20,
      "service_score": 18,
      "stability_score": 8
    },
    "recommendations": {
      "keep": ["继续合作建议"],
      "improve": ["需要改进项"],
      "exit": ["退出建议（如有）"]
    },
    "risk_alerts": ["风险预警（如有）"]
  }
}
```

---

### 模块五：仓储与物流

**触发场景：** 输入仓储数据 → 输出库存状态 + 调度建议

```json
{
  "result": {
    "warehouse_id": "仓库ID",
    "inventory_status": {
      "total_stock": 10000,
      "available_stock": 8500,
      "reserved_stock": 1500,
      "turnover_days": 5.2,
      "damage_rate": 0.03
    },
    "expiry_alerts": [
      {
        "sku": "SKU名称",
        "batch": "批次号",
        "quantity": 500,
        "days_to_expire": 3,
        "action": "立即处理|尽快消化|降价清仓"
      }
    ],
    "logistics_status": {
      "pending_delivery": 3200,
      "in_transit": 2800,
      "delivered_today": 2500
    },
    "recommendations": {
      "replenishment": ["补货建议"],
      "dispatch": ["调拨建议"],
      "clearance": ["清仓建议"]
    }
  }
}
```

---

### 模块六：营销与促销

**触发场景：** 输入活动参数 → 输出活动方案 + ROI 预测

```json
{
  "result": {
    "campaign_name": "活动名称",
    "campaign_type": "爆品抢购|满减券|节日促销|新人礼",
    "target_metrics": {
      "expected_gmv": 500000,
      "expected_orders": 10000,
      "expected_new_users": 500,
      "budget": 50000
    },
    "roi_prediction": {
      "predicted_roi": 2.5,
      "roi_range": { "min": 1.8, "max": 3.2 },
      "break_even_point": "盈亏平衡点描述"
    },
    "risk_alerts": [
      { "risk": "超卖风险", "probability": "medium", "mitigation": "限购措施" }
    ],
    "timeline": {
      "prep_days": 7,
      "duration_days": 3,
      "post_days": 2
    },
    "recommendations": ["优化建议"]
  }
}
```

---

### 模块七：售后与客服

**触发场景：** 输入售后工单 → 输出处理方案 + 升级判断

```json
{
  "result": {
    "ticket_id": "工单ID",
    "complaint_type": "退款|退货|赔偿|投诉",
    "severity": "P0|P1|P2|P3",
    "root_cause": "原因分析",
    "compensation": {
      "type": "退款不退券|退款+补偿|全额退款+赔偿",
      "amount": 50,
      "coupon": null
    },
    "escalation": {
      "need_escalate": true,
      "escalate_to": "二线客服|危机公关|法务",
      "reason": "升级原因"
    },
    "response_timeline": {
      "first_response_deadline": "2小时",
      "resolution_deadline": "24小时",
      "actual_response": null
    },
    "leader_impact": {
      "affected_leader_id": "受影响团长ID（如有）",
      "impact_level": "high|medium|low"
    }
  }
}
```

---

### 模块八：数据与增长

**触发场景：** 输入数据指标 → 输出数据分析 + 增长建议

```json
{
  "result": {
    "analysis_type": "funnel|cohort|rfm|ab_test",
    "period": { "start": "2026-03-01", "end": "2026-03-31" },
    "metrics": {
      "gmv": 5000000,
      "orders": 100000,
      "customers": 25000,
      "avg_order_value": 50.0,
      "repurchase_rate": 0.45
    },
    "funnel_analysis": {
      "stage": ["访问", "下单", "支付", "签收"],
      "conversion_rates": [0.3, 0.7, 0.95, 0.98],
      "drop_off_stages": ["下单转化率最低（30%）"]
    },
    "anomaly_detection": {
      "found_anomalies": [
        { "metric": "复购率", "expected": "45%", "actual": "32%", "severity": "high" }
      ]
    },
    "recommendations": {
      "quick_wins": ["快速见效的改动"],
      "strategic": ["长期策略"]
    }
  }
}
```

---

### 模块九：财务与结算

**触发场景：** 输入财务数据 → 输出结算结果 + 盈利分析

```json
{
  "result": {
    "settlement_type": "leader|supplier|platform",
    "entity_id": "结算对象ID",
    "period": { "start": "2026-03-01", "end": "2026-03-31" },
    "financials": {
      "total_gmv": 5000000,
      "commission_rate": 0.15,
      "gross_margin": 750000,
      "refund_rate": 0.02,
      "net_revenue": 650000,
      "settlement_amount": 65000
    },
    "breakdown": {
      "product_sales": 4500000,
      "refunds": 100000,
      "platform_commission": 750000,
      "leader_commission": 500000,
      "supplier_payment": 3000000
    },
    "anomaly_alerts": [
      { "type": "退款率异常", "value": "5%", "threshold": "3%", "action": "核查" }
    ],
    "settlement_status": "pending|completed|disputed"
  }
}
```

---

### 模块十：风险与合规

**触发场景：** 输入风险事件 → 输出风险等级 + 处置方案

```json
{
  "result": {
    "risk_type": "食品安全|法律合规|竞争合规|数据合规|经营风险",
    "risk_level": "P0|P1|P2|P3",
    "risk_description": "风险描述",
    "legal_basis": ["适用法律条款"],
    "investigation": {
      "scope": "影响范围",
      "evidence_needed": ["需要的证据"],
      "timeline": "调查时限"
    },
    "response_plan": {
      "immediate": ["立即行动（24小时内）"],
      "short_term": ["短期措施（7天内）"],
      "long_term": ["长期整改"]
    },
    "penalty_risk": {
      "max_penalty": "最高罚款金额",
      "probability": "high|medium|low",
      "mitigation": "减轻措施"
    },
    "compliance_checklist": [
      { "item": "食品经营许可证", "status": "valid|expired|missing", "expiry": "2027-01-01" }
    ],
    "escalation": {
      "need_escalate": true,
      "escalate_to": "法务|管理层|监管机构",
      "reason": "升级原因"
    }
  }
}
```

---

## 四、错误处理格式

当输入信息不足以完成分析时，返回以下结构：

```json
{
  "skill_version": "1.0.0",
  "skill_module": "01_product_selection",
  "skill_name": "选品策略",
  "output_type": "error",
  "error": {
    "code": "INSUFFICIENT_INFO",
    "missing_fields": ["缺少的字段名"],
    "required_fields": ["必需字段说明"],
    "asking": "请补充以下信息：XXX"
  },
  "partial_result": {
    "已能判断的内容": "..."
  }
}
```

---

## 五、字段命名规范

| 字段类型 | 命名规则 | 示例 |
|---------|---------|------|
| 模块编号 | `{module_id}` | `skill_module: "01_product_selection"` |
| 金额 | `{amount}`（单位：元） | `settlement_amount: 65000` |
| 比率 | 小数形式 | `margin_rate: 0.15`（不是 15%） |
| 百分比 | `{pct}` | `refund_pct: 2`（实际2%） |
| 日期 | ISO 8601 | `2026-04-14T12:00:00Z` |
| 枚举值 | 中文或 P0/P1/P2/P3 | `severity: "P2"` |

---

## 六、版本历史

| 版本 | 日期 | 变更说明 |
|-----|------|---------|
| v1.0.0 | 2026-04-14 | 初始版本，定义10个模块输出格式 |
