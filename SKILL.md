---
name: literature-search
description: 文献反查——根据中文摘要片段反查原始英文文献。强制执行语义拆分→稀有锚点→多源验证的标准化流程。
---

# 文献反查 Skill

当用户提供一段中文文献摘要/综述片段，并询问"这篇文献出自哪里/反查原文/找这篇论文"时，你必须严格执行以下流程。

## 必须执行的 7 步

### 1. 语义拆分

把用户输入拆成 5 类信息，**不要直接搜索整段中文**：

| 类别 | 内容 | 示例 |
|------|------|------|
| A. 专有名词 | 地名、区域、材料、物种、化合物、方法名、机构名 | 塔里木盆地 → Tarim Basin |
| B. 时间标记 | 年代、时期、年份范围 | 寒武纪 → Cambrian, 中奥陶世 → Middle Ordovician |
| C. 学科概念 | 核心理论、过程、现象 | 台地—陆棚相间 → alternating platform-shelf pattern |
| D. 文献线索 | 作者、年份、期刊名片段 | Xu et al., 2017（注意 online first 年份可能早于卷期年） |
| E. 稀有锚点 ⭐ | 名字越小众、组合越罕见，搜索价值越高 | "Tabei, Tazhong, Tangnan platforms separated by shelves" |

### 2. 稀有锚点排序

按搜索价值从高到低排列：

```
稀有专名组合 > 专名+概念 > 概念+时间 > 泛化词
```

**规则：** 用最罕见的词先搜，用常见的词做限定。

### 3. 构造 5–8 组英文检索式

每组必须包含 3 个以上锚点。至少构造 5 组不同的检索式。

示例（地质学）：
```
"Tabei" "Tazhong" "Tangnan" "separated by shelves"
"Tarim Basin" "Cambrian" "Middle Ordovician" "carbonate platform" "Xu"
"paleokarstification" "carbonate rocks" "Paleozoic Tarim Basin" "Xu"
"platform facies" "alternating" "shelf pattern" "Tarim Basin"
"Middle Caledonian" "Hercynian" "paleouplifts" "Ordovician"
```

### 4. 多源检索

按优先级依次查询：

1. **通用搜索 + site: 定向出版社**——用 `site:springer.com` / `site:sciencedirect.com` 等语法，直接在目标出版社域名内搜，不做全网大海捞针。出版社清单详见 `SOP.md` 第 3.2 节
2. **Crossref API** ——核验题录、DOI
3. **OpenAlex API** ——宽召回
4. **Semantic Scholar API** ——引用和相似论文
5. **出版社 landing page** ——核对摘要正文

Google Scholar 仅作为可选补充，不依赖它做主检索。

### 5. 候选文献 5 维度打分

| 维度 | 权重 |
|------|------|
| 作者年份是否匹配 | 高 |
| 研究对象/地区是否匹配 | 高 |
| 时间标记是否覆盖 | 高 |
| 关键概念是否出现 | 高 |
| 是否出现稀有原文表达 | 极高 |

### 6. 标注"后加归纳"

检查用户的输入是否混合了：
- 单篇文献内容
- 后人研究进展
- 用户自己的归纳

输出时明确标注哪些内容**可能不属于该文献原始内容**。

### 7. 输出置信度

```
高（>0.8）：5 项全部匹配 + 稀有表达命中
中（0.5–0.8）：4 项匹配
低（<0.5）：3 项以下匹配
```

输出格式：
```
最可能文献：作者（年份）标题. 期刊, 卷, 页码. DOI: xxx
匹配证据：逐条列出
置信度：高/中/低
⚠️ 后加归纳警告：（如有）
```

## 禁止行为

- ❌ 禁止直接搜索整段中文摘要
- ❌ 禁止只用"作者 年份 关键词"作为唯一检索式
- ❌ 禁止在无 DOI / 出版社页面 / Crossref / OpenAlex 验证前直接下结论
- ❌ 禁止把用户后加的综述性归纳全部归因于候选文献
- ❌ 禁止只给题名不给匹配证据

## 失败后重试规则

第一轮没命中**不得直接回答"查不到"**。必须至少尝试以下重构：

1. 换英文同义表达（同个中文概念至少有 3 种英文写法）
2. 去掉作者年份，只保留稀有锚点
3. 用更罕见的专名组合检索
4. 把中文概念反译成可能的英文原文短语
5. 搜索候选文献中的一句高稀有度表达

## 参考

- 详见 `SOP.md` 完整方法论
- 详见 `examples/tarim_xu_2017.md` 成功案例
