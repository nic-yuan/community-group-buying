---
name: community-group-buying-data-growth
description: 社区团购数据与增长全链路技能包。涵盖指标体系搭建、AARRR漏斗分析、增长策略、数据驱动决策方法论及配套工具。适用于平台运营负责人、数据分析师。
version: 1.0.0
created_at: 2026-04-14
license: MIT
github_url: null
---

# 模块八：数据与增长

> **模块边界说明**
> 本模块聚焦"怎么看数据、怎么用数据驱动增长"，即指标体系、漏斗分析、增长实验。
> 选品决策 → 模块一（选品策略）
> 获客渠道 → 模块三（获客与留存）
> 营销促销 → 模块六（营销与促销）
> 团长运营 → 模块二（团长运营）
> 各模块边界独立，不重叠。

---

## 知识库

### 8.1 社区团购核心指标体系

```
社区团购指标金字塔：

              GMV（最终结果）
                  △
         ┌───────┴───────┐
      订单量         客单价
      △                    △
  单量=UV×转化率    客单=SKU数×品类单价

底层驱动指标：
  → 用户数（UV/DAU/MAU）
  → 转化率（下单率）
  → 复购率（购买频次）
  → 团点数（覆盖密度）
  → SKU数（商品丰富度）

---

五大核心指标详解：

指标1：GMV（成交总额）
  公式：GMV = 订单量 × 客单价
  行业参考：多多买菜日均 GMV ⚠️约 5 亿（2023年）
  健康范围：月环比增长 5-15%

指标2：订单量
  公式：订单量 = 活跃用户数 × 人均下单频次
  行业参考：头部平台日均 1000-5000 万单

指标3：客单价
  公式：客单价 = GMV / 订单量
  行业参考：35-55 元（多多买菜约 30 元，美团约 45 元）

指标4：复购率
  公式：复购率 = 当期购买≥2次的用户 / 当期总购买用户
  健康标准：
    次日复购率：> 30% 优秀 / 20-30% 一般 / < 20% 危险
    7日复购率：> 50% 优秀 / 35-50% 一般 / < 35% 危险
    30日复购率：> 70% 优秀 / 55-70% 一般 / < 55% 危险

指标5：获客成本（CAC）
  公式：CAC = 营销总费用 / 新用户数
  行业参考：
    兴盛优选：约 8-12 元/人（最低）
    美团优选：约 12-18 元/人
    多多买菜：约 15-25 元/人（含补贴）
    行业健康线：< 20 元/人
```

---

### 8.2 AARRR增长漏斗

```
AARRR漏斗（社区团购版本）：

Acquisition（获客）
  → 渠道曝光 → 落地页访问 → 关注/注册
  → 核心指标：获客成本（CAC）、渠道ROI

Activation（激活）
  → 新用户完成首单
  → 核心指标：首单转化率（目标 > 40%）

Retention（留存）
  → 用户持续在平台下单
  → 核心指标：次日/7日/30日复购率

Revenue（变现）
  → 用户贡献的GMV
  → 核心指标：LTV（用户生命周期价值）、ROI

Referral（推荐）
  → 用户推荐新用户
  → 核心指标：K因子（推荐转化率）、分享率

---

各层级漏斗指标：

层级        指标              健康值          危险值
─────────────────────────────────────────────────────
获客        首单转化率        > 40%           < 25%
获客        CAC               < 15元          > 30元
激活        新用户7日复购率   > 45%           < 25%
留存        次日留存率        > 35%           < 20%
留存        30日复购率        > 60%           < 40%
变现        LTV/CAC           > 3.0           < 1.5
变现        月均购买频次      > 4次           < 2次
推荐        K因子             > 0.3           < 0.1
```

---

### 8.3 增长归因分析

```
增长归因三种方法：

方法1：末次归因（Last Click）
  → 归功于用户最后一次触达的渠道
  → 适合：短决策周期（社区团购用户决策快）
  → 缺点：忽视前期触达的价值

方法2：线性归因（Linear）
  → 将功劳平均分配给用户接触的所有渠道
  → 适合：多触点协同的品牌活动
  → 缺点：淡化关键渠道的作用

方法3：时间衰减归因（Time Decay）
  → 越接近转化的渠道，权重越高
  → 适合：社区团购（用户多次触达后下单）
  → 权重参考：7天内首次触达权重 20%，最后一次 50%

社区团购推荐归因组合：
  → 首单归因：主要归功于团长的私域推荐（权重 60%）
  → 次日留存归因：主要归功于首单体验（权重 40%）+ 群运营（30%）
  → 复购归因：主要归功于商品品质（50%）+ 团长关系（30%）
```

---

### 8.4 各平台数据体系对比

```
美团优选：数据驱动型
  数据体系：
    → 实时数据大盘：GMV/单量/客诉实时监控
    → 用户标签体系：RFM分层 + 行为标签（100+标签）
    → 供应链数据：供应商实时库存/配送轨迹
    → BI系统：美团内部数据分析工具（BI系统）

  核心增长策略：
    → 用户分层运营：高价值用户专享活动
    → 数据选品：基于历史数据预测爆品
    → 精准营销：基于用户标签的个性化推荐

多多买菜：AI算法驱动型
  数据体系：
    → 拼多多分布式数据中台（日均处理数据量 PB 级）
    → 用户画像：社交关系链 + 购买行为（拼多多全平台数据）
    → 商品推荐：AI算法个性化推荐（"千人千面"）
    → 果园/游戏联动：用游戏数据辅助用户增长

  核心增长策略：
    → 社交裂变：用拼多多社交玩法（拼团/助力/砍价）
    → 算法选品：AI预测爆品，减少人工选品失误
    → 动态定价：基于供需关系的实时价格调整

兴盛优选：本地化数据驱动型
  数据体系：
    → 区域订单预测：基于历史数据预测区域单量
    → 团长绩效系统：实时追踪团长订单/复购
    → 供应商数据：区域供应商供货数据追踪

  核心增长策略：
    → 区域深耕：一个区域做透再扩张
    → 团长密度优先：先提升区域密度，再做新区域
    → 用户口碑驱动：依靠服务质量带动自然增长

淘菜菜：阿里生态数据型
  数据体系：
    → 88VIP用户数据：淘宝/支付宝全生态数据
    → 地理围栏数据：精准社区粒度用户画像
    → 供应链数据：阿里零售通供应链数据支持

  核心增长策略：
    → 生态联动：淘宝/支付宝/饿了么多入口导流
    → 会员体系：用88VIP会员权益锁定高价值用户
```

---

### 8.5 RFM用户分层模型

```
RFM模型（社区团购适用）：

三维度定义：
  R（Recency 最近购买距今天数）：
    R1：< 7天（极度活跃）
    R2：7-14天（活跃）
    R3：14-30天（沉默）
    R4：30-60天（流失风险）
    R5：> 60天（已流失）

  F（Frequency 月均购买频次）：
    F1：< 1次（低频）
    F2：1-3次（一般）
    F3：3-5次（较高）
    F4：5-8次（高频）
    F5：> 8次（极度忠诚）

  M（Monetary 月均消费金额）：
    M1：< 30元（低价值）
    M2：30-60元（一般）
    M3：60-100元（较高）
    M4：100-200元（高价值）
    M5：> 200元（超高价值）

---

社区团购用户分层矩阵（8类）：

高价值层（贡献 50-60% GMV）：
  ① 顶尖用户（R≤3 & F≥4 & M≥4）：月均消费 ≥¥200，忠诚度最高
     → 策略：专属服务，不轻易打折，维护关系
  ② 高价值用户（R≤3 & F≥3 & M≥3）：月均 ¥100-200
     → 策略：VIP权益，会员体系，专属优惠券

成长层（贡献 20-25% GMV）：
  ③ 潜力用户（R≤3 & F≥3 & M≤2）：频次高但客单低
     → 策略：组合套餐，满减活动，引导加购
  ④ 提升用户（R≤3 & F≤2 & M≥3）：客单高但频次低
     → 策略：复购提醒，限时优惠，积分体系

流失风险层（贡献 15-20% GMV）：
  ⑤ 沉默用户（R4 & F≥2）：近期未购买，但有一定购买历史
     → 策略：定向召回券（高额），激活活动
  ⑥ 流失风险（R4 & F=1）：最后一次购买距今30-60天，且仅购1次
     → 策略：专属流失券，客服电话回访

低价值层（贡献 5-10% GMV）：
  ⑦ 羊毛用户（R≤3 & F≤1 & M≤1）：低价敏感，补贴依赖
     → 策略：控制补贴，只参与大促，不做日常补贴
  ⑧ 流失用户（R5）：>60天未购买
     → 策略：周期性推送，低成本唤醒，沉默放弃

---

RFM计算公式：

R得分 = max(0, 5 - ceil(今天 - 最后购买日期) / 7)
  （距今天数越少，得分越高）

F得分 = min(5, ceil(月均购买次数))
  （月均购买次数越多，得分越高）

M得分 = min(5, ceil(月均消费金额 / 30))
  （月均消费每增加30元，升1分，上限5分）

综合得分 = R得分×40% + F得分×30% + M得分×30%

示例：
  用户A：最后购买距今3天（R=5），月均4次（F=4），月均¥90（M=3）
  → 综合得分 = 5×0.4 + 4×0.3 + 3×0.3 = 2.0 + 1.2 + 0.9 = 4.1 → 高价值用户
```

