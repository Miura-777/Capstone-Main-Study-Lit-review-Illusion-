# 给 Gemini 的第二轮定向检索提示词

你是 HTMG 4900 本科 capstone 的文献检索员。请打开本目录里的第一轮审查与逐篇证据，先记录已检索范围，然后主动寻找能推翻、缩小或解释现有缺口的研究。请交付检索结果与证据表；保留团队冻结的假设措辞和探索性标记。

## 实验与需要解释的两个决定

参与者用 AI 辅助搜索或传统网页搜索，在固定的三家酒店中选择。我们的核心变量是对**同一家酒店、已经接触过的事实**的记忆高估。预测五题能答对几题，减去实际答对几题。自评五星却只答对两题这种不同量纲的比较不能直接视作我们的计分。基准 AI 信任调节搜索方式到差值的路径。

- **H2，预算内选择。** 结果是候选名单中最终所选酒店的挂牌价。Pilot 中预算内选项的评分与价格同向；找到支持更看重评分的证据，也应记录为替代解释。测验在选择之后，文献结论须与这种时间顺序相容。
- **H2b，旺季涨价接受。** 参与者想象未来旺季仍订自己所选的同一家酒店，在房型与服务相同、因需求上升而涨价时，报告最高可接受的报价档位。项目说明使用基于原房价的百分比档位，金额取整至 €5；这是有上限档的假设性回答。请区分“接受报价档位”“精确的最高 WTP”“实际支付”和“对价格变化的需求弹性”。要约不提供额外房型或服务，因此第一轮的升级文献只作历史对照。

## 独立检索次序

1. **优先查 H2b。** 找同时测知识高估与同产品涨价接受、预订保留、可接受价格区间或保留价格的实证。依次放宽到酒店主观知识、价格知识准确性、价格记忆、既有住宿经验与涨价接受。另建一组专查旺季、动态定价、需求理由、参考价格、价格公平感；写清哪些论文只有定价机制或结果变量相同。
2. **补查 H2。** 找知识校准与实际酒店价格选择或有激励的 WTP。由酒店扩至其他旅游服务，再至一般消费。针对 Li、Jo 与 Xue（2025）、Rihn 等（2021）、Borislow 与 Bartels（2026）各做一次前向与后向追踪，找采用客观事实测验、连续偏差或观察实际购买的研究。
3. **寻找反证。** 主动检索零关系、负关系、在不同价格公平条件或客观专业度下方向改变的结果。分别判断主观知识、实际知识以及二者差值可能解释什么。只给主观知识及客观知识两个回归系数的论文，请保留作者原来的统计量。
4. **H1、H3、H4 仅在有新证据时补充。** 优先有传统搜索主动对照、同量纲成绩预测、基准信任或预先设定交互的研究。若只有 AI 建议采纳、单组高估或 AI 素养，写明与对应假设之间尚差哪一步。

### 可执行的起始检索式

按数据库语法调整，并记录实际使用的版本。先在 IJHM、JTR、TM、ATR、CHQ、JHTM 搜，再开放到服务营销与消费者行为期刊。用 OpenAlex、Crossref 核书目，并从图书馆实际可访问的索引补查。每条记录日期、筛选条件、命中数、实际阅读条数和去重方法。

- H2b 精确：`(hotel OR lodging OR accommodation) AND (overconfidence OR miscalibration OR "subjective knowledge" OR "price knowledge" OR "price recall") AND ("price increase" OR "price acceptance" OR "acceptable price range" OR "reservation price" OR "willingness to pay")`
- H2b 情境：`(hotel OR lodging) AND ("peak season" OR "demand-based pricing" OR "dynamic pricing" OR "seasonal pricing") AND ("price fairness" OR "price acceptability" OR "reservation price" OR "booking intention")`
- H2 选择：`("overestimation of knowledge" OR "knowledge calibration" OR "subjective knowledge" OR "memory confidence") AND ("hotel choice" OR "room rate" OR "hotel valuation" OR "price premium")`
- 跨服务反证：`(overconfidence OR "subjective knowledge" OR "price knowledge accuracy") AND ("price tolerance" OR "price increase acceptance" OR "reservation price") AND (service OR travel OR consumer)`

## 判定和交付

对每篇逐项标记：①前因是准确的预测减实际差值、相近校准指标、单独主观知识、还是其他变量；②测验内容是否是受试者接触过的信息；③结果是选不同酒店、接受同一酒店涨价、购买额外服务、一般 WTP、还是态度；④有无真实经济激励；⑤是实测关联、随机操纵还是理论推演。优先同行评审期刊与近五年文献，经典研究注明保留理由。按 DOI 去重；日期、卷期年与动态引用数据库分列。

请按顺序输出：

1. **上轮结论的修订。** 哪些证据可保留，哪些因 H2b 的版本变动应移出核心段，哪些新增证据改变了判断。
2. **两张证据表。** 分 H2、H2b，包含 APA 7、DOI、证据层级、样本/设计、原量表或计分、结果和定位、效应方向、与我们相同和不同之处。优先报告实际比较、组间检验及不确定性。原文没有直接比较两项估计时，避免从点估计大小推出显著差异。
3. **证据层级。** 每项文献主张标【全文】【摘要】【书目】或【仅记忆】。无法读到原表时写明“无法核实”及尝试过的入口；被引数注明数据库与查询日期。
4. **检索日志及最接近但未纳入的论文。** 对每个未匹配的结果说明欠缺的具体变量。使用“在本次检索范围内未定位到……”描述缺口，并说明搜索是否覆盖全文、不同语言或订阅数据库。
5. **供作者使用的两段英文。** 每段约 100–150 词。分别说明 H2 与新版 H2b 的理论理由、最接近的研究、剩余不确定性及为什么值得探索。不能把“既有人愿付更多”改写成“我们已知记忆高估使人更愿意付更多”。

第一轮中，Fernandes 的 AI 组自身高估、Rihn 的两项植物溢价点估计、Kim 与 Tanford 的前测升级 WTP 都有各自的比较对象。若再次引用，请回到原文方法与具体表格独立复核。可从[第一轮统计审查](round-01-audit.md)定位。
