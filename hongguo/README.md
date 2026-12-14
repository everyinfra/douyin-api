# 红果短剧 API（Hongguo Short Drama API）

[中文](#中文) · [English](#english)

## 中文

本仓库用 Python 或 curl 读红果短剧公开数据：按关键词搜短剧，读短剧详情、平台榜单和搜索联想词。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.60 到 $16.00，失败不收费。这个平台全部 20 个接口：<https://everyinfra.com/hongguo-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/douyin-api.git
cd douyin-api/hongguo
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search 重生 --out series.csv
python main.py series "<剧 ID>" --out series.json
python main.py toplist hot --out toplist.csv
python main.py suggest 总裁
```

- `series` 传剧 ID（`search`、`toplist` 每行的 `id`），也可以传红果网站的剧链接或 App 分享链接。
- `toplist` 的榜单：hot 热播榜、prestige 臻果榜、subscribe 预约榜、new 新剧榜、hot_search 热搜榜、must_watch 必看榜、followed 收藏榜，每个榜前 100 名。
- 红果只公开热度值 `hot_score`，表里的数都是平台给的热度、点赞、收藏和评分。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"hongguo","action":"search","params":{"keyword":"重生"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`series_detail`、`toplist`、`search_suggest` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 搜短剧 | `search` | $16.00 |
| 短剧详情 | `series_detail` | $1.60 |
| 短剧榜单 | `toplist` | $8.00 |
| 搜索联想词 | `search_suggest` | $1.60 |

- 按调用次数计费，每次约 $0.0016 到 $0.0160。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `--pages` 翻的每一页算一次调用。

### 全部接口和价格

这个平台线上共 20 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 搜短剧 | `search` | $16.00 |
| 短剧详情 | `series_detail` | $1.60 |
| 短剧榜单 | `toplist` | $8.00 |
| 搜索联想词 | `search_suggest` | $1.60 |
| 分集列表 | `episodes` | $2.39 |
| 剧评 | `series_reviews` | $8.00 |
| 单集评论 | `episode_comments` | $8.00 |
| 剧评和单集评论的回复 | `comment_replies` | $8.00 |
| 题材分类表 | `categories` | $1.60 |
| 按分类列短剧 | `category_series` | $8.00 |
| 相关推荐短剧 | `related_series` | $8.00 |
| 演员资料 | `performer_profile` | $1.60 |
| 演员作品 | `performer_works` | $8.00 |
| 弹幕 | `danmaku` | $8.00 |
| 单集点赞和评论数 | `episode_stats` | $1.60 |
| 上线日历 | `release_calendar` | $8.00 |
| 全站短剧 ID 清单 | `series_index` | $8.00 |
| 弹幕总数和分布 | `danmaku_stats` | $1.60 |
| 二创视频推荐 | `community_videos` | $8.00 |
| 二创视频详情 | `community_video` | $1.60 |

每个接口的参数和返回字段：<https://everyinfra.com/hongguo-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（搜短剧）

| 字段 | 含义 |
|---|---|
| `id` | 剧 ID，一串数字（search、toplist、series_detail）；可以直接当 series_detail 的 url 用。 |
| `url` | 这部剧在红果网站上的详情页链接。 |
| `title` | 标题。 |
| `cover_url` | 封面图链接。 |
| `description` | 简介或描述，通常比 text 短。 |
| `episode_count` | 总集数；还没上线的预约剧没有。 |
| `tags` | 标签数组。 |
| `hot_score` | 热度值，红果公开的热度指标（整数）。 |
| `hot_score_label` | 热度值在页面上的原文，如 5574万热度。 |
| `rating` | 评分。 |
| `bookmark_count` | 收藏数。 |
| `bookmark_count_label` | 收藏数在页面上的原文，如 12万收藏。 |
| `bookmark_count_estimated` | 为 true 表示收藏数是平台给的约数（如 19.9万）换算成的整数；带 exact 取到准数时没有这个字段。 |
| `like_count` | 点赞数。 |
| `like_count_label` | 点赞数在页面上的原文，如 19.9万点赞。 |
| `like_count_estimated` | 为 true 表示点赞数是平台给的约数（如 19.9万）换算成的整数；带 exact 取到准数时没有这个字段。 |
| `is_finished` | 是否完结；toplist 不带 exact 时没有。 |
| `status_label` | 更新状态在页面上的原文，如 全119集、更新至30集。 |
| `created_at` | 这部剧在平台建档的时间（ISO 8601，UTC）。 |
| `search_total_count` | 这个搜索词一共搜到几部（search），每行相同。 |
| `rank` | 名次：toplist 是榜上第几名，search、search_suggest 是这一行在结果里的位置；从 1 开始。 |
| `collected_at` | 这条数据的抓取时刻（ISO 8601，UTC）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/hongguo-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_zh_fields_search>

#### `series_detail`（短剧详情）

| 字段 | 含义 |
|---|---|
| `id` | 剧 ID，一串数字（search、toplist、series_detail）；可以直接当 series_detail 的 url 用。 |
| `url` | 这部剧在红果网站上的详情页链接。 |
| `title` | 标题。 |
| `cover_url` | 封面图链接。 |
| `description` | 简介或描述，通常比 text 短。 |
| `episode_count` | 总集数；还没上线的预约剧没有。 |
| `updated_episode_count` | 已经更新到第几集（series_detail）。 |
| `accessible_episode_count` | 平台网站上公开能看的集数（series_detail），一般是前 5 集。 |
| `tags` | 标签数组。 |
| `hot_score` | 热度值，红果公开的热度指标（整数）。 |
| `hot_score_label` | 热度值在页面上的原文，如 5574万热度。 |
| `rating` | 评分。 |
| `rating_count` | 评分人数。 |
| `bookmark_count` | 收藏数。 |
| `like_count` | 点赞数。 |
| `review_count` | 剧评数，整部剧下面的评论条数，不含单集评论（series_detail；search 带 exact 时也有）。 |
| `is_finished` | 是否完结；toplist 不带 exact 时没有。 |
| `status_label` | 更新状态在页面上的原文，如 全119集、更新至30集。 |
| `cast` | 演员表（series_detail）：每项有 name（演员名）、role（饰演的角色）、id（演员 ID）、avatar_url（头像）；漫剧、AI 剧一般是空数组。 |
| `license_no` | 备案号，平台写的括号前缀原样保留，如（番茄）微短剧备字（2026）第412420号。 |
| `rank_labels` | 这部剧现在的榜单名次标签（series_detail），如 红果热播榜第1名；不在榜上是空数组。 |
| `season_id` | 这部剧所属系列（各季）的 ID；分季的剧才有。 |
| `released_at` | 上线时间（ISO 8601，UTC）。 |
| `collected_at` | 这条数据的抓取时刻（ISO 8601，UTC）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

这次实测里 `cast`、`rank_labels` 是空的，不是每条记录都有。

完整参数和字段：<https://everyinfra.com/hongguo-api/series_detail?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_zh_fields_series_detail>

#### `toplist`（短剧榜单）

| 字段 | 含义 |
|---|---|
| `id` | 剧 ID，一串数字（search、toplist、series_detail）；可以直接当 series_detail 的 url 用。 |
| `url` | 这部剧在红果网站上的详情页链接。 |
| `title` | 标题。 |
| `cover_url` | 封面图链接。 |
| `description` | 简介或描述，通常比 text 短。 |
| `episode_count` | 总集数；还没上线的预约剧没有。 |
| `tags` | 标签数组。 |
| `hot_score` | 热度值，红果公开的热度指标（整数）。 |
| `hot_score_label` | 热度值在页面上的原文，如 5574万热度。 |
| `hot_score_estimated` | 为 true 表示热度值是平台给的约数（如 19.9万）换算成的整数；带 exact 取到准数时没有这个字段。 |
| `rating` | 评分。 |
| `rating_count` | 评分人数。 |
| `rating_count_label` | 评分人数在页面上的原文。 |
| `rating_count_estimated` | 为 true 表示评分人数是平台给的约数（如 19.9万）换算成的整数；带 exact 取到准数时没有这个字段。 |
| `bookmark_count` | 收藏数。 |
| `bookmark_count_label` | 收藏数在页面上的原文，如 12万收藏。 |
| `bookmark_count_estimated` | 为 true 表示收藏数是平台给的约数（如 19.9万）换算成的整数；带 exact 取到准数时没有这个字段。 |
| `like_count` | 点赞数。 |
| `like_count_label` | 点赞数在页面上的原文，如 19.9万点赞。 |
| `like_count_estimated` | 为 true 表示点赞数是平台给的约数（如 19.9万）换算成的整数；带 exact 取到准数时没有这个字段。 |
| `share_count` | 分享/转发数。 |
| `share_count_label` | 分享数在页面上的原文。 |
| `share_count_estimated` | 为 true 表示分享数是平台给的约数（如 19.9万）换算成的整数；带 exact 取到准数时没有这个字段。 |
| `is_paid` | 是不是付费剧（toplist）。 |
| `metric_label` | 这个榜排序用的那个数在页面上的原文（toplist），如 5574万热度、2123.5万期待。 |
| `board` | 这次查的榜（toplist）：hot、prestige、subscribe、new、hot_search、must_watch、followed 之一，每行相同。 |
| `board_updated_label` | 平台写的榜单更新和排序说明（toplist），如 12月05日已更新·基于红果内观看/互动等综合热度排序。 |
| `rank` | 名次：toplist 是榜上第几名，search、search_suggest 是这一行在结果里的位置；从 1 开始。 |
| `collected_at` | 这条数据的抓取时刻（ISO 8601，UTC）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |
| `status_tags` | 平台在卡片上打的状态标签（如新剧、独家）；这部剧有才出现。 |

完整参数和字段：<https://everyinfra.com/hongguo-api/toplist?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_zh_fields_toplist>

#### `search_suggest`（搜索联想词）

| 字段 | 含义 |
|---|---|
| `text` | 联想词的文字（search_suggest）。 |
| `type` | 联想词的种类（search_suggest）：series 是剧名、query 是普通搜索词、category 是分类、performer 是演员，平台还会给别的值。 |
| `series_id` | 联想到的那部剧的 ID（search_suggest，type 是 series 时有）。 |
| `title` | 标题。 |
| `cover_url` | 封面图链接。 |
| `episode_count` | 总集数；还没上线的预约剧没有。 |
| `hot_score` | 热度值，红果公开的热度指标（整数）。 |
| `hot_score_label` | 热度值在页面上的原文，如 5574万热度。 |
| `is_finished` | 是否完结；toplist 不带 exact 时没有。 |
| `rank` | 名次：toplist 是榜上第几名，search、search_suggest 是这一行在结果里的位置；从 1 开始。 |
| `collected_at` | 这条数据的抓取时刻（ISO 8601，UTC）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/hongguo-api/search_suggest?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_zh_fields_search_suggest>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search 重生 --out series.csv` | 2026-12-06 00:31 | 10 | $0.016000 |
| `python main.py series "<剧 ID>" --out series.json` | 2026-12-06 00:31 | 1 | $0.001597 |
| `python main.py toplist hot --out toplist.csv` | 2026-12-06 00:32 | 20 | $0.008000 |
| `python main.py suggest 总裁` | 2026-12-06 00:32 | 20 | $0.001597 |

`series_detail` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "7713932101447322649",
  "title": "他只做创一代第五季",
  "episode_count": 119,
  "updated_episode_count": 119,
  "accessible_episode_count": 5,
  "tags": [
    "轻松搞笑",
    "反转",
    "大男主",
    "现代",
    "商界",
    "创业成长"
  ],
  "rating": 8.8,
  "rating_count": 1303,
  "bookmark_count": 132000,
  "like_count": 216000,
  "review_count": 281,
  "rating_scale": 10
}
```

## English

This repo reads public Hongguo Short Drama data with Python or curl. You can search short dramas by keyword and read a series' details, the platform's charts, and search suggestions. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.60 to $16.00 per 1,000 calls, and failed calls are not charged. All 20 capabilities: <https://everyinfra.com/en/hongguo-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/douyin-api.git
cd douyin-api/hongguo
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search 重生 --out series.csv
python main.py series "<series id>" --out series.json
python main.py toplist hot --out toplist.csv
python main.py suggest 总裁
```