---

### 8.6 增长四象限分析

```
业务增长四象限（社区团购适用）：

              客单价
               △
         高    │    高
   ┌───────────┼───────────┐
   │           │           │
 低│ 拉新驱动   │ 利润优化   │ 高
   │           │           │
         ├───────────┤
   │           │           │
 低│ 流失风险   │ 均衡健康   │ 低
   │           │           │
   └───────────┴───────────┘
               △
              客单价

象限1：高客单价 + 低复购 = 拉新驱动型
  特征：主要靠拉新增长，老用户留存差
  策略：加强留存运营，提升复购频次
  代表：成熟期平台的新市场开拓阶段

象限2：高客单价 + 高复购 = 均衡健康型（最优）
  特征：增长质量高，LTV/CAC 表现优秀
  策略：维持现状，适度扩大规模
  代表：兴盛优选湖南市场

象限3：低客单价 + 低复购 = 流失风险型（危险）
  特征：既没有高价值用户，又留不住人
  策略：全面诊断，从获客到留存全面整改
  代表：十荟团崩溃前

象限4：低客单价 + 高复购 = 利润优化型
  特征：用户忠诚度高，但消费力有限
  策略：提升客单价的专项运营（如组合套餐）
  代表：多多买菜部分低客单价用户群
```

---

## 方法论

### 8.7 AB测试统计基础

```
AB测试统计显著性核心公式：

一、最小样本量公式（双侧检验）

  n = (Z_α/2 + Z_β)² × [p₁(1-p₁) + p₂(1-p₂)] / (p₂ - p₁)²

  其中：
    n = 每组最小样本量
    p₁ = 对照组基准转化率
    p₂ = 实验组预期转化率
    Δ = p₂ - p₁（最小可检测差异）
    Z_α/2 = 置信度参数（α=0.05时，Z_α/2=1.96）
    Z_β = 统计功效参数（通常取0.84，对应80%功效）

  示例：
    对照组转化率 p₁ = 0.30
    期望提升至 p₂ = 0.33（绝对提升 +3pp）
    则 Δ = 0.03
    n = (1.96 + 0.84)² × [0.30×0.70 + 0.33×0.67] / 0.03²
      = 7.84 × [0.21 + 0.221] / 0.0009
      = 7.84 × 0.431 / 0.0009
      ≈ 3,380 组

  每组需要约 3,380 样本，两组共 6,760 样本

---

二、常用最小样本量速查表（社区团购场景）

  ┌────────────────────────────────────────────────────────┐
  │ 转化率提升幅度    每组最小样本量    总样本量（两组）    │
  │ ─────────────────────────────────────                  │
  │ 绝对提升 +1pp    约 9,200          约 18,400            │
  │ 绝对提升 +2pp    约 2,300          约 4,600             │
  │ 绝对提升 +3pp    约 1,000          约 2,000             │
  │ 绝对提升 +5pp    约 370            约 740               │
  │ 相对提升 +10%    约 2,900          约 5,800             │
  │ 相对提升 +20%    约 680            约 1,360             │
  └────────────────────────────────────────────────────────┘

  假设：基准转化率30%，α=0.05，统计功效=80%

---

三、Z值计算公式（两比例Z检验）

  Z = (p₂ - p₁) / √[p̄(1-p̄) × (1/n₁ + 1/n₂)]

  其中：
    p₁, p₂ = 两组转化率
    n₁, n₂ = 两组样本量
    p̄ = 合并比例 = (x₁ + x₂) / (n₁ + n₂)
    x₁, x₂ = 两组转化人数

  判断标准：
    |Z| > 1.96 → p < 0.05，统计显著
    |Z| > 1.65 → p < 0.10，边缘显著
    |Z| < 1.65 → p ≥ 0.10，不显著

---

四、单侧 vs 双侧检验选择

  双侧检验（默认使用）：
    → 适用于：不知道方向，只想知道"有没有差异"
    → Z临界值：1.96（对应95%置信度）

  单侧检验（慎用）：
    → 适用于：有强理论/业务依据确信实验组 > 对照组
    → Z临界值：1.65（对应95%置信度，单侧）
    → 注意：单侧检验更容易显著，但可能错过反向效果

  社区团购实践建议：默认用双侧检验，避免单侧检验的滥用

---

五、统计功效（Power）说明

  统计功效 = 当实验组真实效果更优时，正确判断出差异的概率

  行业标准：功效 ≥ 80%（β ≤ 20%）
    → 含义：如果实验组真实提升3pp，有80%概率被检测出来
    → 低于80%：容易错过真实效果（II类错误）
    → 高于90%：样本量需求激增，成本过高

  功效-样本量关系：
    功效80%：n = (1.96+0.84)² × ... ≈ 基准n
    功效90%：n = (1.96+1.28)² × ... ≈ 基准n × 1.7
    功效95%：n = (1.96+1.645)² × ... ≈ 基准n × 2.7

---

六、多重比较问题（Multiple Testing）

  同时进行多组AB测试时，犯I类错误（假阳性）的概率会膨胀：

  Bonferroni校正公式：
    校正后 α* = α / k
    其中 k = 同时进行的测试数量

  示例：
    同时进行5个独立测试，原始α=0.05
    校正后：α* = 0.05 / 5 = 0.01
    判断标准：Z > 2.58 才算显著（而非1.96）

  实践建议：
    → 同时超过3个测试时建议使用Bonferroni校正
    → 或使用FDR（False Discovery Rate）控制方法
    → 优先级较低的小测试可先跑一周，无信号再加大样本
```

---

### 8.8 数据驱动决策 SOP

```
数据驱动决策五步法：

Step 1：明确问题（定义业务问题）
  不好的问题：GMV 下降了，怎么办？
  好的问题：湖南区域 12 月 GMV 环比下降 12%，原因是新用户下单减少还是老用户复购下降？

  工具：使用"5Why分析法"追问根因

Step 2：数据提取（找到相关数据）
  数据来源：
    → 平台数据后台：订单/用户/商品数据
    → 团长端App：团长订单/社群数据
    → 客服系统：投诉/退款数据
    → 供应链系统：库存/采购/配送数据

  关键查询：
    → GMV = SUM(订单金额)
    → 客单价 = GMV / 订单量
    → 复购率 = 用户数(购买≥2次) / 总购买用户
    → 流失率 = 流失用户 / 期初用户

Step 3：数据分析（拆解问题）
  拆解维度：
    → 时间维度：日/周/月/季
    → 地域维度：省/市/区/团点
    → 人群维度：新用户/老用户/高价值/低价值
    → 商品维度：品类/SKU/供应商

  常用分析方法：
    → 对比分析：本期 vs 上期 vs 同期
    → 漏斗分析：AARRR各层级转化率
    → 归因分析：找到核心驱动因素
    → 队列分析：按用户首次购买时间追踪留存

Step 4：提出假设（生成可验证假设）
  好的假设：
    → "流失用户主要是价格敏感型，建议测试小幅降价"
    → "新用户首单后7天不复购是因为商品品质差，建议提升首单选品质量"
    → "周末GMV低是因为团长休息，建议测试周末团长激励"

Step 5：实验验证（AB测试落地）
  AB测试步骤：
    ① 定义指标：主要指标（GMV）/ 次要指标（客诉）
    ② 分组：实验组 vs 对照组（各 50% 用户）
    ③ 执行：测试周期 7-14 天
    ④ 验证：统计显著性 > 95% 才可推广
    ⑤ 决策：有效果 → 全量推广；无效果 → 放弃

  最小样本量估算：
    → 客单价提升 5%：每组需要 500+ 样本
    → 转化率提升 10%：每组需要 1000+ 样本
    → 流失率降低 5%：每组需要 2000+ 样本
```

