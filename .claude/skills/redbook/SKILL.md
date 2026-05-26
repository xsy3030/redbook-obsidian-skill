---
name: redbook
description: 小红书收藏分析 — 从 Obsidian vault 读取已同步的小红书收藏笔记，提供搜索、统计、分析和随机浏览功能
argument-hint: [subcommand]
allowed-tools: Read, Grep, Glob, Bash
---

# /redbook — 小红书收藏分析

从 Obsidian vault 读取已同步的小红书收藏笔记，提供搜索、统计、分析和随机浏览功能。

## 数据源路径

```
D:\obsidian_xhs\小红书收藏\RedNote\Bookmarks\*.md
```

每条收藏是一个独立 Markdown 文件，包含 YAML frontmatter：

```yaml
resourceId: 小红书笔记 ID
type: "收藏"
author: 原作者昵称
url: 笔记链接
tags: [标签列表]
postCreatedAt: 发布时间
postUpdatedAt: 更新时间
syncedAt: 同步到 Obsidian 的时间
```

正文包含标题（# 一级标题）、描述文字、文章内 #话题标签（已被 frontmatter tags 覆盖）、图片引用。

## 子命令

### `/redbook search <关键词>`

全文搜索收藏。搜索范围：标题、描述文字、作者、tags、话题标签。

- 返回匹配的笔记列表，含标题、作者、收藏时间、标签
- 如果匹配结果少于 5 条，可询问用户是否要展开阅读全文
- 示例：`/redbook search 一人食`、`/redbook search claude`

### `/redbook recent [数量]`

最近收藏的 N 条笔记。默认 5 条，最多 20 条。

- 按 `syncedAt` 倒序排列
- 返回标题、作者、标签摘要

### `/redbook stats`

全量统计：

- 总收藏数
- 按标签（tags）分布的 Top 10
- 按作者的 Top 10
- 按时间线（按月）的收藏趋势
- 如果有长段时间线，可附带简要分析

### `/redbook random`

随机返回一条收藏。展示：

- 标题、作者、链接
- 标签
- 描述文字摘要
- 询问用户是否要继续随机

### `/redbook analyze <主题>`

专题分析。读取所有笔记后，找出与主题相关的内容，总结：

- 该主题下有哪些不同的观点/角度
- 涉及的作者
- 收藏时间分布
- 综合洞察

示例：`/redbook analyze 一人食`、`/redbook analyze AI工具`

### `/redbook list [标签]`

列出收藏。如果不指定标签，列出所有收藏标题（带编号）。如果指定标签，只列出包含该标签的收藏。

- 示例：`/redbook list` — 列出全部
- 示例：`/redbook list 一人食` — 列出带"一人食"标签的

## 通用规则

- 所有读取使用 bash 的 `cat` / `head` / 或直接 Grep 工具，不要修改任何文件
- 列表类结果格式统一为：`序号. [标题](url) — @作者`
- 对搜索结果和分析结果，如果用户感兴趣，可以主动提供进一步追问的方向
- 当用户说 `/redbook` 不带子命令时，显示帮助信息（即本 prompt 的子命令列表）
- 对话模式下（用户直接问"帮我看看收藏里关于 X 的内容"），同样使用本 skill 的逻辑和路径
