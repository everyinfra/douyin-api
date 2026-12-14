# 抖音 API（Douyin API）

[中文](#中文) · [English](#english)

## 中文

本仓库用 Python 或 curl 读抖音公开数据：按关键词搜视频，读视频详情和评论，查作者主页和他发布的作品。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 5 个接口每千次 $0.56 到 $8.33，失败不收费。全部 61 个接口：<https://everyinfra.com/douyin-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_intro>

这个仓里还有：

| 平台 | 示例里有什么 | 每千次 | 全部接口 |
|---|---|---|---|
| [快手](kuaishou/) | 按关键词搜视频，读视频详情和评论 | $0.81 到 $8.00 | [12](https://everyinfra.com/kuaishou-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_zh_table) |
| [红果短剧](hongguo/) | 按关键词搜短剧，读短剧详情、平台榜单和搜索联想词 | $1.60 到 $16.00 | [20](https://everyinfra.com/hongguo-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_zh_table) |

### 快速开始

```bash
git clone https://github.com/everyinfra/douyin-api.git
cd douyin-api
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search 露营装备 --out videos.csv
python main.py video "<视频链接>" --out video.json
python main.py comments "<视频链接>" --out comments.csv
python main.py user <user_id>
python main.py posts <user_id> --out posts.csv
```

- 视频链接用 `search` 结果里的 `url`。
- `user` 和 `posts` 的 `user_id` 用 `search` 结果里的 `author_id`，是以 MS4w 开头的 secUid；昵称和短数字抖音号不能用。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"douyin","action":"search","params":{"keyword":"露营装备"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`video`、`comments`、`profile`、`user_posts` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 接进 Claude、Cursor（MCP）

远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key；服务器由 EveryInfra 运行，不用装本地程序。

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读 `mcp.json` 的客户端（[examples/mcp.json](examples/mcp.json)）：

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Claude 网页版和桌面版的自定义连接器、ChatGPT 只能填网址：填 <https://api.everyinfra.com/mcp/all>，连接时登录 EveryInfra 并允许，不用填 Key。完整步骤见 <https://everyinfra.com/mcp-server/douyin?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_mcp>

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $8.33 |
| 视频详情 | `video` | $0.56 |
| 评论 | `comments` | $0.56 |
| 主页或对象详情 | `profile` | $0.56 |
| 用户内容 | `user_posts` | $0.56 |

- 按调用次数计费，每次约 $0.00056 到 $0.0083。失败、参数错误和鉴权失败不收费，空结果除下面写明的以外也不收费。
- `comments`：帖子没有评论时也算一次调用。
- `comments` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。
- 抖音其他 38 个可用能力的单价见平台页 <https://everyinfra.com/douyin-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_pricing>

### 全部接口和价格

这个平台线上共 61 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $8.33 |
| 主页或对象详情 | `profile` | $0.56 |
| 用户内容 | `user_posts` | $0.56 |
| 视频详情 | `video` | $0.56 |
| 评论 | `comments` | $0.56 |
| 评论回复 | `comment_replies` | $0.56 |
| 热榜 | `trending` | $0.56 |
| 视频文稿 | `transcript` | $0.56 |
| 达人搜索 | `creator_search` | $0.56 |
| 达人粉丝画像 | `creator_audience` | $0.56 |
| 达人涨粉趋势 | `creator_trend` | $0.56 |
| 同类达人对比 | `creator_benchmark` | $0.56 |
| 星图达人搜索 | `xingtu_creator_search` | $0.56 |
| 星图达人分析 | `xingtu_creator_analytics` | $0.56 |
| 星图达人报价 | `xingtu_rate_card` | $0.56 |
| 星图达人榜单 | `xingtu_creator_rankings` | $0.56 |
| 商品搜索 | `product_search` | $8.00 |
| 店铺商品 | `shop_products` | $8.00 |
| 商品详情 | `product_detail` | $8.00 |
| 直播商品搜索 | `live_product_search` | $0.56 |
| 话题搜索 | `hashtag_search` | $15.56 |
| 话题详情 | `hashtag_detail` | $15.56 |
| 热点宝视频热榜 | `billboard_video_hot` | $0.81 |
| 热点宝低粉爆款榜 | `billboard_low_fan_explosion` | $0.81 |
| 热点宝高完播率榜 | `billboard_high_completion` | $0.81 |
| 热点宝搜索热榜 | `billboard_search_hot` | $0.81 |
| 热点宝账号搜索 | `billboard_account_search` | $0.81 |
| 音乐搜索 | `music_search` | $8.00 |
| 搜索联想词 | `search_suggest` | $8.00 |
| 热点宝上升热点榜 | `billboard_rise_list` | $0.81 |
| 热点宝挑战热榜 | `billboard_challenge_hot` | $0.81 |
| 热点宝话题热榜 | `billboard_topic_hot` | $0.81 |
| 音乐详情 | `music_detail` | $0.81 |
| 星图达人转化能力 | `xingtu_conversion_ability` | $1.60 |
| 星图达人连接用户结构 | `xingtu_link_structure` | $16.00 |
| 星图达人推荐视频 | `xingtu_recommended_videos` | $1.60 |
| 星图达人连接用户来源 | `xingtu_touch_distribution` | $16.00 |
| 星图达人视频表现 | `xingtu_video_performance` | $16.00 |
| 批量查作品 | `posts_batch` | $0.56 |
| 批量查作者 | `profiles_batch` | $0.56 |
| 作品下载链接 | `media_links` | $0.56 |
| 相关推荐作品 | `related_posts` | $0.56 |
| 作品数据历史 | `post_history` | $0.79 |
| 用某段音乐的作品 | `music_posts` | $0.79 |
| 链接识别 | `resolve_links` | $0.79 |
| 热榜历史 | `trending_history` | $0.79 |
| 作者的合集 | `user_mixes` | $0.79 |
| 合集里的作品 | `mix_posts` | $0.79 |
| 作者一览 | `user_overview` | $1.60 |
| 直播间 | `live_room` | $0.79 |
| 推荐流 | `feed` | $0.56 |
| 短剧频道 | `series_feed` | $0.56 |
| 短剧分集 | `series_posts` | $0.79 |
| 作者的短剧 | `user_series` | $0.79 |
| 弹幕 | `danmaku` | $0.56 |
| 直播间观众榜 | `live_viewers` | $0.56 |
| 短剧详情 | `series_detail` | $0.79 |
| 合集详情 | `mix_detail` | $0.56 |
| 直播场次详情 | `live_session` | $0.79 |
| 主播直播状态 | `user_live` | $0.79 |
| 按数字 UID 查主页 | `profile_by_id` | $0.56 |

每个接口的参数和返回字段：<https://everyinfra.com/douyin-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_all>

### 返回字段

下面是这 5 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `media_type` | 媒体类型。 |
| `video_url` | 视频播放地址（带签名、会过期，要留存请及时下载）；图文笔记或来源没给时为 null。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 分享/转发数。 |
| `collect_count` | 收藏数。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_uid` | 作者（评论里是评论者）的数字用户 ID；author_id 是 secUid，两者是同一个人的两种 ID。 |
| `author_bio` | 作者主页简介（search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上）。 |
| `video_width` | 视频画面宽度（像素）。 |
| `video_height` | 视频画面高度（像素）。 |
| `author_avatar_url` | 作者头像链接：search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上是博主的，live_room 上是主播的，comments 行上是评论者的。 |
| `cover_image_url` | 封面图链接：search / user_posts / posts_batch / related_posts / mix_posts / music_posts / media_links 是作品封面，music_search / music_detail 是音乐封面，billboard_topic_hot 是话题配图，user_mixes 是合集封面，live_room 是直播间封面；带签名的会过期。 |
| `author_follower_count` | 作者粉丝数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_sec` | 视频时长（秒）。 |
| `hashtags` | 正文里的话题标签数组，按出现顺序；没有时不出现这个字段。 |
| `hashtag_ids` | 作品话题 ID 列表，与 hashtags 同序一一对应（search / user_posts / video）。 |
| `search_rank` | 在这次关键词搜索结果里的名次（从 1 开始）：product_search 行是商品，search 行是作品，hashtag_search 行是话题。 |
| `duration_seconds` | 时长，单位秒。 |
| `image_urls` | 图片链接数组，按平台展示顺序；没有图片时不出现这个字段。 |

完整参数和字段：<https://everyinfra.com/douyin-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_fields_search>

#### `video`（视频详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `media_type` | 媒体类型。 |
| `video_url` | 视频播放地址（带签名、会过期，要留存请及时下载）；图文笔记或来源没给时为 null。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 分享/转发数。 |
| `collect_count` | 收藏数。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_douyin_id` | 作者抖音号。 |
| `author_avatar_url` | 作者头像链接：search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上是博主的，live_room 上是主播的，comments 行上是评论者的。 |
| `cover_image_url` | 封面图链接：search / user_posts / posts_batch / related_posts / mix_posts / music_posts / media_links 是作品封面，music_search / music_detail 是音乐封面，billboard_topic_hot 是话题配图，user_mixes 是合集封面，live_room 是直播间封面；带签名的会过期。 |
| `author_follower_count` | 作者粉丝数。 |
| `region` | 地区。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `author_uid` | 作者（评论里是评论者）的数字用户 ID；author_id 是 secUid，两者是同一个人的两种 ID。 |
| `author_is_verified` | 作者是否认证（search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上；live_room 上是主播是否认证；comments 行上是评论者是否认证）。 |
| `author_bio` | 作者主页简介（search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上）。 |
| `author_like_count` | 作者主页获赞总数（search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts / transcript）。 |
| `title` | 标题。 |
| `music` | 作品背景音乐：id、title（曲名）、author（演唱/作者）、is_original（是否原声）、duration_sec（秒）、cover_url、play_url（音频地址，可能会过期）；没有音乐信息时没有这个键。 |
| `is_pinned` | 是否置顶（作品行：作者主页置顶作品；trending：榜单置顶词；评论行：作者置顶的评论）。 |
| `is_ad` | 是否是广告：作品行是广告作品，danmaku 行是这条弹幕是不是广告。 |
| `video_tags` | 平台给作品打的内容分类标签（如「美食」「探店」）。 |
| `video_width` | 视频画面宽度（像素）。 |
| `video_height` | 视频画面高度（像素）。 |
| `video_resolution` | 视频清晰度档位原文（如 720p）。 |
| `animated_cover_url` | 动态封面链接。 |
| `hashtag_ids` | 作品话题 ID 列表，与 hashtags 同序一一对应（search / user_posts / video）。 |
| `video_bitrates` | 各清晰度播放地址：[{quality（清晰度名）, bitrate（码率，bps）, fps, is_h265（是否 H.265 编码）, width, height（像素）, url}]，来源没给的项不出现；地址带签名、会过期（见 video_url_expires_at）。 |
| `download_url` | 作品视频的下载地址（带签名、会过期）。 |
| `has_watermark` | 平台对这条作品视频文件的水印标记（true 表示带水印）。 |
| `video_url_expires_at` | 播放与下载地址的失效时间（ISO 8601，UTC）；之后要重新取。 |
| `permissions` | 作者给作品设的权限：can_comment（可评论）、can_download（可下载）、can_duet（可合拍）、can_stitch（可拼接）、can_share（可分享）、can_repost（可转发）、can_save（可保存）；只含平台给了的项。 |
| `duration_sec` | 视频时长（秒）。 |
| `hashtags` | 正文里的话题标签数组，按出现顺序；没有时不出现这个字段。 |
| `duration_seconds` | 时长，单位秒。 |

完整参数和字段：<https://everyinfra.com/douyin-api/video?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_fields_video>

#### `comments`（评论）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `like_count` | 点赞数。 |
| `reply_count` | 回复数，通常用于评论的子回复。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_douyin_id` | 作者抖音号。 |
| `author_avatar_url` | 作者头像链接：search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上是博主的，live_room 上是主播的，comments 行上是评论者的。 |
| `author_uid` | 作者（评论里是评论者）的数字用户 ID；author_id 是 secUid，两者是同一个人的两种 ID。 |
| `author_is_verified` | 作者是否认证（search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上；live_room 上是主播是否认证；comments 行上是评论者是否认证）。 |
| `ip_location` | IP 属地（平台强制展示，非用户填写）。 |
| `liked_by_author` | 评论是否被作者点赞。 |
| `is_pinned` | 是否置顶（作品行：作者主页置顶作品；trending：榜单置顶词；评论行：作者置顶的评论）。 |
| `is_hot` | 该评论是否带「热评」标记（comments）。 |
| `is_reply` | 是否为回复。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `video_id` | 视频 ID：comments 是评论所属的视频，post_history 是查的那条视频。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `images` | 图片链接数组，按平台展示顺序；没有图片时不出现这个字段。 |
| `sticker_url` | 评论里的表情贴纸图片链接（comments）；没有贴纸时没有这个键。 |

完整参数和字段：<https://everyinfra.com/douyin-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_fields_comments>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `user_id` | 用户在原平台的唯一 ID。 |
| `douyin_id` | 抖音号（用户自定义的可搜索 ID）。 |
| `nickname` | 昵称。 |
| `bio` | 个人简介，账号自己填写的文本。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `follower_count` | 粉丝数。 |
| `following_count` | 关注数。 |
| `like_count` | 点赞数。 |
| `video_count` | 视频数：profile、profiles_batch、user_overview、billboard_account_search 是账号的作品数，trending、billboard_rise_list、billboard_challenge_hot 是这个热点下的相关视频数。 |
| `gender` | 性别。 |
| `ip_location` | IP 属地（平台强制展示，非用户填写）。 |
| `is_verified` | 是否为平台认证账号（蓝V等）。 |
| `avatar_url` | 头像图片链接。 |
| `uid` | 数字用户 ID（profile / creator_search）；user_id 是 secUid，两者是同一账号的两种 ID。 |
| `background_image_url` | 主页背景图链接。 |
| `is_live` | 账号（profile、creator_search）或直播间（live_room）在采集时是否正在直播；属于时点状态。 |
| `age` | 账号主人年龄（profile；公开了才有）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/douyin-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_fields_profile>

#### `user_posts`（用户内容）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `media_type` | 媒体类型。 |
| `video_url` | 视频播放地址（带签名、会过期，要留存请及时下载）；图文笔记或来源没给时为 null。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 分享/转发数。 |
| `collect_count` | 收藏数。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_avatar_url` | 作者头像链接：search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上是博主的，live_room 上是主播的，comments 行上是评论者的。 |
| `author_is_verified` | 作者是否认证（search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts 行上；live_room 上是主播是否认证；comments 行上是评论者是否认证）。 |
| `cover_image_url` | 封面图链接：search / user_posts / posts_batch / related_posts / mix_posts / music_posts / media_links 是作品封面，music_search / music_detail 是音乐封面，billboard_topic_hot 是话题配图，user_mixes 是合集封面，live_room 是直播间封面；带签名的会过期。 |
| `video_width` | 视频画面宽度（像素）。 |
| `video_height` | 视频画面高度（像素）。 |
| `video_bitrates` | 各清晰度播放地址：[{quality（清晰度名）, bitrate（码率，bps）, fps, is_h265（是否 H.265 编码）, width, height（像素）, url}]，来源没给的项不出现；地址带签名、会过期（见 video_url_expires_at）。 |
| `has_watermark` | 平台对这条作品视频文件的水印标记（true 表示带水印）。 |
| `duration_sec` | 视频时长（秒）。 |
| `hashtags` | 正文里的话题标签数组，按出现顺序；没有时不出现这个字段。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `title` | 标题。 |
| `music` | 作品背景音乐：id、title（曲名）、author（演唱/作者）、is_original（是否原声）、duration_sec（秒）、cover_url、play_url（音频地址，可能会过期）；没有音乐信息时没有这个键。 |
| `is_deleted` | 作品已被删除时为 true；抖音在作品行上标了才有这个键。 |
| `is_private` | 作品仅自己可见（私密）时为 true；抖音在作品行上标了才有这个键。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_seconds` | 时长，单位秒。 |

完整参数和字段：<https://everyinfra.com/douyin-api/user_posts?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_fields_user_posts>

### 和抖音开放平台的区别

抖音有官方开放平台，入驻要过中国内地主体或实名个人认证。按关键词搜视频要过内测和能力两道申请，只给已上线、有一定用户规模的应用，默认日均 1000 次；视频列表接口只读授权账号自己的。EveryInfra 读公开内容，用一把 API Key 调，不用向抖音申请。

出处（2026-11-21 核对）：

- <https://developer.open-douyin.com/docs/resource/zh-CN/developer/join/join-into-developer-platform>
- <https://developer.open-douyin.com/docs/resource/zh-CN/dop/ability/search-management/item-search>

### 常见问题

**调用时要不要提供抖音账号或 Cookie？**

不用，请求头带 `Authorization: Bearer` 和 API Key 就能调，请求体写 `platform`、`action` 和能力参数。不用扫码、维护登录状态，也不用开浏览器。

**怎么收费？失败了收不收钱？有免费额度吗？**

按调用次数计费，每千次 $0.56 起。失败、参数错误和鉴权失败不收费，空结果见上面「价格」；`urls` 传多个链接时每个算一次。试用额度要在控制台领取。价格见 <https://everyinfra.com/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_faq>

**能把抖音接口接进 Claude、Cursor 吗？**

能，远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key，不用装本地程序。Claude、Cursor、ChatGPT、Claude Code 配置见 <https://everyinfra.com/mcp-server/douyin?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=zh_faq>。Agent 能自己搜抖音内容、读评论、查账号。

**用抖音数据要注意哪些合规问题？**

EveryInfra 服务条款要求你自行确保数据用法符合适用法律和相关平台条款，禁止用于违法、侵犯隐私或知识产权，或批量抓取用于骚扰、欺诈等恶意用途。用到昵称、头像等个人信息时，只留业务用得上的字段。

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 5 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search 露营装备 --out videos.csv` | 2026-11-21 09:41 | 10 | $0.008333 |
| `python main.py video "<视频链接>" --out video.json` | 2026-11-21 09:42 | 1 | $0.000556 |
| `python main.py comments "<视频链接>" --out comments.csv` | 2026-11-21 09:42 | 20 | $0.000556 |
| `python main.py user <user_id>` | 2026-11-21 09:42 | 1 | $0.000556 |
| `python main.py posts <user_id> --out posts.csv` | 2026-11-21 09:42 | 23 | $0.000556 |

`video` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "7648208200076573925",
  "text": "我的露营入坑全过程 从露营小白到装备齐全，坑越来越大。你们是不是也正在入坑？\n#露营\n#露营装备 \n#露营入坑 \n#户外…",
  "media_type": "video",
  "like_count": 68086,
  "comment_count": 7465,
  "share_count": 93680,
  "collect_count": 7559,
  "region": "CN",
  "posted_at": "2026-06-06T09:13:59+00:00",
  "title": "我的露营入坑全过程",
  "is_ad": false,
  "duration_sec": 289,
  "duration_seconds": 289
}
```

## English

This repo reads public Douyin data with Python or curl. You can search videos by keyword, read video details and comments, and look up a creator's profile and posts. You need one EveryInfra API key and no platform account or cookie. These 5 capabilities cost $0.56 to $8.33 per 1,000 calls, and failed calls are not charged. All 61 capabilities: <https://everyinfra.com/en/douyin-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_intro>

Also in this repo:

| Platform | What the example reads | Per 1,000 calls | All endpoints |
|---|---|---|---|
| [Kuaishou](kuaishou/) | Search videos by keyword and read video details and comments | $0.81 to $8.00 | [12](https://everyinfra.com/en/kuaishou-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=kuaishou_en_table) |
| [Hongguo Short Drama](hongguo/) | Search short dramas by keyword and read a series' details, the platform's charts, and search suggestions | $1.60 to $16.00 | [20](https://everyinfra.com/en/hongguo-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=hongguo_en_table) |

### Quick start

```bash
git clone https://github.com/everyinfra/douyin-api.git
cd douyin-api
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search 露营装备 --out videos.csv
python main.py video "<video url>" --out video.json
python main.py comments "<video url>" --out comments.csv
python main.py user <user_id>
python main.py posts <user_id> --out posts.csv
```

- Take the video link from the `url` field of a `search` result.
- For `user` and `posts`, use the `author_id` from a `search` result as `user_id`. It is a secUid that starts with MS4w. Nicknames and short numeric Douyin IDs do not work.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"douyin","action":"search","params":{"keyword":"露营装备"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `video`, `comments`, `profile`, and `user_posts` are in [examples/curl.sh](examples/curl.sh).

### Claude and Cursor (MCP)

The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. EveryInfra runs the server, so you install no local program.

Claude Code:

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor and other clients that read `mcp.json` ([examples/mcp.json](examples/mcp.json)):

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Custom connectors in Claude on the web and desktop, and ChatGPT, accept only a URL. Enter <https://api.everyinfra.com/mcp/all>, sign in to EveryInfra when asked, and allow access. You do not need to enter a key. Full steps: <https://everyinfra.com/en/mcp-server/douyin?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_mcp>

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $8.33 |
| `video` | $0.56 |
| `comments` | $0.56 |
| `profile` | $0.56 |
| `user_posts` | $0.56 |

- Billing is per call, about $0.00056 to $0.0083 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results except the ones listed below.
- `comments` also counts as one call when the post has no comments.
- `comments` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.
- Prices for the other 38 available Douyin capabilities are on the platform page: <https://everyinfra.com/en/douyin-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_pricing>

### All endpoints and prices

61 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $8.33 |
| Details | `profile` | $0.56 |
| Posts by user | `user_posts` | $0.56 |
| Video details | `video` | $0.56 |
| Comments | `comments` | $0.56 |
| Comment replies | `comment_replies` | $0.56 |
| Trending | `trending` | $0.56 |
| Transcript | `transcript` | $0.56 |
| Creator search | `creator_search` | $0.56 |
| Creator audience | `creator_audience` | $0.56 |
| Creator growth trend | `creator_trend` | $0.56 |
| Creator benchmark | `creator_benchmark` | $0.56 |
| Xingtu creator search | `xingtu_creator_search` | $0.56 |
| Xingtu creator analytics | `xingtu_creator_analytics` | $0.56 |
| Xingtu creator rate card | `xingtu_rate_card` | $0.56 |
| Xingtu creator rankings | `xingtu_creator_rankings` | $0.56 |
| Product search | `product_search` | $8.00 |
| Shop store products | `shop_products` | $8.00 |
| Product details | `product_detail` | $8.00 |
| Live product search | `live_product_search` | $0.56 |
| Hashtag search | `hashtag_search` | $15.56 |
| Hashtag detail | `hashtag_detail` | $15.56 |
| Trending videos chart | `billboard_video_hot` | $0.81 |
| Low-follower viral videos | `billboard_low_fan_explosion` | $0.81 |
| High completion-rate chart | `billboard_high_completion` | $0.81 |
| Trending searches chart | `billboard_search_hot` | $0.81 |
| Trending account search | `billboard_account_search` | $0.81 |
| Music search | `music_search` | $8.00 |
| Search suggestions | `search_suggest` | $8.00 |
| Billboard rising trends | `billboard_rise_list` | $0.81 |
| Billboard trending challenges | `billboard_challenge_hot` | $0.81 |
| Billboard trending topics | `billboard_topic_hot` | $0.81 |
| Music detail | `music_detail` | $0.81 |
| Xingtu creator conversion | `xingtu_conversion_ability` | $1.60 |
| Xingtu connected-user breakdown | `xingtu_link_structure` | $16.00 |
| Xingtu recommended videos | `xingtu_recommended_videos` | $1.60 |
| Xingtu connected-user sources | `xingtu_touch_distribution` | $16.00 |
| Xingtu video performance | `xingtu_video_performance` | $16.00 |
| Posts in bulk | `posts_batch` | $0.56 |
| Profiles in bulk | `profiles_batch` | $0.56 |
| Media download links | `media_links` | $0.56 |
| Related posts | `related_posts` | $0.56 |
| Post metrics history | `post_history` | $0.79 |
| Posts using a track | `music_posts` | $0.79 |
| Link recognition | `resolve_links` | $0.79 |
| Trending history | `trending_history` | $0.79 |
| Account collections | `user_mixes` | $0.79 |
| Collection posts | `mix_posts` | $0.79 |
| Account overview | `user_overview` | $1.60 |
| Live room | `live_room` | $0.79 |
| News feed | `feed` | $0.56 |
| Short-drama channel | `series_feed` | $0.56 |
| Short-drama episodes | `series_posts` | $0.79 |
| Account short dramas | `user_series` | $0.79 |
| On-screen video comments | `danmaku` | $0.56 |
| Broadcast viewer ranking | `live_viewers` | $0.56 |
| Short-drama details | `series_detail` | $0.79 |
| Collection details | `mix_detail` | $0.56 |
| Broadcast details | `live_session` | $0.79 |
| User live status | `user_live` | $0.79 |
| Profile by numeric ID | `profile_by_id` | $0.56 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/douyin-api?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_all>

### Fields

These are the fields that the 5 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `media_type` | Media type: video, or image for image posts. |
| `video_url` | Video playback URL (signed, expires; download promptly if you need to keep it). |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Shares. null means not disclosed, not 0. |
| `collect_count` | Saves or favorites. null means not disclosed, not 0. |
| `author_name` | Author's display name. |
| `author_id` | Author's unique ID on the platform. |
| `author_uid` | Numeric user ID of the author (on comments, of the commenter). author_id is the secUid; both identify the same person. |
| `author_bio` | The author's profile bio (search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows). |
| `video_width` | Video frame width in pixels. |
| `video_height` | Video frame height in pixels. |
| `author_avatar_url` | Author avatar image URL: the creator on search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows, the host on live_room, the commenter on comments rows. |
| `cover_image_url` | Cover image URL: the cover of a video or image post on search, user_posts, posts_batch, related_posts, mix_posts, music_posts and media_links rows; the music cover on music_search and music_detail; the topic image on billboard_topic_hot; the collection cover on user_mixes; the room cover on live_room. |
| `author_follower_count` | Author's follower count. null means not disclosed. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_sec` | Video length in seconds. |
| `hashtags` | Hashtags in the text, in order of appearance; absent when there are none. |
| `hashtag_ids` | List of hashtag IDs of the post, in the same order as hashtags, one to one (search / user_posts / video). |
| `search_rank` | Position in this keyword search result, starting at 1: a product_search row is a product, a search row is a post, a hashtag_search row is a hashtag. |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |
| `image_urls` | Array of image links in the platform's display order; absent when there are no images. |

All parameters and fields: <https://everyinfra.com/en/douyin-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_fields_search>

#### `video` (video details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `media_type` | Media type: video, or image for image posts. |
| `video_url` | Video playback URL (signed, expires; download promptly if you need to keep it). |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Shares. null means not disclosed, not 0. |
| `collect_count` | Saves or favorites. null means not disclosed, not 0. |
| `author_name` | Author's display name. |
| `author_id` | Author's unique ID on the platform. |
| `author_douyin_id` | The author's Douyin ID. |
| `author_avatar_url` | Author avatar image URL: the creator on search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows, the host on live_room, the commenter on comments rows. |
| `cover_image_url` | Cover image URL: the cover of a video or image post on search, user_posts, posts_batch, related_posts, mix_posts, music_posts and media_links rows; the music cover on music_search and music_detail; the topic image on billboard_topic_hot; the collection cover on user_mixes; the room cover on live_room. |
| `author_follower_count` | Author's follower count. null means not disclosed. |
| `region` | Region. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `author_uid` | Numeric user ID of the author (on comments, of the commenter). author_id is the secUid; both identify the same person. |
| `author_is_verified` | Whether the author is verified (search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows; on live_room, whether the host is; on comments rows, whether the commenter is). |
| `author_bio` | The author's profile bio (search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows). |
| `author_like_count` | Total likes the author's profile has received (search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts / transcript). |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `music` | Background track: id, title, author, is_original (original sound or not), duration_sec, cover_url and play_url (audio link, may expire). |
| `is_pinned` | Whether the item is pinned (post rows: pinned on the author's profile; trending: pinned on the board; comment rows: a comment the author pinned). |
| `is_ad` | Whether the post is an ad. |
| `video_tags` | Content category tags Douyin assigned to the post (for example food or store visit). |
| `video_width` | Video frame width in pixels. |
| `video_height` | Video frame height in pixels. |
| `video_resolution` | Video quality tier as Douyin labels it (for example 720p). |
| `animated_cover_url` | Animated cover link. |
| `hashtag_ids` | List of hashtag IDs of the post, in the same order as hashtags, one to one (search / user_posts / video). |
| `video_bitrates` | Play URLs for each quality: [{quality (quality name), bitrate (bitrate, bps), fps, is_h265 (whether encoded in H.265), width, height (pixels), url}]. |
| `download_url` | Download URL of the post's video (signed, expires). |
| `has_watermark` | Watermark flag the platform sets on this post's video file (true means watermarked). |
| `video_url_expires_at` | Time at which the play and download URLs expire (ISO 8601, UTC); fetch them again after that. |
| `permissions` | Permissions the author set on the post: can_comment (comments allowed), can_download (download allowed), can_duet (duet allowed), can_stitch (stitch allowed), can_share (sharing allowed), can_repost (repost allowed), can_save (saving allowed); only items the platform provided are included. |
| `duration_sec` | Video length in seconds. |
| `hashtags` | Hashtags in the text, in order of appearance; absent when there are none. |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |

All parameters and fields: <https://everyinfra.com/en/douyin-api/video?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_fields_video>

#### `comments` (comments)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `reply_count` | Replies, usually replies to a comment. null means not disclosed. |
| `author_name` | Author's display name. |
| `author_id` | Author's unique ID on the platform. |
| `author_douyin_id` | The author's Douyin ID. |
| `author_avatar_url` | Author avatar image URL: the creator on search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows, the host on live_room, the commenter on comments rows. |
| `author_uid` | Numeric user ID of the author (on comments, of the commenter). author_id is the secUid; both identify the same person. |
| `author_is_verified` | Whether the author is verified (search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows; on live_room, whether the host is; on comments rows, whether the commenter is). |
| `ip_location` | IP region Douyin displays (set by the platform, not entered by the user). |
| `liked_by_author` | Whether the video's author liked the comment; comments the author liked tend to carry more weight. |
| `is_pinned` | Whether the item is pinned (post rows: pinned on the author's profile; trending: pinned on the board; comment rows: a comment the author pinned). |
| `is_hot` | Whether the comment carries Douyin's hot-comment badge (comments). |
| `is_reply` | Whether the row is a reply. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `video_id` | ID of the video: on comments, the video the comment belongs to; on post_history, the video you asked about. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `images` | Array of image links in the platform's display order; absent when there are no images. |
| `sticker_url` | Link to the sticker image in the comment (`comments`); absent when the comment has no sticker. |

All parameters and fields: <https://everyinfra.com/en/douyin-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_fields_comments>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `user_id` | User's unique ID on the platform. |
| `douyin_id` | Douyin ID: the searchable ID the account holder chooses. |
| `nickname` | Display name of the account. |
| `bio` | Profile bio written by the account; may contain line breaks and emoji. |
| `url` | Link to the record on the platform. |
| `follower_count` | Followers. null means not disclosed, not 0. |
| `following_count` | Accounts followed. null means not disclosed, not 0. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `video_count` | Video count: the account's videos on profile, profiles_batch, user_overview and billboard_account_search, videos related to the entry on trending. |
| `gender` | Gender as shown on the account. |
| `ip_location` | IP region Douyin displays (set by the platform, not entered by the user). |
| `is_verified` | Whether the platform verified the account. null means it cannot be determined. |
| `avatar_url` | Avatar image link. |
| `uid` | Numeric user ID (profile / creator_search). user_id is the secUid; both identify the same account. |
| `background_image_url` | Profile background image link. |
| `is_live` | Whether the account (profile, creator_search) or the room (live_room) was live at the moment of the call; a point-in-time state. |
| `age` | Age of the account owner (profile; present only when made public). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/douyin-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_fields_profile>

#### `user_posts` (user content)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `media_type` | Media type: video, or image for image posts. |
| `video_url` | Video playback URL (signed, expires; download promptly if you need to keep it). |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Shares. null means not disclosed, not 0. |
| `collect_count` | Saves or favorites. null means not disclosed, not 0. |
| `author_name` | Author's display name. |
| `author_id` | Author's unique ID on the platform. |
| `author_avatar_url` | Author avatar image URL: the creator on search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows, the host on live_room, the commenter on comments rows. |
| `author_is_verified` | Whether the author is verified (search / user_posts / video / posts_batch / related_posts / mix_posts / music_posts rows; on live_room, whether the host is; on comments rows, whether the commenter is). |
| `cover_image_url` | Cover image URL: the cover of a video or image post on search, user_posts, posts_batch, related_posts, mix_posts, music_posts and media_links rows; the music cover on music_search and music_detail; the topic image on billboard_topic_hot; the collection cover on user_mixes; the room cover on live_room. |
| `video_width` | Video frame width in pixels. |
| `video_height` | Video frame height in pixels. |
| `video_bitrates` | Play URLs for each quality: [{quality (quality name), bitrate (bitrate, bps), fps, is_h265 (whether encoded in H.265), width, height (pixels), url}]. |
| `has_watermark` | Watermark flag the platform sets on this post's video file (true means watermarked). |
| `duration_sec` | Video length in seconds. |
| `hashtags` | Hashtags in the text, in order of appearance; absent when there are none. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `music` | Background track: id, title, author, is_original (original sound or not), duration_sec, cover_url and play_url (audio link, may expire). |
| `is_deleted` | True when the video has been deleted; present only when Douyin reports it on the row. |
| `is_private` | True when the video is visible only to its author (private); present only when Douyin reports it on the row. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |

All parameters and fields: <https://everyinfra.com/en/douyin-api/user_posts?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_fields_user_posts>

### Douyin open platform vs. this API

Douyin has an official open platform for mainland China entities and real-name individuals, who must pass identity verification. Keyword video search needs a beta application and a capability application, is open only to launched apps with an established user base, and defaults to 1,000 calls a day. The video list endpoint returns only the authorizing account's own videos. EveryInfra reads public content with one API key, without applying to Douyin.

Sources (checked 2026-11-21):

- <https://developer.open-douyin.com/docs/resource/zh-CN/developer/join/join-into-developer-platform>
- <https://developer.open-douyin.com/docs/resource/zh-CN/dop/ability/search-management/item-search>

### FAQ

**Do I need a Douyin account or cookie to call the API?**

No. Send the `Authorization: Bearer` header with your API key. The request body holds `platform`, `action`, and the capability parameters. You do not scan a QR code, keep a login session, or open a browser.

**How much does it cost? Are failed calls charged? Is there a free allowance?**

Billing is per call, from $0.56 per 1,000 calls. Failed calls, parameter errors, and authentication failures are not charged. For empty results, see Price above. When `urls` holds several links, each link counts as one call. Trial credit can be claimed in the console. Prices: <https://everyinfra.com/en/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_faq>

**Can I connect the Douyin API to Claude or Cursor?**

Yes. The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. You install no local program. Setup for Claude, Cursor, ChatGPT, and Claude Code: <https://everyinfra.com/en/mcp-server/douyin?utm_source=github&utm_medium=example_repo&utm_campaign=douyin-api&utm_content=en_faq>. An agent can then search Douyin content, read comments, and look up accounts by itself.

**What legal points apply when I use Douyin data?**

The EveryInfra Terms of Service require you to make sure your use of the data follows applicable law and the terms of the relevant platform. Do not use the data for anything illegal or anything that violates privacy or intellectual property rights. Do not use bulk scraping for harassment, fraud, or other abuse. When you use personal information such as nicknames and avatars, keep only the fields your business needs.

### Tested

Before release, we ran the 5 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search 露营装备 --out videos.csv` | 2026-11-21 09:41 | 10 | $0.008333 |
| `python main.py video "<video url>" --out video.json` | 2026-11-21 09:42 | 1 | $0.000556 |
| `python main.py comments "<video url>" --out comments.csv` | 2026-11-21 09:42 | 20 | $0.000556 |
| `python main.py user <user_id>` | 2026-11-21 09:42 | 1 | $0.000556 |
| `python main.py posts <user_id> --out posts.csv` | 2026-11-21 09:42 | 23 | $0.000556 |

## Updates

One data API test like the ones above, every day on Telegram: [t.me/everyinfra](https://t.me/everyinfra)

每天一条数据接口实测，发在 Telegram 频道：[t.me/everyinfra](https://t.me/everyinfra)

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com)
<!-- /company-info -->

## License

MIT
