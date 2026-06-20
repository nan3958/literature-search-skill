# Literature Search Skill

让 Claude 在文献反查时不再犯蠢。

## 问题

Claude 在文献反查时常见的错误：
- 直接搜整段中文摘要 → 命中率 0
- 只用"作者 年份 关键词" → 结果太宽被淹没
- 不懂"稀有锚点优先" → 用最泛的词搜

## 解决方案

三个文件，强制 Claude 走正确流程：

| 文件 | 作用 |
|------|------|
| `SKILL.md` | 行为约束：7 步流程 + 禁止行为 + 失败重试 |
| `SOP.md` | 方法论文档：可独立分发给任何 AI agent |
| `examples/tarim_xu_2017.md` | Few-shot 模板：一次完整成功反查的记录 |

## 安装

```bash
# 克隆到 Claude Code skills 目录
git clone https://github.com/<username>/literature-search-skill.git \
  ~/.claude/skills/literature-search/
```

零依赖，装完即用。

## 使用方法

在 Claude Code 中直接提问即可触发：

```
塔里木盆地 / 寒武纪—中奥陶世碳酸盐台地 / Xu et al., 2017……
这篇文献大概率是哪一篇？
```

Skill 会自动加载，强制执行 7 步反查流程。

也可显式调用：`/literature-search`

## 核心方法

**不搜整段中文 → 语义拆分为 5 类信息 → 稀有锚点优先 → 构造 5-8 组英文检索式 → 多源交叉验证 → 5 维度打分 → 标注后加归纳 → 输出置信度**

详见 `SOP.md`。

## 许可

MIT
