# 学术文献反查方法论 (SOP)

> 学科无关。可独立分发给任何 AI agent 使用。

## 1. 语义拆分（所有场景第一步）

### A. 专有名词提取
从中文里提取所有专名并转英文。学科映射示例：

| 学科 | 专名类型 | 中→英示例 |
|------|---------|----------|
| 地质学 | 盆地/构造单元/油气区 | 塔里木 → Tarim, 塔中 → Tazhong |
| 生物学 | 物种/基因/蛋白质 | 拟南芥 → Arabidopsis, p53 |
| 计算机 | 算法/框架/架构 | 图神经网络 → Graph Neural Network |
| 材料学 | 材料/工艺/表征方法 | 钙钛矿 → Perovskite |

### B. 时间标记提取
将中文时间表达转为英文标准术语：
- 地质年代：寒武纪 → Cambrian, 中奥陶世 → Middle Ordovician
- 历史时期：宋代 → Song Dynasty
- 年份范围：2010–2020 → 2010–2020

### C. 学科概念提取（含多同义表达）
每个核心概念生成 2–4 个英文同义表达。中文综述常用意译而非直译。

示例：
- "台地—陆棚相间" →
  - alternating platform-shelf pattern
  - platform-shelf alternation
  - platforms separated by shelves
  - platform facies transition into shelf

### D. 文献线索
- 作者姓氏 + 年份（注意 online first 可能早于卷期年）
- 期刊名片段（如有）

### E. 稀有锚点标记
名称越小众、组合越罕见，搜索价值越高。这是反查成功最关键的一步。

## 2. 锚点构造与检索式生成

### 排序规则
```
稀有专名组合（如 Tabei+Tazhong+Tangnan+shelves）
  > 专名+概念（如 Tarim Basin + paleokarstification）
    > 概念+时间（如 Ordovician + carbonate platform）
      > 泛化词（如 carbonate reservoir）
```

### 检索式数量
至少生成 5–8 组，覆盖不同锚点组合。每组 3 个以上锚点。

## 3. 检索源与优先级

| 优先级 | 源 | 用途 | 对 agent 友好度 |
|--------|---|------|----------------|
| 1 | 通用搜索（Google/Bing） | 召回候选题名 | 高 |
| 2 | Crossref REST API | 核验题录、DOI | 高（免费公开） |
| 3 | OpenAlex API | 宽召回、摘要 | 高（免费公开） |
| 4 | Semantic Scholar API | 引用网络、相似论文 | 高（免费公开） |
| 5 | 出版社 landing page | 核对摘要正文 | 中 |
| 补充 | Google Scholar | 仅人工或可用时 | 低（对自动化敏感） |

**原则：API 优先于爬虫，出版社优先于 Scholar。**

## 4. 候选验证与打分

每个候选文献过 5 项检查：

| 维度 | 验证内容 |
|------|---------|
| 作者年份 | 是否匹配用户提供的线索 |
| 研究对象 | 地区/物种/材料等是否一致 |
| 时间标记 | 地层/时期/年份是否覆盖 |
| 关键概念 | 核心术语是否出现 |
| 稀有表达 | 是否出现几乎唯一的原文短语 |

4 项以上满足 → 高置信度。
出现稀有原文表达 → 几乎确定。

## 5. 反爬与合规

**应该做：**
- 优先使用公开 API（Crossref/OpenAlex/Semantic Scholar）
- 每个域名 1–3 秒一次请求
- 失败后指数退避：2s → 5s → 10s → 30s
- 缓存已查询的结果
- 设置正常的 User-Agent 请求头
- 优先拿 HTML landing page，不批量下载 PDF

**不应该做：**
- 不要绕过验证码
- 不要用代理池规避封禁
- 不要无视 robots.txt
- 不要高并发下载出版社 PDF
- 不要把 Google Scholar 当 API 用
- 不要访问 Sci-Hub 等盗版站

## 6. 输出格式模板

```
## 候选文献

**最可能：** 作者（年份）. 标题. 期刊, 卷(期), 页码. DOI: xxx

### 匹配证据
1. [证据 1]
2. [证据 2]
...

### 置信度
高（X/5 项匹配 + 稀有表达命中）

### ⚠️ 后加归纳警告
以下内容可能不属于该文献原始内容：
- [内容 1]
- [内容 2]
建议另配 [相关方向] 文献。
```

## 附录 A：成功案例

见 `examples/tarim_xu_2017.md`。