- For `series`, pass a series id (the `id` of a `search` or `toplist` row); a Hongguo series link or an app share link also works.
- Charts for `toplist`: hot, prestige, subscribe, new, hot_search, must_watch and followed, top 100 each.
- Hongguo only publishes a heat value, `hot_score`; the numbers here are the platform's heat, likes, bookmarks and ratings.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"hongguo","action":"search","params":{"keyword":"重生"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `series_detail`, `toplist`, and `search_suggest` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $16.00 |
| `series_detail` | $1.60 |
| `toplist` | $8.00 |
| `search_suggest` | $1.60 |

- Billing is per call, about $0.0016 to $0.0160 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Each page fetched with `--pages` counts as one call.

### All endpoints and prices

20 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $16.00 |
| Short-drama details | `series_detail` | $1.60 |
| Music charts | `toplist` | $8.00 |
| Search suggestions | `search_suggest` | $1.60 |
| Episode list | `episodes` | $2.39 |
| Series reviews | `series_reviews` | $8.00 |
| Episode comments | `episode_comments` | $8.00 |
| Comment replies | `comment_replies` | $8.00 |
| Category tree | `categories` | $1.60 |
| Series by category | `category_series` | $8.00 |
| Related series | `related_series` | $8.00 |
| Performer profile | `performer_profile` | $1.60 |
| Performer works | `performer_works` | $8.00 |
| On-screen video comments | `danmaku` | $8.00 |
| Episode stats | `episode_stats` | $1.60 |
| Release calendar | `release_calendar` | $8.00 |
| Series index | `series_index` | $8.00 |
| Bullet comment stats | `danmaku_stats` | $1.60 |
| Fan videos | `community_videos` | $8.00 |
| Fan video | `community_video` | $1.60 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/hongguo-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (search)