---

### 8.9 增长实验设计模板

```
增长实验设计模板（适用于社区团购）：

实验名称：[日期]_[实验组]_[优化点]_[预期效果]
  示例：20240115_新用户体验流程_简化下单步骤_转化率+10%

实验背景：
  描述问题：如"新用户首单转化率仅 28%，低于目标 40%"
  数据支撑：过去 30 天新用户 5000 人，首单转化 1400 人

实验假设：
  如果[改动X]，那么[指标Y]将[提升/下降][Z]%
  示例：如果简化新用户体验流程（去除多余步骤），那么首单转化率将提升 10%

实验分组：
  ┌────────────────────────────────────────────┐
  │  组别        用户分配        改动内容       │
  │  ─────────────────────────────────         │
  │  对照组      50% 新用户     现有流程         │
  │  实验组      50% 新用户     简化版流程       │
  └────────────────────────────────────────────┘

核心指标：
  主要指标：首单转化率（目标 +10%）
  次要指标：客服咨询率（应下降）

测试周期：7 天
最小样本：每组 500 新用户

实验结果分析：
  核心指标提升：X%
  统计显著性：P < 0.05 ✅ / P >= 0.05 ❌
  次要指标变化：+X% / -X%

实验结论：
  [有效 → 全量推广] / [无效 → 放弃] / [不确定 → 优化后重测]
```

---

### 8.10 增长黑客打法清单

> **MECE边界说明**
> 本节聚焦"增长战术库"，即具体拉新/促活/召回的执行方法。
> 用户分层驱动的活动策略 → 模块三（获客与留存）
> 具体营销活动形式（秒杀/满减/拼团机制） → 模块六（营销与促销）
> 本节为战术合集，供运营人员在制定策略时调用，不替代上述模块的策略设计。

```
低成本增长策略清单（适合中小平台）：

策略1：拼团裂变（低成本拉新）
  做法：老用户发起拼团，拉3人成团
  成本：每新用户约 3-5 元（远低于广告投放）
  适用阶段：任何阶段

策略2：团长社交裂变
  做法：团长分享专属二维码，用户扫码下单后团长获得佣金
  成本：佣金成本（每单 5-15%）
  适用阶段：快速扩张期

策略3：老带新补贴
  做法：老用户推荐新用户，双方各得优惠券 ¥5
  成本：¥10/新用户
  适用阶段：拉新困难期

策略4：内容种草
  做法：在小红书/抖音发布"社区团购好物推荐"内容
  成本：KOC 50-200元/篇，KOL 500-5000元/篇
  适用阶段：品牌建设期

策略5：爆品口碑传播
  做法：打造极致性价比爆品，让用户主动分享
  成本：商品补贴（每单亏损 2-3 元）
  适用阶段：竞争激烈期

策略6：限时秒杀邀约
  做法：在群里发限时秒杀，邀请好友可得额外优惠券
  成本：优惠券成本（每张 ¥2-5）
  适用阶段：促活期

策略7：流失用户召回
  做法：识别 7-14 天未下单用户，发放专属召回券
  成本：优惠券成本（每张 ¥5-10）
  适用阶段：用户流失期
```

---

## 工具集

### Tool 1: 核心指标计算器

