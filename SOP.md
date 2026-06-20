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

### 3.1 检索源总览

| 优先级 | 源 | 类型 | 用途 | Agent 友好度 |
|--------|---|------|------|-------------|
| 1 | 通用搜索（Google/Bing） | 搜索引擎 | 召回候选题名 + DOI | 高 |
| 2 | Crossref REST API | 元数据 API | 核验题录、DOI、期刊卷页 | 高（免费公开，无 rate limit 硬限制） |
| 3 | OpenAlex API | 知识图谱 API | 宽召回、摘要、引用 | 高（免费公开） |
| 4 | Semantic Scholar API | 学术 API | 引用网络、相似论文、PDF 可用性 | 高（免费公开） |
| 5 | 出版社 landing page | 一手来源 | 核对摘要正文、作者、卷期 | 中（需爬虫） |
| 补充 | Google Scholar | 学术搜索引擎 | 仅人工或可用时 | 低（对自动化极敏感） |

### 3.2 学科出版社清单

**不同学科的论文集中在不同的出版社。** 搜索时直接到对应的出版社网站找，比在搜索引擎里大海捞针高效得多。通用搜索应优先用 `site:` 语法指定出版社域名。

#### 地质学 / 地球科学 / 石油地质

| 出版社 | 域名 | 覆盖内容 |
|--------|------|---------|
| Elsevier / ScienceDirect | `sciencedirect.com` | 综合，Marine and Petroleum Geology、Journal of Petroleum Science and Engineering、Earth-Science Reviews 等 |
| Springer / SpringerLink | `link.springer.com` | 综合，Carbonates and Evaporites、Acta Geologica Sinica 等 |
| Wiley | `onlinelibrary.wiley.com` | Basin Research、Sedimentology、Terra Nova 等 |
| Taylor & Francis | `tandfonline.com` | International Geology Review、Petroleum Science and Technology 等 |
| GeoScienceWorld | `pubs.geoscienceworld.org` | AAPG Bulletin、Geology、Journal of Sedimentary Research、GSA 系列（地质学核心阵地） |
| AAPG Datapages | `archives.datapages.com` | AAPG 全部出版物 + 全球油气田数据 |
| OnePetro | `onepetro.org` | SPE 全部论文 + 石油工程核心（钻井/完井/生产/油藏） |
| MDPI | `mdpi.com` | Energies、Minerals、Water — OA 期刊，快速发表 |
| Frontiers | `frontiersin.org` | Frontiers in Earth Science — OA |
| Nature / Scientific Reports | `nature.com` | Nature Geoscience、Scientific Reports |
| SEPM | `sepm.org` | 沉积地质学专刊 |
| 中国知网 (CNKI) | `cnki.net` | 中文论文，非出版社但为中文文献主入口 |
| EAGE | `earthdoc.org` | 欧洲地学家学会，会议论文 |

#### 生物学 / 医学

| 出版社 | 域名 | 覆盖内容 |
|--------|------|---------|
| Elsevier / ScienceDirect | `sciencedirect.com` | Cell 系列、The Lancet 系列 |
| Springer Nature | `nature.com` / `link.springer.com` | Nature 全系列、BMC 系列 |
| Wiley | `onlinelibrary.wiley.com` | Molecular Ecology、Ecology Letters |
| Oxford University Press | `academic.oup.com` | Bioinformatics、Nucleic Acids Research |
| Cold Spring Harbor | `cshlp.org` | Genes & Development、CSH Protocols |
| PubMed / NCBI | `pubmed.ncbi.nlm.nih.gov` | 生物医学主检索入口（非出版社，但为必查源） |

#### 计算机科学

| 出版社 | 域名 | 覆盖内容 |
|--------|------|---------|
| ACM Digital Library | `dl.acm.org` | 计算机核心会议/期刊 |
| IEEE Xplore | `ieeexplore.ieee.org` | 电子/计算机/信号处理 |
| arXiv | `arxiv.org` | 预印本（CS/AI 首选） |
| NeurIPS / ICML / ICLR | 各自官网 | 顶会论文（不在传统出版社） |
| USENIX | `usenix.org` | 系统/安全 |

#### 材料学

| 出版社 | 域名 | 覆盖内容 |
|--------|------|---------|
| ACS Publications | `pubs.acs.org` | Nano Letters、ACS Nano、Chemistry of Materials |
| RSC Publishing | `pubs.rsc.org` | Journal of Materials Chemistry 系列 |
| Wiley | `onlinelibrary.wiley.com` | Advanced Materials、Advanced Functional Materials |
| Elsevier | `sciencedirect.com` | Materials Science and Engineering 系列 |

### 3.3 按出版社搜索技巧

**不要搜整个互联网。** 用 `site:` 语法直接搜出版社域名，结果精准且不触发反爬：

```text
# 差：大海捞针
"carbonate platform" "paleokarst" "Tarim Basin"

# 好：定向打出版社
site:link.springer.com "carbonate platform" "paleokarst" "Tarim Basin"
site:sciencedirect.com "Tabei" "Tazhong" "carbonate"
site:pubs.geoscienceworld.org "paleokarstification" "Tarim"
site:onlinelibrary.wiley.com "Ordovician" "carbonate" "Tarim Basin"
site:onepetro.org "fault-karst" "Tarim"
```

Claude 应该在 Step 3（构造检索式）之后，对每组检索式自动生成对应的 `site:` 限定版本。

### 3.4 API 端点速查

| API | 端点 | 示例 |
|-----|------|------|
| Crossref | `https://api.crossref.org/works?query.bibliographic=...&query.author=...&rows=10` | 直接 GET，返回 JSON |
| OpenAlex | `https://api.openalex.org/works?search=...&per_page=10` | 直接 GET，返回 JSON |
| Semantic Scholar | `https://api.semanticscholar.org/graph/v1/paper/search?query=...&limit=10` | 直接 GET，返回 JSON |
| Unpaywall | `https://api.unpaywall.org/v2/DOI?email=...` | 查 OA 全文 |

### 3.5 检索策略建议

```
Step 4 执行顺序：
1. 通用搜索 + site:出版社域名（5-8 组检索式 × 2-3 个出版社）
2. Crossref API 核验（拿到的候选题名+作者，查完整题录）
3. OpenAlex API 补充召回（用稀有锚点不带作者再搜一遍）
4. Semantic Scholar 查引用+相似
5. 对高置信度候选，打开出版社 landing page 核对摘要

Google Scholar 只在其他途径全部失败时尝试。
```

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