| Field | Meaning |
|---|---|
| `id` | Series ID, a digit string, on `search`, `toplist` and `series_detail`; it can be passed as `url` to `series_detail`. |
| `url` | Link to the series page on the Hongguo website. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `cover_url` | Link to the cover image. |
| `description` | Summary or description, usually shorter than text. |
| `episode_count` | Total number of episodes; absent for series not yet released. |
| `tags` | Array of tags. |
| `hot_score` | Heat value, the popularity figure Hongguo publishes (an integer). |
| `hot_score_label` | The heat value as written on the page, in Chinese number units. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `bookmark_count` | Number of bookmarks. |
| `bookmark_count_label` | The bookmark count as written on the page, in Chinese number units. |
| `bookmark_count_estimated` | True when the bookmark count was converted from the rounded figure the platform shows (19.9 wan becomes 199000); absent when `exact` returned the exact figure. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `like_count_label` | The like count as written on the page, in Chinese number units. |
| `like_count_estimated` | True when the like count was converted from the rounded figure the platform shows (19.9 wan becomes 199000); absent when `exact` returned the exact figure. |
| `is_finished` | Whether the series has finished releasing; absent on `toplist` without `exact`. |
| `status_label` | Release status as written on the page, such as all 119 episodes or updated to episode 30. |
| `created_at` | When the series was created on the platform (ISO 8601, UTC). |
| `search_total_count` | How many series the keyword matched (`search`), the same on every row. |
| `rank` | Position: the place on the chart on `toplist`, the position in the results on `search` and `search_suggest`; from 1. |
| `collected_at` | When this data was collected (ISO 8601, UTC). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/hongguo-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_en_fields_search>