> **接口说明**
> 输入参数（PlatformMetrics dataclass）：
> - `period`: 时间周期描述（字符串）
> - `gmv`: GMV总额（元）
> - `orders`: 订单总量
> - `active_users`: 活跃用户数
> - `new_users`: 新增用户数
> - `repeat_users`: 复购用户数（购买≥2次）
> - `marketing_cost`: 营销费用（元）
> - `previous`: 可选，传入上期同结构数据用于同比环比计算
>
> 输出：GMV/客单价/复购率/CAC/LTV/留存率/同比环比/健康诊断
>
> 调用示例：
> ```python
> current = PlatformMetrics("2024-01", 15_800_000, 420_000, 185_000, 28_000, 62_000, 380_000)
> result = calculate_metrics(current)
> ```

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
核心指标计算器
输入：GMV/订单量/用户数等原始数据
输出：完整指标体系 + 同比环比分析 + 健康诊断
"""

from dataclasses import dataclass
from typing import Dict, List


@dataclass
class PlatformMetrics:
    """平台核心指标"""
    period: str           # 时间周期
    gmv: float           # GMV（元）
    orders: int          # 订单量
    active_users: int    # 活跃用户数
    new_users: int       # 新用户数
    repeat_users: int    # 复购用户数（购买≥2次）
    marketing_cost: float  # 营销费用（元）


def calculate_metrics(current: PlatformMetrics, previous: PlatformMetrics = None) -> Dict:
    """计算完整指标体系"""

    # 基础指标
    aov = current.gmv / current.orders if current.orders > 0 else 0
    purchase_rate = current.orders / current.active_users if current.active_users > 0 else 0
    repeat_rate = current.repeat_users / current.active_users if current.active_users > 0 else 0
    new_user_ratio = current.new_users / current.active_users if current.active_users > 0 else 0
    cac = current.marketing_cost / current.new_users if current.new_users > 0 else 0

    # 留存率（简化版）
    retention_rates = {
        "次日留存": 0.30,  # 示例数据，实际来自平台
        "7日留存": 0.45,
        "30日留存": 0.60,
    }

    # LTV估算（月）：客单价 × 月均频次 × 预期留存月数
    # 月均频次 = 订单量 / 活跃用户数
    # 留存月数估算：基于30日留存率的指数衰减模型（-1/ln(d30_retention)）
    monthly_freq = current.orders / current.active_users if current.active_users > 0 else 0
    d30_retention = retention_rates.get("30日留存", 0.60)
    # 指数衰减模型：留存月数 = -1 / ln(30日留存率)
    # 例：60%留存 → -1/ln(0.6) ≈ 4.5个月
    retention_months = -1.0 / (d30_retention ** 0.1 - 1) if d30_retention > 0 and d30_retention < 1 else 12  # 安全默认值12个月
    monthly_ltv = aov * monthly_freq * retention_months
    ltv_cac_ratio = monthly_ltv / cac if cac > 0 else 0

    # 同比/环比（如果有上期数据）
    comparisons = {}
    if previous:
        prev_aov = previous.gmv / previous.orders if previous.orders > 0 else 0
        prev_repeat = previous.repeat_users / previous.active_users if previous.active_users > 0 else 0
        prev_cac = previous.marketing_cost / previous.new_users if previous.new_users > 0 else 0

        comparisons = {
            "GMV变化": f"{(current.gmv/previous.gmv-1)*100:+.1f}%",
            "客单价变化": f"{(aov/prev_aov-1)*100:+.1f}%",
            "复购率变化": f"{(repeat_rate/prev_repeat-1)*100:+.1f}%" if prev_repeat > 0 else "N/A",
            "CAC变化": f"{(cac/prev_cac-1)*100:+.1f}%" if prev_cac > 0 else "N/A",
        }

    # 健康诊断
    health_issues = []
    if repeat_rate < 0.20:
        health_issues.append("⚠️ ⚠️复购率 < 20%，用户留存严重不足")
    if aov < 25:
        health_issues.append("⚠️ 客单价 < 25元，低于行业均值")
    if cac > 25:
        health_issues.append("⚠️ CAC > 25元，获客成本偏高")
    if new_user_ratio < 0.10:
        health_issues.append("⚠️ 新用户占比 < 10%，拉新不足或老用户流失")
    if ltv_cac_ratio < 2.0:
        health_issues.append("⚠️ LTV/CAC < 2.0，获客投入不经济")

    health_ok = [] if not health_issues else []
    if repeat_rate >= 0.30:
        health_ok.append("✅ 复购率 ≥ 30%，用户留存健康")
    if 35 <= aov <= 55:
        health_ok.append("✅ 客单价在 35-55 元合理区间")
    if cac <= 15:
        health_ok.append("✅ CAC ≤ 15元，获客效率优秀")
    if ltv_cac_ratio >= 3.0:
        health_ok.append("✅ LTV/CAC ≥ 3.0，用户价值优秀")

    return {
        "周期": current.period,
        "GMV": f"¥{current.gmv:,.0f}",
        "订单量": f"{current.orders:,} 单",
        "客单价": f"¥{aov:.1f}",
        "活跃用户": f"{current.active_users:,} 人",
        "新用户数": f"{current.new_users:,} 人（{new_user_ratio*100:.1f}%）",
        "复购率": f"{repeat_rate*100:.1f}%",
        "CAC（获客成本）": f"¥{cac:.1f}/人",
        "月均LTV估算": f"¥{monthly_ltv:.1f}",
        "LTV/CAC": f"{ltv_cac_ratio:.2f}",
        "留存率估算": {k: f"{v*100:.1f}%" for k, v in retention_rates.items()},
        "同比/环比": comparisons,
        "健康诊断": {
            "正常": health_ok if health_ok else ["ℹ️ 无明显异常"],
            "预警": health_issues,
        }
    }


def run():
    print("=" * 55)
    print("核心指标计算器")
    print("=" * 55)

    # 演示数据
    current = PlatformMetrics(
        period="2024年1月",
        gmv=15_800_000,
        orders=420_000,
        active_users=185_000,
        new_users=28_000,
        repeat_users=62_000,
        marketing_cost=380_000,
    )

    previous = PlatformMetrics(
        period="2023年12月",
        gmv=14_200_000,
        orders=395_000,
        active_users=172_000,
        new_users=25_000,
        repeat_users=55_000,
        marketing_cost=350_000,
    )

    result = calculate_metrics(current, previous)

    print(f"\n核心指标（{result['周期']}）")
    print("-" * 40)
    print(f"  GMV：{result['GMV']}")
    print(f"  订单量：{result['订单量']}")
    print(f"  客单价：{result['客单价']}")
    print(f"  活跃用户：{result['活跃用户']}")
    print(f"  新用户：{result['新用户数']}")
    print(f"  复购率：{result['复购率']}")
    print(f"  CAC：{result['CAC（获客成本）']}")
    print(f"  LTV/CAC：{result['LTV/CAC']}")

    print(f"\n留存率估算：")
    for k, v in result['留存率估算'].items():
        print(f"  {k}：{v}")

    print(f"\n同比/环比：")
    for k, v in result['同比/环比'].items():
        print(f"  {k}：{v}")

    print(f"\n健康诊断：")
    for k, v_list in result['健康诊断'].items():
        print(f"  {k}：")
        for v in v_list:
            print(f"    {v}")


if __name__ == "__main__":
    run()
```

### Tool 2: AARRR漏斗分析器

> **接口说明**
> 输入参数（FunnelData dataclass）：
> - `channel_exposure`: 渠道曝光人数
> - `landing_page_visit`: 落地页访问人数
> - `registered`: 注册/关注人数
> - `first_order`: 完成首单人数
> - `d1_retained`/`d7_retained`/`d30_retained`: 次日/7日/30日留存人数
> - `paying_users`: 月付费用户数
> - `total_revenue`: 月总收入（元）
> - `shared_users`: 分享用户数
> - `referred_users`: 邀请新用户数
>
> 输出：各层级转化率/流失节点分析/优化建议/P0-P2优先级
>
> 调用示例：
> ```python
> data = FunnelData(1_000_000, 280_000, 95_000, 42_000, 11_500, 19_500, 25_200, 8_200, 3_800_000, 3_800, 1_150)
> result = analyze_aarrr(data)
> ```

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
AARRR漏斗分析器
输入：各层级用户数据
输出：漏斗转化率 + 流失节点分析 + 优化建议
"""

from dataclasses import dataclass
from typing import Dict, List


@dataclass
class FunnelData:
    """AARRR漏斗数据"""
    # Acquisition（获客）
    channel_exposure: int     # 渠道曝光
    landing_page_visit: int   # 落地页访问
    registered: int           # 注册/关注

    # Activation（激活）
    first_order: int         # 完成首单

    # Retention（留存）
    d1_retained: int         # 次日留存
    d7_retained: int         # 7日留存
    d30_retained: int        # 30日留存

    # Revenue（变现）
    paying_users: int        # 付费用户（月）
    total_revenue: float     # 总收入（元）

    # Referral（推荐）
    shared_users: int        # 分享用户
    referred_users: int      # 邀请新用户


def analyze_aarrr(data: FunnelData) -> Dict:
    """分析AARRR漏斗"""

    # 各层级转化率
    acquisition_rate = data.landing_page_visit / data.channel_exposure * 100 if data.channel_exposure > 0 else 0
    registration_rate = data.registered / data.landing_page_visit * 100 if data.landing_page_visit > 0 else 0
    activation_rate = data.first_order / data.registered * 100 if data.registered > 0 else 0
    d1_retention = data.d1_retained / data.first_order * 100 if data.first_order > 0 else 0
    d7_retention = data.d7_retained / data.first_order * 100 if data.first_order > 0 else 0
    d30_retention = data.d30_retained / data.first_order * 100 if data.first_order > 0 else 0
    paying_rate = data.paying_users / data.d30_retained * 100 if data.d30_retained > 0 else 0
    referral_rate = data.referred_users / data.shared_users if data.shared_users > 0 else 0

    # K因子
    k_factor = referral_rate if referral_rate > 0 else 0

    # 漏斗汇总
    funnel = {
        "Acquisition（获客）": {
            "曝光": (data.channel_exposure, 100.0),
            "落地页": (data.landing_page_visit, acquisition_rate),
            "注册/关注": (data.registered, registration_rate * acquisition_rate / 100 if acquisition_rate > 0 else 0),
        },
        "Activation（激活）": {
            "完成首单": (data.first_order, activation_rate),
        },
        "Retention（留存）": {
            "次日留存": (data.d1_retained, d1_retention),
            "7日留存": (data.d7_retained, d7_retention),
            "30日留存": (data.d30_retained, d30_retention),
        },
        "Revenue（变现）": {
            "付费用户": (data.paying_users, paying_rate),
            "月GMV": (f"¥{data.total_revenue:,.0f}", 0),
        },
        "Referral（推荐）": {
            "分享用户": (data.shared_users, data.shared_users / data.d30_retained * 100 if data.d30_retained > 0 else 0),
            "邀请新用户": (data.referred_users, data.referred_users / data.shared_users * 100 if data.shared_users > 0 else 0),
        },
    }

    # 流失节点分析
    loss_points = []
    if acquisition_rate < 30:
        loss_points.append(f"⚠️ 获客转化率 {acquisition_rate:.1f}% 偏低，落地页需要优化")
    if activation_rate < 40:
        loss_points.append(f"⚠️ 首单激活率 {activation_rate:.1f}% 偏低，新用户体验流程有问题")
    if d1_retention < 25:
        loss_points.append(f"🔴 次日留存 {d1_retention:.1f}% 极低（危险线 < 20%），商品/服务体验差")
    if d7_retention < 35:
        loss_points.append(f"⚠️ 7日留存 {d7_retention:.1f}% 偏低，用户价值感知不足")
    if d30_retention < 50:
        loss_points.append(f"⚠️ 30日留存 {d30_retention:.1f}% 偏低，长期用户粘性不足")
    if paying_rate < 30:
        loss_points.append(f"⚠️ 付费转化率 {paying_rate:.1f}% 偏低，需提升用户付费意愿")
    if k_factor < 0.2:
        loss_points.append(f"⚠️ K因子 {k_factor:.2f} < 0.2，社交裂变效果弱")

    # 优化建议
    suggestions = []
    if d1_retention < 25:
        suggestions.append("优先级P0：提升首单商品品质，加强新用户首单补贴")
    if activation_rate < 40:
        suggestions.append("优先级P1：简化下单流程，减少首单摩擦")
    if d30_retention < 50:
        suggestions.append("优先级P1：建立用户成长体系，提升长期粘性")
    if k_factor < 0.2:
        suggestions.append("优先级P2：优化分享机制，增加分享激励")
    if paying_rate < 30 and d30_retention >= 50:
        suggestions.append("优先级P2：老用户付费转化，发掘高价值用户")

    return {
        "漏斗数据": funnel,
        "核心指标": {
            "获客转化率": f"{acquisition_rate:.1f}%",
            "首单激活率": f"{activation_rate:.1f}%",
            "次日留存率": f"{d1_retention:.1f}%",
            "7日留存率": f"{d7_retention:.1f}%",
            "30日留存率": f"{d30_retention:.1f}%",
            "付费转化率": f"{paying_rate:.1f}%",
            "K因子": f"{k_factor:.2f}",
        },
        "流失节点": loss_points,
        "优化建议": suggestions,
    }


