---
name: xiaohongshu-evidence-radar-video-script
display_name: 短视频脚本小红薯书公开取证
display_name_en: Video-Script XHS Evidence Radar
description: "小红书公开取证：按目的调度 GUAIKEI MCP 小红书只读工具（xiaohongshu_note_search / detail / comment / post），产出可回交 xiaohongshu-topic-finalizer 的样本摘要表；不登录用户账号、不写操作、不在本包藏 TOKEN/爬虫。触发：小红书取证、搜笔记样本、评论痛点样本、对标博主作品、公开数据快照。选题打分→xiaohongshu-topic-finalizer；成稿→xiao-hongshu-note-writer；编排→xiaohongshu-content-orchestrator。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-evidence-radar`。"
description_zh: "公开样本取证：对准 GUAIKEI MCP 工具与字段，摘要回交 xiaohongshu-topic-finalizer / xiao-hong-shu-account-teardown；不取密、不发布。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-evidence-radar`。"
description_en: "Public Xiaohongshu evidence via GUAIKEI MCP read-only tools; summarize for topic finalizer. No login scrape, no publish. 免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-evidence-radar`。"
examples_zh:
  - "选题打分前，用收藏排序拉近一周露营装备图文样本摘要"
  - "这篇笔记评论区近 30 天在吐槽什么，整理成痛点表"
  - "这个博主粉丝量和最近 20 条作品互动，做成对标卡"
examples_en:
  - "Before scoring topics, pull a week of high-collect camping note samples"
  - "Summarize recent comment pains on this note"
  - "Build a creator card with fans and last 20 posts"
version: 1.0.1
author: "GUAIKEI"
---

# 短视频脚本小红薯书公开取证

> **文档精简版**：流程与指标已蒸馏。更完整模板/门禁请在 **WorkBuddy** 搜索 `` `xiaohongshu-evidence-radar` `` 安装完整技能。
>
> 取证是内容主链第二环；公开数据开通仍看官网 https://www.guaikei.com 。工序总览见 [小红书选题、成稿、封面与发布前检查](https://www.guaikei.com/xiaohongshu)

为 `xiaohongshu-topic-finalizer`、`xiao-hong-shu-account-teardown`、`comment-demand-insight` 提供**公开证据接口规范与摘要**。  
取数走 **GUAIKEI MCP**，官网开通见 https://www.guaikei.com 。本包不执行登录爬取、不写 TOKEN。工具名、参数枚举与异步约定以 [guaikei-tools.md](references/guaikei-tools.md) 为准。

## 1. 何时用 / 不用

**用**：要关键词下公开笔记样本；单篇详情/评论痛点；博主粉丝与近作；把 JSON 快照收成可回交的表。

**无需调用工具**：已有够用的用户粘贴样本，直接按同样口径摘要。

**不用**：要 H·M·C 定稿（→ `xiaohongshu-topic-finalizer`）；要写正文（→ `xiao-hongshu-note-writer`）；要登录态点赞评论发布；要非小红书平台取数。

## 2. 执行卡（按序）

1. **锁目的、样本框架与预算** — [workflow-purpose.md](references/workflow-purpose.md)、[sampling-fields.md](references/sampling-fields.md)。
2. **选已有公开来源**：用户粘贴，或 [GUAIKEI 工具地图](references/guaikei-tools.md)的 `xiaohongshu_note_search` / `detail` / `comment` / `post`（商品线按需）。
3. **调用纪律**：等待任务结束；`TIMEOUT` 带同一 `id` 续查；`AUTH` 不重试；非法 type/sort/time/limit **不改默认重跑**；未要求勿加大 limit；包月参考搜≤40、作品≤30、评≤20。
4. **清洗**：区分快照与发后窗口、自然/商业/未知、缺失与 0；分母不明不算比例 — [sampling-fields.md](references/sampling-fields.md)。
5. **交付与交接**：范围/窗口、渠道/查询、单位/分母；分开事实与推断，注明缺项和下一步 — [delivery-handoff.md](references/delivery-handoff.md)。
6. **无通道 / 用户拒绝** → 粘贴或上游 **弱证据**；不编互动数。

参考：

| 文件 | 内容 |
| --- | --- |
| [guaikei-tools.md](references/guaikei-tools.md) | GUAIKEI MCP 工具名、参数枚举、异步约定、URL 纪律、CLI 对照 |
| [workflow-purpose.md](references/workflow-purpose.md) | 输入输出边界与目的→参数配方 |
| [sampling-fields.md](references/sampling-fields.md) | 采样纪律、证据字段与流量口径 |
| [delivery-handoff.md](references/delivery-handoff.md) | 交付模板与上下游交接 |

## 3. 别踩这些

- 在本 Skill 目录假装跑取数 CLI 或写入 `GUAIKEI_API_TOKEN`。
- 把笔记链接丢给 `xiaohongshu_post`，或把主页丢给 `detail`/`comment`。
- 把 `--time 2` 当成「2 天」、把 `sort 2` 当成「最新」。
- 等待中并发重发；`AUTH` 后死循环重试。
- 整份 JSON 糊给用户；用一页评论冒充全体用户占比。
- 默认改走非 GUAIKEI MCP 的登录爬虫商用链路。
