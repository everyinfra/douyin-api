# 快手 API（Kuaishou API）

[中文](#中文) · [English](#english)

## 中文

本仓库用 Python 或 curl 读快手公开数据：按关键词搜视频，读视频详情和评论。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $0.81 到 $8.00，失败不收费。这个平台全部 12 个接口：<https://everyinfra.com/kuaishou-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/douyin-api.git
cd douyin-api/kuaishou
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search 露营装备 --out videos.csv
python main.py video "<视频链接>" --out video.json
python main.py comments "<视频链接>" --out comments.csv
```

- `video` 和 `comments` 的视频链接用 `search` 结果里的 `url`，形如 https://www.kuaishou.com/short-video/<作品ID>。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"kuaishou","action":"search","params":{"keyword":"露营装备"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`video`、`comments` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $8.00 |
| 视频详情 | `video` | $0.81 |
| 评论 | `comments` | $1.60 |

- 按调用次数计费，每次约 $0.00081 到 $0.0080。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 12 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $8.00 |
| 用户内容 | `user_posts` | $0.56 |
| 热榜 | `trending` | $0.81 |
| 视频详情 | `video` | $0.81 |
| 评论 | `comments` | $1.60 |
| 热点榜 | `hot_boards` | $0.81 |
| 直播榜 | `live_rank` | $0.81 |
| 带货榜 | `shopping_rank` | $0.81 |
| 品牌榜 | `brand_rank` | $0.81 |
| 热搜人物榜 | `hot_person_board` | $0.81 |
| 直播状态 | `user_live` | $0.81 |
| 账号搜索 | `user_search` | $8.00 |

每个接口的参数和返回字段：<https://everyinfra.com/kuaishou-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `duration_ms` | 时长，**毫秒**。 |
| `view_count` | 这条热点的浏览量（hot_boards）。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 分享/转发数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_verified` | 作者是否认证（comments 上是评论者）。 |
| `cover_url` | 封面图（trending 上是这条热点的配图）。 |
| `avatar_url` | 头像图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `author_kwai_id` | 快手号（用户自定义 ID）。 |

完整参数和字段：<https://everyinfra.com/kuaishou-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_zh_fields_search>

#### `video`（视频详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `duration_ms` | 时长，**毫秒**。 |
| `view_count` | 这条热点的浏览量（hot_boards）。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 分享/转发数。 |
| `collect_count` | 收藏数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_kwai_id` | 快手号（用户自定义 ID）。 |
| `author_url` | 作者在原平台的主页链接。 |
| `author_verified` | 作者是否认证（comments 上是评论者）。 |
| `author_gender` | 作者性别（video、comments：M 男 / F 女）。 |
| `cover_url` | 封面图（trending 上是这条热点的配图）。 |
| `avatar_url` | 头像图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/kuaishou-api/video?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_zh_fields_video>

#### `comments`（评论）

| 字段 | 含义 |
|---|---|
| `next_page_token` | 翻页令牌（comments、user_search）：作为下一次请求的 page_token 原样传回取下一页（其余参数不变，24 小时内有效）；同一页每行的值相同，响应顶层也有同一个 next_page_token。 |
| `id` | 该记录在原平台上的唯一标识。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `like_count` | 点赞数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_avatar_url` | 作者头像图片链接（多数平台带签名、会过期）。 |
| `author_gender` | 作者性别（video、comments：M 男 / F 女）。 |
| `author_verified` | 作者是否认证（comments 上是评论者）。 |
| `ip_location` | 评论者的 IP 属地（comments，平台展示的省份）。 |
| `liked_by_author` | 这条评论是否被作品作者点赞（comments）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/kuaishou-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_zh_fields_comments>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search 露营装备 --out videos.csv` | 2026-11-21 09:27 | 20 | $0.008000 |
| `python main.py video "<视频链接>" --out video.json` | 2026-11-21 09:28 | 1 | $0.000806 |
| `python main.py comments "<视频链接>" --out comments.csv` | 2026-11-21 09:43 | 30 | $0.001597 |

`video` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "3xn92rduc56tady",
  "text": "第213集｜独自一人在大雨中露营过夜 #户外露营 #户外露营 #雨中露营 #露营 ",
  "view_count": 11897736,
  "like_count": 68861,
  "comment_count": 9385,
  "share_count": 8337,
  "collect_count": 14093,
  "posted_at": "2026-04-05T12:26:26.439000+00:00"
}
```

## English

This repo reads public Kuaishou data with Python or curl. You can search videos by keyword and read video details and comments. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $0.81 to $8.00 per 1,000 calls, and failed calls are not charged. All 12 capabilities: <https://everyinfra.com/en/kuaishou-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/douyin-api.git
cd douyin-api/kuaishou
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search 露营装备 --out videos.csv
python main.py video "<video url>" --out video.json
python main.py comments "<video url>" --out comments.csv
```

- For `video` and `comments`, take the video link from the `url` field of a `search` result, for example https://www.kuaishou.com/short-video/<id>.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"kuaishou","action":"search","params":{"keyword":"露营装备"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `video` and `comments` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $8.00 |
| `video` | $0.81 |
| `comments` | $1.60 |

- Billing is per call, about $0.00081 to $0.0080 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 9 Kuaishou capabilities are on the platform page: <https://everyinfra.com/en/kuaishou-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_en_pricing>

### All endpoints and prices

12 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $8.00 |
| Posts by user | `user_posts` | $0.56 |
| Trending | `trending` | $0.81 |
| Video details | `video` | $0.81 |
| Comments | `comments` | $1.60 |
| Hot boards | `hot_boards` | $0.81 |
| Live rank | `live_rank` | $0.81 |
| Shopping rank | `shopping_rank` | $0.81 |
| Brand rank | `brand_rank` | $0.81 |
| Trending people chart | `hot_person_board` | $0.81 |
| User live status | `user_live` | $0.81 |
| Account search | `user_search` | $8.00 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/kuaishou-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `duration_ms` | Duration in **milliseconds**. |
| `view_count` | Views of the topic (hot_boards). |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Shares. null means not disclosed, not 0. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `author_id` | Author's unique ID on the platform. |
| `author_name` | Author's display name. |
| `author_verified` | Whether the author is verified; on comments, the commenter. |
| `cover_url` | Cover image; on trending, the picture for the hot-list entry. |
| `avatar_url` | Avatar image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `author_kwai_id` | The author's Kuaishou handle (a user-chosen ID). |

All parameters and fields: <https://everyinfra.com/en/kuaishou-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_en_fields_search>

#### `video` (video details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `duration_ms` | Duration in **milliseconds**. |
| `view_count` | Views of the topic (hot_boards). |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Shares. null means not disclosed, not 0. |
| `collect_count` | Saves or favorites. null means not disclosed, not 0. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `author_id` | Author's unique ID on the platform. |
| `author_name` | Author's display name. |
| `author_kwai_id` | The author's Kuaishou handle (a user-chosen ID). |
| `author_url` | Link to the author's profile on the platform. |
| `author_verified` | Whether the author is verified; on comments, the commenter. |
| `author_gender` | Author gender on video and comments: M or F. |
| `cover_url` | Cover image; on trending, the picture for the hot-list entry. |
| `avatar_url` | Avatar image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/kuaishou-api/video?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_en_fields_video>

#### `comments` (comments)

| Field | Meaning |
|---|---|
| `next_page_token` | Page token (comments, user_search): pass it back unchanged as page_token for the next page. |
| `id` | The record's unique ID on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `author_id` | Author's unique ID on the platform. |
| `author_name` | Author's display name. |
| `author_avatar_url` | The commenter's avatar link (comments). |
| `author_gender` | Author gender on video and comments: M or F. |
| `author_verified` | Whether the author is verified; on comments, the commenter. |
| `ip_location` | The commenter's IP region as Kuaishou displays it, usually a province (comments). |
| `liked_by_author` | Whether the video's author liked this comment (comments). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/kuaishou-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_en_fields_comments>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search 露营装备 --out videos.csv` | 2026-11-21 09:27 | 20 | $0.008000 |
| `python main.py video "<video url>" --out video.json` | 2026-11-21 09:28 | 1 | $0.000806 |
| `python main.py comments "<video url>" --out comments.csv` | 2026-11-21 09:43 | 30 | $0.001597 |