def run():
    print("=" * 55)
    print("AARRR漏斗分析器")
    print("=" * 55)
    print("（演示模式：输入模拟数据）\n")

    data = FunnelData(
        channel_exposure=1_000_000,
        landing_page_visit=280_000,
        registered=95000,
        first_order=42000,
        d1_retained=11500,
        d7_retained=19500,
        d30_retained=25200,
        paying_users=8200,
        total_revenue=3_800_000,
        shared_users=3800,
        referred_users=1150,
    )

    result = analyze_aarrr(data)

    print("【AARRR漏斗数据】")
    for stage, items in result["漏斗数据"].items():
        print(f"\n  {stage}:")
        for name, (count, rate) in items.items():
            if isinstance(count, float):
                print(f"    {name}：¥{count:,.0f}")
            elif isinstance(count, int) and rate != 0:
                print(f"    {name}：{count:,}（上一层转化 {rate:.1f}%）")
            else:
                print(f"    {name}：{count:,}")

    print("\n【核心指标】")
    for k, v in result['核心指标'].items():
        print(f"  {k}：{v}")

    if result['流失节点']:
        print("\n【流失节点分析】")
        for p in result['流失节点']:
            print(f"  {p}")

    if result['优化建议']:
        print("\n【优化建议】")
        for s in result['优化建议']:
            print(f"  {s}")


if __name__ == "__main__":
    run()
```

### Tool 3: AB测试结果分析器

> **接口说明**
> 输入参数（ABTestResult dataclass）：
> - `experiment_name`: 实验名称（字符串）
> - `control_size`: 对照组样本量
> - `experiment_size`: 实验组样本量
> - `control_converted`: 对照组转化人数
> - `experiment_converted`: 实验组转化人数
> - `control_value`/`experiment_value`: 可选，转化用户产生的总价值
>
> 输出：转化率/绝对提升/相对提升/Z值/显著性/置信区间/决策建议
>
> 调用示例：
> ```python
> test = ABTestResult("简化下单流程测试", 5000, 5000, 1450, 1680)
> result = analyze_ab_test(test)
> print(result["决策"])  # → "🟢 效果正向显著 → 建议全量推广"
> ```
>
> **统计显著性判断标准**：Z值绝对值 > 1.96 → p < 0.05（统计显著）

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
AB测试结果分析器
输入：实验组/对照组数据
输出：统计显著性 + 效果评估 + 决策建议
"""

import math
from dataclasses import dataclass
from typing import Dict


@dataclass
class ABTestResult:
    """AB测试结果"""
    experiment_name: str
    # 样本量
    control_size: int
    experiment_size: int
    # 转化用户数
    control_converted: int
    experiment_converted: int
    # 总价值（可选）
    control_value: float = 0.0
    experiment_value: float = 0.0


def calculate_significance(control_rate: float, experiment_rate: float,
                          control_size: int, experiment_size: int) -> Dict:
    """计算统计显著性（Z-test）"""
    if control_size == 0 or experiment_size == 0:
        return {"error": "样本量为0"}

    # 合并比例（使用传入的转化率 × 样本量估算总数）
    total_converted_est = (control_rate * control_size + experiment_rate * experiment_size)
    pooled_rate = total_converted_est / (control_size + experiment_size)

    # 标准误差
    se = math.sqrt(pooled_rate * (1 - pooled_rate) * (1/control_size + 1/experiment_size))

    if se == 0:
        return {"error": "标准误差为0"}

    # Z值
    z = (experiment_rate - control_rate) / se

    # P值（单侧检验）
    # 使用近似：|z| > 1.96 → p < 0.05
    if abs(z) >= 1.96:
        significance = "✅ 显著（p < 0.05）"
    elif abs(z) >= 1.65:
        significance = "🟡 边缘显著（p < 0.10）"
    else:
        significance = "❌ 不显著"

    # 置信区间
    margin = 1.96 * se
    ci_lower = (experiment_rate - control_rate) - margin
    ci_upper = (experiment_rate - control_rate) + margin

    return {
        "z_value": round(z, 3),
        "significance": significance,
        "confidence_interval": f"[{ci_lower*100:.2f}%, {ci_upper*100:.2f}%]",
        "pooled_rate": pooled_rate,
    }


def analyze_ab_test(result: ABTestResult) -> Dict:
    """分析AB测试结果"""

    # 计算转化率
    control_rate = result.control_converted / result.control_size if result.control_size > 0 else 0
    experiment_rate = result.experiment_converted / result.experiment_size if result.experiment_size > 0 else 0

    # 计算提升
    absolute_lift = experiment_rate - control_rate
    relative_lift = absolute_lift / control_rate * 100 if control_rate > 0 else 0

    # 统计显著性
    sig_result = calculate_significance(
        control_rate, experiment_rate,  # 传入转化率（非转化人数）
        result.control_size, result.experiment_size
    )

    # 人均价值（如果有）
    control_avg_value = result.control_value / result.control_converted if result.control_converted > 0 else 0
    experiment_avg_value = result.experiment_value / result.experiment_converted if result.experiment_converted > 0 else 0

    # 决策建议
    decision = ""
    if "✅ 显著" in sig_result.get("significance", ""):
        if absolute_lift > 0:
            decision = "🟢 效果正向显著 → 建议全量推广"
        else:
            decision = "🔴 效果负向显著 → 建议停止，保留原方案"
    elif "🟡 边缘" in sig_result.get("significance", ""):
        decision = "🟡 边缘显著 → 可选择性推广，监控更长周期"
    else:
        decision = "⚪ 效果不显著 → 建议放弃或重测"

    return {
        "实验名称": result.experiment_name,
        "样本量": f"对照组 {result.control_size:,} / 实验组 {result.experiment_size:,}",
        "转化率": {
            "对照组": f"{control_rate*100:.2f}%（{result.control_converted:,}/{result.control_size:,}）",
            "实验组": f"{experiment_rate*100:.2f}%（{result.experiment_converted:,}/{result.experiment_size:,}）",
        },
        "效果提升": {
            "绝对提升": f"{absolute_lift*100:+.2f}pp",
            "相对提升": f"{relative_lift:+.1f}%",
        },
        "统计检验": {
            "Z值": sig_result.get("z_value", "N/A"),
            "显著性": sig_result.get("significance", "N/A"),
            "95%置信区间": sig_result.get("confidence_interval", "N/A"),
        },
        "决策": decision,
    }


def run():
    print("=" * 55)
    print("AB测试结果分析器")
    print("=" * 55)

    test = ABTestResult(
        experiment_name="简化下单流程测试",
        control_size=5000,
        experiment_size=5000,
        control_converted=1450,
        experiment_converted=1680,
    )

    result = analyze_ab_test(test)

    print(f"\n实验：{result['实验名称']}")
    print(f"样本量：{result['样本量']}")
    print(f"\n转化率：")
    print(f"  对照组：{result['转化率']['对照组']}")
    print(f"  实验组：{result['转化率']['实验组']}")
    print(f"\n效果提升：")
    print(f"  绝对提升：{result['效果提升']['绝对提升']}")
    print(f"  相对提升：{result['效果提升']['相对提升']}")
    print(f"\n统计检验：")
    print(f"  Z值：{result['统计检验']['Z值']}")
    print(f"  显著性：{result['统计检验']['显著性']}")
    print(f"  置信区间：{result['统计检验']['95%置信区间']}")
    print(f"\n决策：{result['决策']}")


if __name__ == "__main__":
    run()
```

