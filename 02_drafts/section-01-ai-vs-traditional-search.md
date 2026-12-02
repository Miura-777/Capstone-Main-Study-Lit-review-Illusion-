# §1 草稿 · AI-Assisted versus Traditional Hotel Search

**状态**：v1 草稿，待作者审阅。约 290 词。对应综述结构第 1 节（core search）。
**本节任务**：交代 AI 搜索与传统搜索的过程差异及其对学习/记忆的影响，为 §2 的构念段开门。H1 不在本节出现（构念尚未定义）。

---

Hotel booking increasingly begins with a search box, but the box has changed. Alongside conventional search engines that return lists of links, travelers can now ask conversational AI tools that synthesize information from many sources into a single, direct answer (Melumad & Yun, 2025). The two modes place different demands on the searcher. Traditional search requires users to discover, compare, and integrate information across sources themselves; LLM-based search performs much of this synthesis on the user's behalf. In randomized experiments on consumer decision tasks, participants using an LLM-based search tool worked faster, issued fewer but more complex queries, and reported a more satisfying experience than those using a traditional search engine, although they were prone to overrely on the tool's output when it contained errors (Spatharioti et al., 2025).

These process differences carry consequences for what remains in memory. Across seven experiments (total N > 10,000), participants who learned a topic from LLM syntheses developed shallower knowledge than those who learned through standard web links, an effect attributed to the reduced need to actively discover and integrate sources (Melumad & Yun, 2025). Consistent with this account, students using an LLM for scientific inquiry reported lower mental effort and produced less developed arguments than those using a conventional search engine, suggesting that the cognitive ease afforded by AI tools comes at the cost of processing depth (Stadler et al., 2024). Learning-mode comparisons similarly show that looking up information online can leave actual retention worse than expected: participants who searched the internet for facts later scored lower on a memory test than those given the same materials directly, yet did not predict worse performance (Fisher et al., 2022).

Critically, search may distort not only what people retain but also what they believe they retain. Even ordinary web search can blur the boundary between internal and external knowledge, leading people to mistake the internet's knowledge for their own and to overestimate what they will know unaided (Ward, 2021). If a link list can produce such misattribution, a fluent, fully synthesized answer may amplify it. Whether these differences—established largely in general knowledge tasks—extend to consequential consumption decisions such as hotel booking, and what they imply for travelers' memory judgments, remains untested.

---

## 引用角色与边界

| 引用 | 角色 | 边界（已核对） |
| --- | --- | --- |
| Melumad & Yun (2025, PNAS Nexus) | 对比框架 + 学习变浅实证 | N 口径写 seven experiments, total N > 10,000（摘要 10,462 / 正文 10,426 不一致，规避具体数字）【全文】 |
| Spatharioti, Rothschild, Goldstein & Hofman (2025, CHI) | 消费决策情境中 LLM vs 传统搜索的直接行为对比 | 只写实际发现（更快、更少但更复杂查询、更满意、LLM 出错时过度依赖）；未测记忆【全文】 |
| Stadler et al. (2024, CHB) | 机制：认知轻松 → 加工深度下降 | 未测记忆差值【摘要级】 |
| Fisher et al. (2022, Memory) | 预测与实际分离的测量先例 | 对比是"自己搜 vs 直接给材料"，不是 AI vs 传统搜索；措辞限 looking up information online【全文】 |
| Ward (2021, PNAS) | 枢纽：传统搜索也引发知识误归因 → H1 问的是放大而非有无 | 传统搜索本身也可能高估，组间差异由我们检验【全文】 |

## 刻意没写

- H1 不在本节（构念未定义，留给 §2 落）。
- 无因果越界：cond 是随机化，可用因果动词；其余一律关联措辞。
- Vaccaro et al. (2024) 未用（300 词预算内可省，必要时作背景一句）。

## 版本与引用

【全文】已核对 Spatharioti 的 CHI 2025 正式版，作者同意仅用于开场。Constable 等是另一篇研究，考察答案形式、题型、信任和记忆表现。检索时两篇各自登记。[正式版](https://doi.org/10.1145/3706598.3714082) · [Constable](https://doi.org/10.1016/j.tele.2025.102311) · [Reference 必读](../03_reviews/reference-guide.md)
