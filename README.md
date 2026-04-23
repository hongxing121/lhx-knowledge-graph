# lhx-knowledge-graph

> Claude Code Skill：为任何一位名人，从零搭建一座可漫游的中文知识图谱网站。

## 已落地的站点

| 人物 | 网址 | 信源 | 节点数 |
|------|------|------|--------|
| 贝佐斯 | [bezos.feima.ai](https://bezos.feima.ai/) | 24 封致股东信 | 64 |
| 马斯克 | [musk.feima.ai](https://musk.feima.ai/) | 3 Master Plan + 11 访谈 + 8 财报 | 78 |
| 黄仁勋 | [huang.feima.ai](https://huang.feima.ai/) | 10 场演讲 + 3 访谈 + 4 财报 + 2 毕业演讲 | 85 |
| 纳瓦尔 | [naval.feima.ai](https://naval.feima.ai/) | Almanack 全书 + 5 访谈 + 推文风暴 | 61 |

## 它能做什么

用**半天到一晚上**的时间，把一位名人的公开素材（股东信 / 演讲 / 访谈 / 著作 / 推文……）蒸馏成一座包含 60-100 个节点的知识图谱网站：

- **一手素材翻译**：精华翻译 + wikilinks 标注
- **核心思想卡片**：15-25 张概念卡，含定义、原话、思想演变
- **工作方法卡片**（可选）：每张附带"你能用上吗？"实操指引
- **公司/产品档案** + **关键人物档案**
- **反向链接面板** + **D3 力导向知识图谱**
- **一键部署**到子域名（Caddy + Let's Encrypt）

## 前置要求

**⚠️ 必须使用 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)**

本 Skill 依赖 Claude Code 的 Agent 系统（并行 subagent）、工具链（Read/Write/Bash/Agent 等）以及其他 Skill（如 `baoyu-url-to-markdown`）。没有 Claude Code 无法自动执行。

## 安装

```bash
# 在 Claude Code 中安装
claude skill install hongxing121/lhx-knowledge-graph
```

或手动复制到 `~/.claude/skills/lhx-knowledge-graph/`。

## 使用

在 Claude Code 中直接说：

- "帮我给芒格做一个知识图谱"
- "把稻盛和夫的著作做成一个网站"
- "我想为乔布斯建一座思想城堡"

Skill 会自动走完 7 个阶段：立项 → 建 vault → 素材收集 → 翻译 → 知识抽取 → 网站构建 → 部署上线。

## 全流程概览

| 阶段 | 关键动作 | 大致耗时 |
|------|----------|----------|
| 0. 立项 | 选人物、信源、子域名 | 5 分钟 |
| 1. Vault | 创建 Obsidian vault | 1 分钟 |
| 2. 素材收集 | 并行 Agent 抓取原文 | 15-30 分钟 |
| 3. 翻译 | 并行 Agent 精华翻译 + wikilinks | 30-60 分钟 |
| 4. 知识抽取 | 概念/产品/人物/方法卡片 | 30-60 分钟 |
| 5. 索引页 | 5 张索引 + 首页 | 10 分钟 |
| 6. 网站构建 | build_site.py 模板 | 10 分钟 |
| 7. 部署 | Caddy + SSL 证书 | 10 分钟 |

## 目录结构

```
├── SKILL.md                    # 主指令文件（Claude Code 读这个）
├── references/                 # 参考文档
│   ├── agent-prompts.md        # Agent 标准提示词模板
│   ├── card-templates.md       # 概念/产品/人物/方法卡片模板
│   ├── source-collection-strategies.md  # 素材抓取策略
│   ├── translation-guidelines.md        # 翻译规范
│   ├── deployment-checklist.md          # 部署清单
│   ├── pitfalls.md             # 避坑指南（必读）
│   └── google-analytics.md     # GA4 配置
├── templates/
│   ├── build_site.py           # 可复用的网站构建脚本
│   ├── caddy-block.txt         # Caddy 配置模板
│   └── deploy.sh               # 部署脚本
└── scripts/
    └── generate_favicon.py     # Favicon 生成器
```

## License

MIT
