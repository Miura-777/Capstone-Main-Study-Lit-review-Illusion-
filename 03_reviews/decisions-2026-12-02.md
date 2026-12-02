# 决策日志同步 · 2026-12-02

从工作区 .duck/decisions.md 同步，供三方协作者对齐。格式：决定内容（决定权归属）。

## 缺口空白获 GPT 独立确认

- GPT 以 6 组 OpenAlex 检索、121 个去重题名初筛加接近文献摘要/正文核对，独立确认无直接检验「留存酒店信息高估 → 所选酒店价格 / 固定费用升级接受」的论文，与 Gemini 报空一致，空白主张达两组独立确认标准。（GPT 建议 + Kimi 同意，作者确认后生效）
- 贡献句口径限定为窄版 to our knowledge 句式（已接触酒店事实的记忆高估 → 酒店价格选择 / 付费升级接受），禁用 no studies have ever 全称句式；Rihn、Grohmann 等跨情境证据不在否定范围内。
- H2 与 H2b 维持探索性冻结措辞 will be associated with，因无直接先行证据支持方向性确认假设。
- 既有酒店升级文献（Denizci Guillet、Kim & Tanford 等）定位不变，作为结果侧情境基础正常引用，缺口只主张认知前因侧。

## GPT 第一轮审查完成与版本错位事故

- GPT 第一轮审查（round-01-audit 与 41 条证据表）质量验收通过，其分歧清单含 3 条实质异议，附和测试通过。
- **事故记录**：Kimi 12-02 上午 commit 70ec8a4 将 H2b 旺季涨价阶梯题写入仓库 README，导师当日改回付费升级后 README 未回改，导致 GPT 基于过期版本撰写 round-2 检索任务。根因是 Kimi 违反当天同步纪律。README 已由 commit 1722956 回改。
- GPT 的 round-2 阶梯题检索 prompt 作废，由 round-02-mini-search-prompt.md 取代。
- 接受 GPT 对 Kimi 的两处修正并降级表述：Rihn 只写线上选择实验支持、拍卖未复现交互；Dowling 享乐情境反转写为作者理论讨论而非该文实验发现。
- 接受 GPT 抓出的 Gemini 报告硬错误：Burson DOI 应为 10.1086/513051、Carlson 为 51 篇 103 个独立样本、Hadar 与 Sood 主效应为 χ² 7.2、Grohmann 正式卷期 2025 57(5)、脚注 #18/#24/#77 错位。
- Li, Jo 与 Xue (2025, IJHM 130, 104273) 经独立验真，登记为 H2 酒店情境桥接候选；宽口径空白作废，窄口径缺口维持。

## 引用纪律与 H2 桥文献阵容锁定

- 采纳作者提出的引用纪律，修订为五条，见 [citation-policy.md](citation-policy.md)，三方 AI 共同遵守（作者定，Kimi 修订）。
- Grohmann et al. (2025) 移出 H2 桥（作者拍板）；延保与旅行保险文献不用于 H2b 机制（作者拍板）；Borislow & Bartels 限用于 H2 估值证据（Kimi 建议，作者确认）。
- Tassiello 与 Tillotson (2020) 保留为 H2 反方向边界，区分逻辑：目的地选择由新奇性驱动，酒店短名单选择由品质不确定性降低驱动。
- 向 Gemini 发两主题小检索（H2 风险感知机制、H3 消费情境信任调节），非全面二轮检索。

## §1 草稿与 Spatharioti 引用更正

- §1 引用名更正为 Spatharioti, Rothschild, Goldstein 与 Hofman（CHI 2025 发表版：Effects of LLM-based Search on Decision Making: Speed, Accuracy, and Overreliance）；规划表中 "Constable et al. (2025)" 系误记。待取 CHI 版全文核对与 arXiv 版差异。
- §1 三拍结构定稿：过程差异 → 记忆变浅实证 → Ward 枢纽引出错觉问题；H1 不在 §1 出现。Fisher 边界措辞为 looking up information online，不标 AI 证据。

## 待办（截至 18:45）

- [ ] 作者审阅 §1 草稿（02_drafts/section-01-ai-vs-traditional-search.md）
- [ ] CHI 2025 版 Spatharioti 全文获取
- [ ] paper-registry 更新（并入 GPT 41 条边界 + 新文献 + 撤留决定）
- [ ] §2 构念段起草（缝合点①：借 Gehlbach 名字的正面论证为全文第一句难句）
- [ ] Gemini 小检索结果回来后走三方核验
