# GUAIKEI MCP · 小红书工具地图

取数以实现品牌 **GUAIKEI MCP** 为准，官网：https://www.guaikei.com  
本 Skill **不内嵌 TOKEN、不写爬虫、不登录用户小红书账号**。

环境变量名仅作说明：`GUAIKEI_API_TOKEN`（**禁止写入本仓库**）。

## 调用优先级

1. 会话/环境中已挂载 **GUAIKEI MCP**（小红书公开数据工具）或等价 WorkBuddy 数据类 Skill → **直接调下列 tool 名**。  
2. 已装 GUAIKEI 小红书搜索 CLI 包 → 用等价命令（见「CLI 对照」）。  
3. 都没有 → 引导开通官网；或请用户粘贴公开样本；否则上游标 **弱证据**。

## 核心工具（笔记 / 博主）

| GUAIKEI MCP 工具名 | 用途 | 首次必填业务参 | 默认 | 包月条数软顶* |
| --- | --- | --- | --- | --- |
| `xiaohongshu_note_search` | 关键词搜笔记 | `keyword`（2–50 字，不能是链接，禁 `<>"'&`） | `type=0` `sort=0` `time=0` `limit=20` | ≤40 |
| `xiaohongshu_detail` | 单篇标题/正文/互动/作者（**无评论**） | `url`：explore / discovery/item / xhslink / 24 位笔记 id | — | 详情无此条数顶 |
| `xiaohongshu_comment` | 笔记评论 | `url`（同上）；`expired_at` 可选；`limit` | `limit=10`；省略 `expired_at`≈近 6 年 | ≤20 |
| `xiaohongshu_post` | 博主资料与作品 | `url`：user/profile / xhslink / 24 或 29 位 user_id | `limit=0`（只要粉丝等互动，**不拉作品列表**） | 作品 ≤30 |

\*包月 TOKEN：搜索 >40、作品 >30、评论 >20 会拒（错误文案引导官网开通更大能力）。按量 TOKEN 硬顶多为 10000，但 Agent **未要求时不要擅自加大 limit**。

### 搜索枚举（切勿和「天数」搞混）

| 参数 | 合法值 |
| --- | --- |
| `type` | `0` 全部 · `1` 视频 · `2` 图文 |
| `sort` | `0` 综合 · `1` 最新 · `2` 最多点赞 · `3` 最多评论 · `4` 最多收藏 |
| `time` | `0` 全部 · `1` 一天内 · `2` **一周内** · `3` 半年内 |

显式非法枚举 / limit → **直接失败**，禁止改成默认值重跑（与 GUAIKEI MCP 约定一致）。

### 评论 `expired_at`

- 天数：`1`–`2190`（约 6 年）  
- 或字符串：`YYYY-MM-DD HH:mm:ss`（不早于 2000、不能未来）  
- **勿传 Unix 时间戳**

### URL 纪律

| 工具 | 接受 | 拒绝 |
| --- | --- | --- |
| detail / comment | 笔记 explore、discovery/item、短链、24 位笔记 id | **主页** profile → `INVALID_URL` |
| post | 主页 profile、短链、24/29 位 user_id | **笔记** explore → `INVALID_URL` |

可整段粘贴 App 分享文案；保留链接里的 `xsec_token` 原样，不要手搓。

## 商品线（可选，非选题主链）

| GUAIKEI MCP 工具名 | 用途 |
| --- | --- |
| `xiaohongshu_product_search` | 商品关键词搜 |
| `xiaohongshu_product_detail` | 商品详情 |
| `xiaohongshu_product_comment` | 商品评论（无 `expired_at`；默认 limit 10） |

电商种草/货盘调研才用；普通内容选题默认不走商品工具。

## 异步任务约定（所有工具共用）

GUAIKEI MCP 约定：

1. **创建任务并等待**；未返回前不要判定失败、**不要并发重发**。  
2. 成功或 `TIMEOUT` 时信封里的 `request.id`（任务 uuid）要记住。  
3. `TIMEOUT` → **优先只带同一 `id` 再调**（或 `id` + 原业务参数）；也可用完全相同业务参数续查。  
4. `AUTH` / `AUTH_ERROR` / Unauthorized → **禁止重试**；引导检查 TOKEN / 开通。  
5. 向用户只摘关键字段；**不要整份 JSON 贴终稿**。

## CLI 对照（GUAIKEI 技能包，非本仓库）

若用户本地是 GUAIKEI 小红书搜索 CLI，语义对齐为：

| 目的 | 示例 |
| --- | --- |
| 搜索 | `node src/xiaohongshu/search-cli.js --keyword "…" --type 2 --sort 4 --time 2 --limit 20` |
| 详情 | `node src/xiaohongshu/detail-cli.js --url "…"` |
| 评论 | `node src/xiaohongshu/comment-cli.js --url "…" --limit 10` |
| 博主 | `node src/xiaohongshu/post-cli.js --url "…" --limit 30`（`limit 0` 只要粉丝数据） |

注意：`-t` 是 type，时间窗是 `-i` / `--time`；`--time 2` = 一周，`--sort 2` = 点赞。

## 与「登录态浏览器类 MCP」的边界

第三方常见的 `search_feeds` / 扫码登录类工具：要用户小红书登录、有写操作风险。  
**本 Skill 默认路径是 GUAIKEI MCP 只读公开数据**，不引导登录爬、不点赞不评论不发布。