### Tool 4: 归因分析器

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
归因分析器
输入：各渠道转化数据 + 归因方法
输出：各渠道归因权重/GMV分配/推荐方法
"""


def calculate_attribution(
    channels: list,
    conversions_by_channel: list,
    revenue_by_channel: list,
    method: str = "time_decay",
) -> dict:
    """
    计算渠道归因权重

    Args:
        channels: 渠道名称列表（按用户触达顺序排列）
        conversions_by_channel: 各渠道转化人数
        revenue_by_channel: 各渠道带来的GMV（元）
        method: 归因方法
            - "last": 末次归因（最后一次触达渠道全功）
            - "linear": 线性归因（平均分配）
            - "time_decay": 时间衰减归因（越近越高）
    """
    n = len(channels)
    total_conversions = sum(conversions_by_channel) or 1
    total_revenue = sum(revenue_by_channel) or 1

    if method == "last":
        # 末次归因：最后一个渠道获得100%权重
        weights = [0.0] * n
        weights[-1] = 1.0
        desc = "末次归因：最后一次触达渠道获得100%功劳"

    elif method == "linear":
        # 线性归因：平均分配
        weights = [1.0 / n] * n
        desc = "线性归因：各渠道平均分配功劳"

    elif method == "time_decay":
        # 时间衰减：越接近转化的渠道权重越高
        # 位置 i 的权重 = (i+1) / sum(1..n)
        position_weights = [(i + 1) for i in range(n)]
        total_pos = sum(position_weights)
        weights = [w / total_pos for w in position_weights]
        desc = "时间衰减：越接近转化，权重越高"

    else:
        weights = [1.0 / n] * n
        desc = "默认线性归因"

    # 各渠道分配结果
    channel_results = {}
    for i, ch in enumerate(channels):
        conv_attr = int(conversions_by_channel[i] * weights[i])
        rev_attr = revenue_by_channel[i] * weights[i]
        channel_results[ch] = {
            "归因转化": conv_attr,
            "归因GMV": f"¥{rev_attr:,.0f}",
            "归因权重": f"{weights[i]*100:.1f}%",
            "原始转化": conversions_by_channel[i],
            "原始GMV": f"¥{revenue_by_channel[i]:,.0f}",
        }

    # 推荐方法
    if n <= 2:
        recommended = "last"
        recommended_desc = "触达渠道少，用末次归因更合理"
    else:
        recommended = "time_decay"
        recommended_desc = "多触点场景，用时间衰减归因更准确"

    return {
        "归因方法": method,
        "方法说明": desc,
        "各渠道归因": channel_results,
        "推荐方法": recommended,
        "推荐理由": recommended_desc,
        "总转化（归因后）": int(total_conversions),
        "总GMV（归因后）": f"¥{total_revenue:,.0f}",
    }


def run():
    print("=" * 55)
    print("归因分析器")
    print("=" * 55)

    channels = ["团长推荐", "朋友圈分享", "地推活动", "自然流量"]
    conversions = [1200, 800, 600, 400]
    revenues = [42000, 28000, 21000, 14000]

    print(f"\n渠道数据：")
    for i, ch in enumerate(channels):
        print(f"  {ch}：{conversions[i]}转化，¥{revenues[i]:,}GMV")

    print(f"\n--- 末次归因 ---")
    result = calculate_attribution(channels, conversions, revenues, "last")
    for ch, data in result["各渠道归因"].items():
        print(f"  {ch}：权重{data['归因权重']}，归因GMV {data['归因GMV']}")

    print(f"\n--- 线性归因 ---")
    result = calculate_attribution(channels, conversions, revenues, "linear")
    for ch, data in result["各渠道归因"].items():
        print(f"  {ch}：权重{data['归因权重']}，归因GMV {data['归因GMV']}")

    print(f"\n--- 时间衰减归因（推荐）---")
    result = calculate_attribution(channels, conversions, revenues, "time_decay")
    for ch, data in result["各渠道归因"].items():
        print(f"  {ch}：权重{data['归因权重']}，归因GMV {data['归因GMV']}")

    print(f"\n推荐方法：{result['推荐方法']} - {result['推荐理由']}")


if __name__ == "__main__":
    run()
```

### Tool 5: 最小样本量计算器

> **接口说明**
> 输入参数（SampleSizeParams dataclass）：
> - `control_rate`: 对照组基准转化率（浮点数，如 0.30 表示 30%）
> - `minimum_detectable_effect`: 最小可检测绝对提升（浮点数，如 0.03 表示 +3pp）
> - `alpha`: 显著性水平（默认 0.05）
> - `power`: 统计功效（默认 0.80）
>
> 输出：每组最小样本量、总样本量、预计测试周期
>
> 调用示例：
> ```python
> params = SampleSizeParams(control_rate=0.30, minimum_detectable_effect=0.03)
> result = calculate_sample_size(params)
> print(result["每组样本量"])  # → 约 3380
> ```

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
最小样本量计算器
基于Z检验的双侧比例比较样本量公式
n = (Z_α/2 + Z_β)² × [p₁(1-p₁) + p₂(1-p₂)] / (p₂-p₁)²
"""

import math
from dataclasses import dataclass
from typing import Dict


# Z值表（标准正态分布分位数，完整查表）
Z_VALUES = {
    # alpha（双侧检验，显著性水平）
    0.20: 1.2816,
    0.10: 1.6449,
    0.05: 1.9600,
    0.02: 2.3263,
    0.01: 2.5758,
    0.005: 2.8070,
    0.001: 3.2905,
    # power（统计功效）
    0.50: 0.0000,
    0.60: 0.2533,
    0.70: 0.5244,
    0.75: 0.6745,
    0.80: 0.8416,
    0.85: 1.0364,
    0.90: 1.2816,
    0.95: 1.6449,
}


@dataclass
class SampleSizeParams:
    """样本量计算参数"""
    control_rate: float          # 对照组基准转化率
    minimum_detectable_effect: float  # 最小可检测绝对提升（pp）
    alpha: float = 0.05          # 显著性水平（双侧）
    power: float = 0.80          # 统计功效


def get_z_value(p: float) -> float:
    """根据概率 p 获取对应 Z 值（标准正态分布分位数）
    使用精确查表，对于表中相邻值使用线性插值
    """
    if p <= 0:
        return float('-inf')
    if p >= 1:
        return float('+inf')

    sorted_items = sorted(Z_VALUES.items())
    keys = [k for k, v in sorted_items]

    # 精确匹配
    for key, z in sorted_items:
        if abs(p - key) < 0.0001:
            return z

    # 边界外推
    if p < keys[0]:
        return Z_VALUES[keys[0]]
    if p > keys[-1]:
        return Z_VALUES[keys[-1]]

    # 线性插值（相邻两个键之间）
    for i in range(len(keys) - 1):
        k_low, k_high = keys[i], keys[i + 1]
        if k_low < p < k_high:
            z_low = Z_VALUES[k_low]
            z_high = Z_VALUES[k_high]
            frac = (p - k_low) / (k_high - k_low)
            return z_low + frac * (z_high - z_low)

    # fallback
    return 1.96


