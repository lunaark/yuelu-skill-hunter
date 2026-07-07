# yuelu-skill-hunter

> 帮你从 GitHub 淘高质量 AI Skill 的 Skill —— 说一句需求，自动搜索、三层过滤、读 README、出推荐清单。

## 它能干什么

你说一句话，它替你去 GitHub 搜、筛、读、标，最后给你一张干净的推荐清单。

**你不需要**：会搜 GitHub、懂英文、看代码、了解开源协议。

**你只需要**：说一句需求。

## 两种用法

### 场景 A · 你知道自己要什么

> 帮我找个能写分镜的 Skill

它会自动把"分镜"翻译成 storyboard、shot list、video spec 等多组中英文关键词，每组搜一遍，三层过滤后出清单。

### 场景 B · 你不知道自己要什么

> 我平时写公众号、做小红书图文，帮我扫一遍有什么能提效的 Skill

它会根据你的工作场景自己拆方向，每个方向搜一轮，标出"能帮你省掉哪个环节"。

## 三层过滤

1. **数据筛选** — 星数、开源协议、更新时间
2. **读 README** — 判断真实功能（名字一样的 Skill，里子可能完全不同）
3. **标注价值** — "能帮你省掉什么环节"

## 安装

把 `SKILL.md` 放到你的 Claude Code skills 目录：

```
~/.claude/skills/yuelu-skill-hunter/SKILL.md
```

然后跟 Claude 说"帮我找个 XX 的 Skill"就行了。

## 协议

MIT
