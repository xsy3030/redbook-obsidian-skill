# /redbook skill 使用说明

小红书收藏 → Obsidian → Claude Code 查询分析

---

## 一、先搞清楚这 3 个东西的关系

```
小红书 App               Obsidian                  Claude Code
    │                        │                        │
 收藏笔记  ──同步──→   📁 小红书收藏/     ──读取──→  /redbook
    │                 RedNote/Bookmarks/              搜索/统计/分析
  (rednote2obsidian       │
   插件自动同步)          Markdown 文件
```

- **小红书**：你在 App 里点收藏
- **Obsidian**：rednote2obsidian 插件自动把收藏同步成 Markdown 文件
- **Claude Code**：`/redbook` skill 读取这些文件，让你搜索和分析

---

## 二、准备工作

### 2.1 确保收藏已同步到 Obsidian

打开 Obsidian，确认 `小红书收藏/RedNote/Bookmarks/` 目录下有 `.md` 文件。

如果没有，检查 rednote2obsidian 插件是否已配置好同步。

### 2.2 确保在正确的目录启动 Claude Code

`/redbook` skill 定义在 `D:\claude` 项目下。**必须在这个目录启动 Claude Code** 才能使用：

```bash
# 在终端中进入项目目录
cd D:\claude

# 启动 Claude Code
claude
```

启动后，可用 skill 列表里会出现 `redbook`。

### 2.3 检查 skill 是否加载成功

在 Claude Code 中输入：

```
/redbook
```

如果显示帮助信息（子命令列表），说明加载成功。

---

## 三、命令详解

### `/redbook` — 显示帮助

不接任何参数时，显示所有子命令列表。

### `/redbook stats` — 统计

显示全部收藏的各项统计：

```
/redbook stats
```

输出示例：
```
📊 收藏统计
━━━━━━━━━━━━━━━━━━━
总收藏数：10 条

标签 Top 5：
  自媒体         3 条
  博主           2 条
  AI/AI工具      2 条
  一人食         1 条
  内容创作       1 条

作者 Top 5：
  馒头片快点好不好    1 条
  Alisa Wang          1 条
  ...

时间趋势：
  2025-08  1 条
  2026-02  2 条
  2026-05  2 条
```

### `/redbook search <关键词>` — 搜索

全文搜索标题、描述文字、作者、标签：

```
/redbook search 一人食
/redbook search claude
/redbook search Obsidian
/redbook search 自媒体
```

输出示例：
```
找到 2 条与"一人食"相关的收藏：

1. 和自己约定的一万顿饭合集2号 — @馒头片快点好不好
   标签：一人食、治愈系做饭
   收藏于：2026-05-26

2. 花了一个月，我用AI搭了个「一人内容公司」 — @叁斤
   标签：AI工具、内容运营
   收藏于：2026-05-26

要展开看全文吗？
```

### `/redbook recent [数量]` — 最近收藏

显示最近同步的 N 条收藏，默认 5 条，最多 20 条：

```
/redbook recent         → 最近 5 条
/redbook recent 3       → 最近 3 条
/redbook recent 10      → 最近 10 条
```

### `/redbook random` — 随机一条

随机捞一条收藏，适合随便翻翻找灵感：

```
/redbook random
```

看完后可以继续输入 `y` 再随机一条。

### `/redbook analyze <主题>` — 专题分析

对某一主题进行深度分析，会读取所有相关收藏并总结观点：

```
/redbook analyze 一人食
/redbook analyze 自媒体运营
/redbook analyze AI工具
```

输出示例（一人食分析）：
```
🔍 "一人食"主题分析
━━━━━━━━━━━━━━━━━━━
涉及 2 条收藏：

1. 和自己约定的一万顿饭合集2号 — @馒头片快点好不好
   → 一人食的摆盘美学，做饭的幸福感
   标签：一人食、治愈系做饭

2. 花了一个月，我用AI搭了个「一人内容公司」 — @叁斤
   → 虽非直接讲一人食，但内容围绕一个人如何高效运作

补充观点：你的收藏中"一人食"和"治愈/低能量"高度相关，
与你的账号定位方向一致。
```

### `/redbook list [标签]` — 列出收藏

```
/redbook list           → 列出所有收藏
/redbook list 自媒体    → 只列出带"自媒体"标签的
```

---

## 四、对话模式

不用记命令也行，直接像这样问 Claude：

> "帮我看看我收藏里有哪些关于 Obsidian 的内容"
> "我的小红书收藏里，关于做饭的笔记多不多？"
> "最近收藏了什么新东西？"
> "随机给我推荐一条收藏"
> "我收藏的作者里，谁出现次数最多？"

Claude 会自动走 `/redbook` 的逻辑来处理。

---

## 五、命令速查卡

| 你想做什么 | 输入 |
|-----------|------|
| 看帮助 | `/redbook` |
| 全量统计 | `/redbook stats` |
| 搜索关键词 | `/redbook search 关键词` |
| 最近收藏 | `/redbook recent` |
| 随机一条 | `/redbook random` |
| 专题分析 | `/redbook analyze 主题` |
| 全部列表 | `/redbook list` |
| 按标签筛选 | `/redbook list 标签名` |

---

## 六、常见问题

**Q: `Unknown skill: redbook`**
A: 确保你在 `D:\claude` 目录下启动的 Claude Code。如果已在该目录，可能是 session 启动时 skill 还没创建，退出重新进一次就好了。

**Q: 搜不到内容**
A: 检查 Obsidian vault 里的文件是否已同步。路径应为 `D:\obsidian_xhs\小红书收藏\RedNote\Bookmarks\*.md`。如果文件在别的位置，需要更新 skill 配置。

**Q: 收藏更新了，但查不到**
A: 先确认 rednote2obsidian 插件已同步完成，然后重新搜就可以了。skill 读的是最新的文件。

**Q: 能修改/删除笔记吗？**
A: skill 只能读取，不会修改任何文件。删除需要在 Obsidian 里操作。

**Q: 能用在其他 Claude Code 会话吗？**
A: 只在 `D:\claude` 目录下有效。在其他目录启动的话，认不到这个 skill。