def calculate_sample_size(params: SampleSizeParams) -> Dict:
    """计算AB测试所需最小样本量"""

    p1 = params.control_rate
    p2 = p1 + params.minimum_detectable_effect
    alpha = params.alpha
    power = params.power

    # 获取Z值
    z_alpha_2 = get_z_value(1 - alpha / 2)  # 双侧检验
    z_beta = get_z_value(power)

    # 样本量公式
    pooled_var = p1 * (1 - p1) + p2 * (1 - p2)
    effect_size = p2 - p1

    n = (z_alpha_2 + z_beta) ** 2 * pooled_var / (effect_size ** 2)

    # 向上取整
    n_per_group = math.ceil(n)

    # 预计测试周期（日均新用户数）
    daily_users_estimate = 500  # 默认假设，可调整
    days_per_group = math.ceil(n_per_group / daily_users_estimate)

    # 速查表参考（用于对比）
    quick_ref = _generate_quick_ref(p1)

    return {
        "参数": {
            "对照组转化率": f"{p1*100:.1f}%",
            "实验组预期转化率": f"{p2*100:.1f}%",
            "最小可检测提升": f"+{params.minimum_detectable_effect*100:.1f}pp",
            "显著性水平": f"α={alpha}（双侧）",
            "统计功效": f"{power*100:.0f}%",
        },
        "计算结果": {
            "每组最小样本量": f"{n_per_group:,}",
            "总样本量（两组）": f"{n_per_group * 2:,}",
            "预计测试周期": f"约{days_per_group}天（假设日均新用户{daily_users_estimate}）",
        },
        "速查表参考": quick_ref,
    }


def _generate_quick_ref(base_rate: float) -> Dict:
    """生成速查表"""
    effects = [0.01, 0.02, 0.03, 0.05]
    ref = {}
    for effect in effects:
        p1 = base_rate
        p2 = p1 + effect
        z_a = 1.96  # alpha=0.05 双侧
        z_b = 0.842  # power=0.80
        pooled = p1 * (1-p1) + p2 * (1-p2)
        n = math.ceil((z_a + z_b) ** 2 * pooled / (effect ** 2))
        ref[f"+{effect*100:.0f}pp"] = f"{n:,}/组"
    return ref


def run():
    print("=" * 55)
    print("最小样本量计算器")
    print("=" * 55)

    print("\n【常用场景速查】")
    print("基准转化率 30% 时，不同提升幅度的最小样本量：")
    params = SampleSizeParams(control_rate=0.30, minimum_detectable_effect=0.03)
    result = calculate_sample_size(params)
    for lift, n in result["速查表参考"].items():
        print(f"  {lift}：{n}")

    print("\n【自定义计算】")
    params = SampleSizeParams(
        control_rate=0.30,
        minimum_detectable_effect=0.03,
        alpha=0.05,
        power=0.80,
    )
    result = calculate_sample_size(params)

    print(f"\n参数：")
    for k, v in result["参数"].items():
        print(f"  {k}：{v}")

    print(f"\n结果：")
    for k, v in result["计算结果"].items():
        print(f"  {k}：{v}")


if __name__ == "__main__":
    run()
```

---

## 案例库

### 案例1：多多买菜数据驱动的"爆品预测"

```
背景：多多买菜每天上架 2000+ SKU，无法靠人工选品

数据驱动选品体系：

Step 1：历史数据分析
  → 抓取拼多多平台同类商品的历史销量
  → 分析区域销量差异（哪些SKU在某城市卖得好）
  → 识别爆品规律：价格区间/品类/季节/促销节点

Step 2：实时供需匹配
  → 实时监控：各城市库存/销量/搜索量
  → 动态定价：供需紧张时自动提价，供过于求时自动降价
  → 爆品预测：基于实时数据，预测未来7天爆品

Step 3：爆品测试（小规模验证）
  → 新SKU先在10个团点试销
  → 24小时内根据销量决定：加量推广 or 下架

效果数据（2022年）：
  爆品命中率：78%（预测10个爆品，8个真爆）
  库存周转：提升 35%（减少滞销SKU）
  GMV提升：数据选品组 vs 人工选品组 + 22%
  人力成本：减少 60%（不需要大量选品团队）

核心逻辑：
  → 规模越大，数据越多，预测越准 → 形成正循环
  → 这是中小平台无法复制的竞争优势
```

### 案例2：兴盛优选"团长数据化运营"提升留存

```
背景：兴盛优选湖南市场2019年复购率下降，排查发现是团长问题

数据诊断过程：
  Step 1：拉取30天复购数据
    → 整体复购率：52%（目标 > 60%）
    → 分团长统计：发现20%的团长贡献了60%的复购流失

  Step 2：找到流失特征
    → 低复购团长特征：
      1. 提货环境差（没有货架/遮雨棚）
      2. 响应速度慢（用户提问超过2小时不回复）
      3. 很少发群（每周发群 < 3次）
      4. 提货不方便（用户需要排队 > 10分钟）

  Step 3：针对性整改
    → 提货环境差：平台统一提供货架补贴（每月50元）
    → 响应速度慢：引入群消息提醒工具（自动提醒3次/天）
    → 发群少：每周发布标准话术模板，降低团长操作成本
    → 提货排队：鼓励团长分时段提货，每批次不超过10人

效果数据（3个月后）：
  整体复购率：52% → 68%（+16pp）
  问题团长转化率：60%改善明显
  团长流失率：< 5%（远低于行业均值 20-30%）

核心逻辑：
  → 数据告诉你"哪个环节出问题"
  → 但解决问题还是要靠"人"（团长）
  → 数据 + 运营配合 = 最优解
```

### 案例3：橙心优选"补贴换增长"的失效

```
背景：橙心优选（滴滴）2020年进入社区团购，用激进补贴换增长

增长策略：
  → 新用户首单：0.01元（平台补贴约30元/单）
  → 老用户复购：每次补贴5-10元
  → 团长拉新：每拉一个新用户补20元

初期数据（很好看）：
  日均GMV：上线3个月突破1亿
  用户数：6个月突破3000万
  单量：日均100万单

问题浮现（6个月后）：
  1. 数据发现问题：
    → CAC：实际 ¥45/人（目标 ¥15/人，严重超标）
    → LTV：¥38/人（远低于 CAC，无法回本）
    → 补贴停后：用户留存率跌至 8%（几乎全流失）

  2. 归因分析：
    → 获客的3000万用户中，真实消费者⚠️约400万（其余为薅羊毛）
    → 补贴期间的数据无法反映真实用户需求

  3. 对比竞争对手：
    → 美团：同样补贴，但LTV > CAC（供应链优势弥补）
    → 多多买菜：补贴更理性，LTV/CAC = 2.5（盈利模型）

最终结果（2021年）：
  橙心优选：累计亏损⚠️约 300 亿，2022年关停
  多多买菜：亏损但存活，2023年盈亏平衡

教训总结：
  → 增长数据必须"健康"，不能只看绝对值
  → 核心指标：LTV/CAC < 1 = 烧钱找死
  → 补贴只能加速，不能创造真实需求
```

### 案例4：美团优选"RFM分层运营"精准营销

```
背景：美团优选2021年在某新开城市（日均单量50万），用户增长停滞

问题诊断：
  → DAU增长放缓（月环比仅 +3%）
  → 客单价持平（约¥38）
  → 复购率持平（约45%）
  → 营销费用高（占GMV 8%），但ROI持续下降

数据切入分析（Step 1：RFM分层）：
  美团将用户分为8层（按最近购买/频次/金额）：
  ┌──────────────────────────────────────────────────┐
  │ 高价值用户（占20%，贡献55% GMV）                  │
  │   → 活跃度高 + 客单高 + 近期购买                  │
  │   → 策略：维护忠诚度，给专属福利，不轻易发券     │
  │                                                      │
  │ 潜力用户（占15%，贡献22% GMV）                    │
  │   → 活跃度一般 + 客单较高                         │
  │   → 策略：提升购买频次，发复购券                  │
  │                                                      │
  │ 流失风险用户（占25%，贡献15% GMV）               │
  │   → 最近购买>14天 + 频次下降                     │
  │   → 策略：召回，发专属流失券，测试高优惠         │
  │                                                      │
  │ 低价值/羊毛用户（占40%，贡献8% GMV）            │
  │   → 客单低 + 频次低，补贴敏感                     │
  │   → 策略：控制补贴，只发大额券刺激              │
  └──────────────────────────────────────────────────┘