#### `series_detail` (short-drama details)

| Field | Meaning |
|---|---|
| `id` | Series ID, a digit string, on `search`, `toplist` and `series_detail`; it can be passed as `url` to `series_detail`. |
| `url` | Link to the series page on the Hongguo website. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `cover_url` | Link to the cover image. |
| `description` | Summary or description, usually shorter than text. |
| `episode_count` | Total number of episodes; absent for series not yet released. |
| `updated_episode_count` | Number of episodes released so far (`series_detail`). |
| `accessible_episode_count` | Number of episodes anyone can watch on the Hongguo website (`series_detail`), usually the first 5. |
| `tags` | Array of tags. |
| `hot_score` | Heat value, the popularity figure Hongguo publishes (an integer). |
| `hot_score_label` | The heat value as written on the page, in Chinese number units. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_count` | Number of people who rated the series. |
| `bookmark_count` | Number of bookmarks. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `review_count` | Number of reviews on the whole series, not per-episode comments (`series_detail`, and `search` with `exact`). |
| `is_finished` | Whether the series has finished releasing; absent on `toplist` without `exact`. |
| `status_label` | Release status as written on the page, such as all 119 episodes or updated to episode 30. |
| `cast` | Cast (`series_detail`): each entry has name (the performer), role (the character played), id (performer ID) and avatar_url; animated and AI dramas usually have an empty list. |
| `license_no` | Registration number of the series, with the platform's bracketed prefix kept as written. |
| `rank_labels` | The chart positions the series holds now (`series_detail`), such as first on the Hongguo hot chart; an empty list when it is on no chart. |
| `season_id` | ID of the series group the seasons belong to; present only for series split into seasons. |
| `released_at` | When the series was released (ISO 8601, UTC). |
| `collected_at` | When this data was collected (ISO 8601, UTC). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

In this test `cast` and `rank_labels` were empty. Not every record has a value for them.

All parameters and fields: <https://everyinfra.com/en/hongguo-api/series_detail?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_en_fields_series_detail>

#### `toplist` (music charts)

| Field | Meaning |
|---|---|
| `id` | Series ID, a digit string, on `search`, `toplist` and `series_detail`; it can be passed as `url` to `series_detail`. |
| `url` | Link to the series page on the Hongguo website. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `cover_url` | Link to the cover image. |
| `description` | Summary or description, usually shorter than text. |
| `episode_count` | Total number of episodes; absent for series not yet released. |
| `tags` | Array of tags. |
| `hot_score` | Heat value, the popularity figure Hongguo publishes (an integer). |
| `hot_score_label` | The heat value as written on the page, in Chinese number units. |
| `hot_score_estimated` | True when the heat value was converted from the rounded figure the platform shows (19.9 wan becomes 199000); absent when `exact` returned the exact figure. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_count` | Number of people who rated the series. |
| `rating_count_label` | The rating count as written on the page. |
| `rating_count_estimated` | True when the rating count was converted from the rounded figure the platform shows (19.9 wan becomes 199000); absent when `exact` returned the exact figure. |
| `bookmark_count` | Number of bookmarks. |
| `bookmark_count_label` | The bookmark count as written on the page, in Chinese number units. |
| `bookmark_count_estimated` | True when the bookmark count was converted from the rounded figure the platform shows (19.9 wan becomes 199000); absent when `exact` returned the exact figure. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `like_count_label` | The like count as written on the page, in Chinese number units. |
| `like_count_estimated` | True when the like count was converted from the rounded figure the platform shows (19.9 wan becomes 199000); absent when `exact` returned the exact figure. |
| `share_count` | Shares. null means not disclosed, not 0. |
| `share_count_label` | The share count as written on the page. |
| `share_count_estimated` | True when the share count was converted from the rounded figure the platform shows (19.9 wan becomes 199000); absent when `exact` returned the exact figure. |
| `is_paid` | Whether the series is paid (`toplist`). |
| `metric_label` | The figure the chart sorts by, as written on the page (`toplist`), such as the heat or the number of people waiting for the series. |
| `board` | The chart requested (`toplist`): one of hot, prestige, subscribe, new, hot_search, must_watch or followed, the same on every row. |
| `board_updated_label` | The platform's note on when the chart was updated and how it is sorted (`toplist`). |
| `rank` | Position: the place on the chart on `toplist`, the position in the results on `search` and `search_suggest`; from 1. |
| `collected_at` | When this data was collected (ISO 8601, UTC). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |
| `status_tags` | Status badges the platform puts on the card, such as new or exclusive; present only when the series has them. |

