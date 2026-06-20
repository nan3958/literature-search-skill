# Few-Shot 案例：塔里木盆地 Xu et al., 2017 文献反查

## 用户输入

> 塔里木盆地 / 塔中—塔北奥陶系碳酸盐岩 Xu et al., 2017。寒武纪—中奥陶世发育广泛碳酸盐台地；中—晚奥陶世构造分异增强，形成台地—陆棚相间格局，塔北、塔中等台地被陆棚分隔；晚奥陶世—海西期海侵、古隆起、断裂和古岩溶叠加改造碳酸盐储层。塔中、富满等超深层碳酸盐岩油气藏与古隆起、断裂—岩溶系统、台地边缘和多期不整合面密切相关。这篇文献大概率是哪一篇？

## Step 1: 语义拆分

### A. 专有名词（中→英）

| 中文 | 英文 |
|------|------|
| 塔里木盆地 | Tarim Basin |
| 塔中 | Tazhong |
| 塔北 | Tabei |
| 富满 | Fuman |
| 塔河 | Tahe |

### B. 时间标记

| 中文 | 英文 |
|------|------|
| 寒武纪 | Cambrian |
| 中奥陶世 | Middle Ordovician |
| 晚奥陶世 | Late Ordovician |
| 海西期 | Hercynian |
| 加里东期 | Caledonian |
| 古生界 | Paleozoic |

### C. 学科概念（含多同义表达）

| 中文 | 英文同义表达 |
|------|------------|
| 碳酸盐台地 | carbonate platform |
| 台地—陆棚相间 | alternating platform-shelf pattern / platform-shelf alternation / platforms separated by shelves |
| 古隆起 | paleouplift / palaeouplift |
| 古岩溶 | paleokarst / palaeokarst / paleokarstification |
| 不整合面 | unconformity surface |
| 断裂—岩溶系统 | fault-karst system / fault-controlled karst |

### D. 文献线索

- 作者：Xu（⚠️ 高频姓！不能单独依赖）
- 年份：2017（⚠️ online first 可能是 2016）

### E. 稀有锚点标记 ⭐

- **"Tabei, Tazhong 台地被陆棚分隔"** ——这不是泛泛常识，极可能是原文翻译
- **Tangnan** 是老地名，很多新论文不用 —— 如果出现 Tangnan，几乎锁定

## Step 2: 稀有锚点排序

```
1. Tabei + Tazhong + Tangnan + shelves               ← 三个专名连用，极高稀有度
2. Tabei + Tazhong + separated by shelves             ← 两个专名 + 罕见表达
3. paleokarstification + Paleozoic + Tarim + Xu       ← 稀有术语 + 专名 + 作者
4. Middle Caledonian + Hercynian + paleouplifts        ← 两个时代的构造运动
5. Cambrian + Middle Ordovician + carbonate + Tazhong ← 时间+概念+专名
```

❌ 不用：`Xu 2017 Tarim Basin` ——太宽，Xu 是高频姓，会被淹没。

## Step 3: 构造检索式（7 组）

```text
# 检索式 1（最强稀有锚点）
"Tabei" "Tazhong" "Tangnan" "separated by shelves"

# 检索式 2（去掉 Tangnan，加作者）
"Tabei" "Tazhong" "platforms" "shelves" "Xu"

# 检索式 3（概念锚点 + 稀有术语）
"paleokarstification" "carbonate rocks" "Paleozoic" "Tarim Basin" "Xu"

# 检索式 4（时间 + 构造事件 + 英文同义表达）
"platform facies" "alternating" "shelf pattern" "Tarim Basin"

# 检索式 5（构造运动 + 古隆起组合）
"Middle Caledonian" "Hercynian" "paleouplifts" "Ordovician"

# 检索式 6（去掉作者，纯语义）
"Cambrian" "Middle Ordovician" "carbonate" "Tazhong" "Tabei"

# 检索式 7（最激进：只用罕见组合）
"Tangnan" "Tabei" "Tazhong" "platform"
```

## Step 4: 多源检索

### 命中情况

**检索式 1 在通用搜索命中：**
→ Springer 页面：*Tectonic evolution and paleokarstification of carbonate rocks in the Paleozoic Tarim Basin*