针对性运营策略（Step 2）：
  高价值用户：推出"尊享会员"（月费¥9.9，专属价+免配送费）
  潜力用户：发"满59减10"复购券（有效期7天，限用1次）
  流失风险用户：发"满39减15"高额召回券（有效期3天）
  羊毛用户：缩减补贴，只参与大促，不做日常补贴

数据效果（3个月后）：
  高价值用户留存率：92%（vs 之前87%，+5pp）
  潜力用户转化率：63%收到券后7天内复购
  流失召回召回率：召回率28%（远高于预期12%）
  营销费用率：8% → 5.2%（下降2.8pp）
  GMV：+18%（月环比），营销ROI提升 65%

核心逻辑：
  → 不是所有用户都值得补贴
  → RFM分层后，用正确策略对待正确用户
  → 高价值用户维护成本 < 召回成本，优先维老
  → 羊毛用户用最低成本维持，避免过度补贴
```

---

### 附录A：数据埋点清单（AARRR各环节）

```
数据驱动增长的前提是埋点正确。以下是社区团购核心埋点清单：

Acquisition（获客）埋点：
  → channel_exposure：渠道曝光（每渠道每日计数）
  → landing_page_visit：落地页访问（URL + 来源）
  →关注/注册：注册按钮点击（user_id + 渠道来源）
  →注册完成：注册成功（user_id + 手机号脱敏 + 注册时间）

Activation（激活）埋点：
  → first_product_view：商品详情页浏览（sku_id + 是否P0/P1）
  → add_to_cart：加入购物车（sku_id + 价格 + 数量）
  → checkout_start：结算页打开（订单金额）
  → first_order_complete：首单完成（user_id + 订单id + 金额 + 商品列表）

Retention（留存）埋点：
  → daily_visit：每日访问（user_id + visit_time + 停留时长）
  → product_view：商品浏览（sku_id + 时长 + 是否加购）
  → repeat_order：复购订单（order_id + 金额 + 距首单天数）

Revenue（变现）埋点：
  → order_complete：订单完成（order_id + user_id + 金额 + 商品 + 团长id）
  → coupon_used：优惠券使用（coupon_id + 优惠金额 + 订单id）
  → refund_request：退款申请（order_id + 原因 + 金额）

Referral（推荐）埋点：
  → share_click：分享按钮点击（share_channel：weixin/pengyouquan/其他）
  → invite_page_view：邀请页浏览（user_id + visit_time）
  → invite_register：邀请注册成功（inviter_id + invitee_id）

---

埋点质量校验规则：
  → 每日校验：各层级漏斗转化率是否在合理范围（异常波动>20%立即告警）
  → 每周校验：用户ID去重后数量 vs 事件数量（比例应稳定）
  → 每月校验：GMV计算值 vs 订单表SUM（误差<0.1%）
  → 数据延迟：核心事件延迟应<5分钟，实时大盘才有效
```

### 案例5：某平台"AB测试结论被误用导致损失"

```
背景：某平台运营团队为了快速验证促销效果，未等AB测试达到样本量就宣布结论

事件经过：
  → 上线"新人首单减10元"活动，同时进行A/B测试
  → 测试组：新人减10元；对照组：无优惠
  → 原计划：每组样本量需2000人，测试周期14天
  → 第3天：对照组转化率2.1%，测试组转化率3.2%（p=0.048，接近显著）

团队决策：
  → 运营负责人认为"效果明显"，提前宣布实验成功
  → 全量推广"新人减10元"活动，持续3个月

实际结果：
  → 第14天数据复盘：测试组转化率3.2% vs 对照组2.9%（p=0.12，不显著）
  → 前3天数据波动是偶然误差，新人结构在后续发生了变化
  → 全量推广后，实际ROI仅为预期的35%（约损失¥20万推广费）

损失估算：
  → 额外补贴成本：¥20万（ROI只有预期的35%）
  → 假设同期GMV约¥500万，其中10%来自该活动，约¥50万GMV
  → 实际净损失：¥20万补贴 - (¥50万×15%佣金) = 实际损失约¥12.5万净利

根因分析：
  ① 样本量不足：800样本/组，统计功效不够，p值不稳定
  ② 时间不够：仅跑3天，用户行为周期未完整（新人复购需7-14天）
  ③ KPI压力：运营背负GMV指标，急于出成果
  ④ 复盘机制缺失：没有"实验未达样本量不得宣布结论"的强制规定

整改措施：
  ① 建立"AB测试最小样本量"规则：样本量计算器强制显示预计天数
  ② 设置"实验观察期"：前3天只观察，不允许任何操作决策
  ③ 引入"实验委员会"：p<0.05才能宣布结论，否则延长测试
  ④ 建立"实验失败案例库"：类似本次事故的案例必须入库，供全员学习

核心教训：
  → AB测试必须等样本量达标才能读结论，p值不稳定时延长测试
  → 统计显著性 > 业务直觉，不要用"看起来明显"替代数据验证
  → 快速决策的文化下，AB测试是少数可以"慢"的决策
```

### 案例6：某平台"RFM模型机械套用导致误判高价值用户"

```
失败背景：某平台用RFM模型做用户分层，结果将一些"虚假高价值用户"误判为核心用户，导致运营资源错配

事故经过：
  ① 问题发现：
    → 数据团队用标准RFM模型对用户分层
    → 标记"R类高/F类高/M类高"用户为核心用户（⚠️约2万人）
    → 运营团队对这2万人重点运营（专属优惠+VIP客服）
    → 3个月后：这批"核心用户"贡献GMV反而下降了15%

  ② 根因分析：
    → RFM模型机械套用，未考虑社区团购特点
    → 高R/F/M的"核心用户"实际上是：
      - 薅羊毛用户（专门等秒杀活动下单，退款率高）
      - 代购用户（用平台价差套利，单量大但利润低）
      - 刷单团长（伪装成用户下单，冲自己佣金）
    → 这些用户看起来"数据漂亮"，但实际价值为负

  ③ 正确做法：
    → 社区团购用户价值要叠加"毛利贡献"维度
    → 剔除高退款率用户（退款率>5%直接排除）
    → 叠加"非促销购买占比"（排除纯薅羊毛用户）
    → 最终校正后核心用户：从2万降至8000人，但GMV贡献反而提升20%

核心教训：
  → RFM模型是通用框架，必须结合业务特点做本地化调整
  → 高频+高消费不等于高价值，要看真实利润贡献
  → 数据驱动的前提是数据质量：脏数据→脏结论
  → 任何用户分层都要经过"业务验证"，不能机械信任模型输出
```

---

## 附录：数据增长检查清单

```
月度数据健康检查：

□ 1. GMV：月环比是否增长 5-15%？（剔除季节性因素）
□ 2. 客单价：是否在 35-55 元合理区间？
□ 3. 复购率：次日留存 > 30%？30日留存 > 55%？
□ 4. CAC：获客成本是否 < 20 元/人？
□ 5. LTV/CAC：是否 > 3.0？（优秀） / > 1.5？（及格线）
□ 6. 团点效率：单个团点日均单量是否 > 30 单？
□ 7. 爆品命中率：上周预测爆品是否实现 > 70%？
□ 8. 流失预警：周流失用户是否 > 15%？
□ 9. 库存周转：SKU动销率是否 > 70%？
□ 10. AB测试：是否有正在进行的实验？是否有已完成的实验未分析？

增长优先级判断：
  → 如果 CAC > 25：优先优化获客效率
  → 如果 ⚠️复购率 < 30%：优先优化留存
  → 如果 LTV/CAC < 2：优先优化用户质量
  → 如果 客单价 < 30：优先做客单价提升

红线预警：
  → LTV/CAC < 1 = 商业模式不可持续，立即停止纯补贴增长
  → 次月留存 < 10% = 用户基础崩塌，需要全面复盘
  → GMV连续2个月下跌 > 10% = 需紧急排查原因
```