All parameters and fields: <https://everyinfra.com/en/hongguo-api/toplist?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_en_fields_toplist>

#### `search_suggest` (search suggestions)

| Field | Meaning |
|---|---|
| `text` | The suggestion text (`search_suggest`). |
| `type` | Kind of suggestion (`search_suggest`): series is a series title, query a plain search term, category a category and performer a performer; the platform may add other values. |
| `series_id` | ID of the suggested series (`search_suggest`, when type is series). |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `cover_url` | Link to the cover image. |
| `episode_count` | Total number of episodes; absent for series not yet released. |
| `hot_score` | Heat value, the popularity figure Hongguo publishes (an integer). |
| `hot_score_label` | The heat value as written on the page, in Chinese number units. |
| `is_finished` | Whether the series has finished releasing; absent on `toplist` without `exact`. |
| `rank` | Position: the place on the chart on `toplist`, the position in the results on `search` and `search_suggest`; from 1. |
| `collected_at` | When this data was collected (ISO 8601, UTC). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/hongguo-api/search_suggest?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_en_fields_search_suggest>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search 重生 --out series.csv` | 2026-12-06 00:31 | 10 | $0.016000 |
| `python main.py series "<series id>" --out series.json` | 2026-12-06 00:31 | 1 | $0.001597 |
| `python main.py toplist hot --out toplist.csv` | 2026-12-06 00:32 | 20 | $0.008000 |
| `python main.py suggest 总裁` | 2026-12-06 00:32 | 20 | $0.001597 |