**Crossref 验证通过：**
→ DOI: `10.1007/s13146-016-0307-4`
→ 作者：Xu, X., Chen, Q., Chu, C., Li, G., Liu, C., & Shi, Z.
→ 期刊：Carbonates and Evaporites, Vol. 32, pp. 487–496 (2017)
→ 在线发表：2016 年 7 月（比卷期年早一年）

**Springer 摘要关键句对照：**

| 用户输入片段 | 原文对应 | 命中 |
|------------|---------|------|
| 寒武纪—中奥陶世发育碳酸盐岩 | "Cambrian–Middle Ordovician" | ✅ |
| 台地—陆棚相间格局 | "platform—shelf alternating pattern" | ✅ |
| 塔北、塔中等台地被陆棚分隔 | "Tabei, Tazhong, and Tangnan platforms were separated by shelves" | ✅ |
| 中加里东—海西期构造运动 | "Middle Caledonian–Hercynian compressional tectonic movement" | ✅ |
| 古隆起、古岩溶 | "paleouplifts, paleokarst" | ✅ |

## Step 5: 5 维度打分

| 维度 | 结果 |
|------|------|
| 作者年份 | ✅ Xu et al., 2017（在线 2016，卷期 2017） |
| 研究对象 | ✅ Tarim Basin |
| 时间标记 | ✅ Cambrian–Middle Ordovician |
| 关键概念 | ✅ paleokarst, paleouplifts, carbonate rocks |
| 稀有表达 | ✅ "Tabei, Tazhong, and Tangnan platforms separated by shelves" |

**得分：5/5，稀有表达命中 → 置信度 高（~0.9）**

## Step 6: 标注后加归纳

用户输入中的最后一句：

> "塔中、富满等超深层碳酸盐岩油气藏与古隆起、断裂—岩溶系统、台地边缘和多期不整合面密切相关"

分析：
- Xu et al. (2017) 的原始重点是古生界碳酸盐岩构造演化与古岩溶化
- 覆盖区域：Tabei、Tazhong、Tahe、Tangnan
- **"富满油田"** 是近年超深层断裂—岩溶型油气藏研究热点
- 判断：这句话用户将后续油气藏认识整合进去了，不全部属于 Xu et al. (2017)

## Step 7: 最终输出

```
最可能文献：
Xu, X., Chen, Q., Chu, C., Li, G., Liu, C., & Shi, Z. (2017).
Tectonic evolution and paleokarstification of carbonate rocks in the
Paleozoic Tarim Basin. Carbonates and Evaporites, 32, 487–496.
DOI: 10.1007/s13146-016-0307-4

匹配证据：
1. 摘要明确出现 Cambrian–Middle Ordovician carbonate rocks
2. 正文讨论 Middle Caledonian–Hercynian tectonic movement, paleouplifts,
   Ordovician paleokarst
3. 文中出现 "Tabei, Tazhong, and Tangnan platforms separated by shelves"，
   与中文"塔北、塔中等台地被陆棚分隔"高度一致
4. 文章主题为 Paleozoic Tarim Basin carbonate rocks 的构造演化与古岩溶化，
   符合用户摘要主体

置信度：高（~0.9）

⚠️ 后加归纳警告：
用户摘要中"富满超深层油气藏"可能来自后续富满/顺北/塔河断裂-岩溶型储层研究，
不宜全部归因于 Xu et al. (2017)。建议另配近年富满/顺北油田文献。
```

## 经验总结

1. **不要从作者年份开始搜。** Xu 是高频姓，Tarim + Ordovician + carbonate 太常见。用"Xu 2017 Tarim Basin"会被淹没在数百篇塔里木论文中。
2. **稀有锚点是关键。** "Tabei, Tazhong, Tangnan platforms separated by shelves"这种三专名 + 罕见短语的组合，在全部文献中几乎唯一。找到它 = 锁定。
3. **中文综述常是意译。** "台地—陆棚相间格局"至少有 3 种英文表达（alternating platform-shelf pattern / platform-shelf alternation / platforms separated by shelves），必须生成多个同义检索式。
4. **注意 online first 年份 ≠ 卷期年份。** 这篇文章 2016 年 7 月在线发表，2017 年入卷。如果只搜 2017 可能遗漏；如果只看 online 年份 2016 又和用户给的"2017"对不上。要理解并解释这个差异。
5. **用户输入常是混合体。** 要区分三类内容：单篇文献原文、后人研究进展、用户自身归纳。不要一股脑全归因于候选文献。
