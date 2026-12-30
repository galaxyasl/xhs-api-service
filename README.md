<div align="center">

# 小红书数据接口，小红书API，自媒体数据获取，小红书爬虫服务

### 小红书、抖音等平台的数据 API 服务，源头资源，价格低廉，无中间商赚差价。

无需自行维护账号、Cookie、代理或处理复杂的风控与加密逻辑，通过标准 HTTP API 即可获取数据。

</div>

<p align="center">
  <a href="https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service"><img src="https://img.shields.io/badge/API_文档-0969da?style=for-the-badge" alt="API 文档"></a>
  <a href="https://t.me/luckfezx"><img src="https://img.shields.io/badge/Telegram_@luckfezx-24292f?style=for-the-badge" alt="Telegram @luckfezx"></a>
</p>

<p align="center">
  <a href="#services">接口服务</a> ·
  <a href="#examples">调用示例</a> ·
  <a href="#contact">联系方式</a>
</p>

<a id="services"></a>

## 接口服务

### 小红书 App

| 接口名称 | 说明 |
| :-- | :-- |
| 笔记搜索 V1 | 按关键词搜索图文、视频或直播笔记，支持排序和筛选 |
| 一级评论 V1 | 获取笔记一级评论，支持排序和翻页 |
| 二级评论 V1 | 获取指定一级评论下的回复 |
| 笔记详情 V1 | 获取图文或视频笔记详情 |
| 用户信息 V1 | 获取小红书用户公开资料 |
| 用户作品列表 V1 | 获取用户发布的笔记列表 |
| 用户搜索 V1 | 按关键词搜索用户 |
| 用户粉丝列表 V1 | 获取用户粉丝列表 |
| 用户关注列表 V1 | 获取用户关注列表 |
| 搜索联想词 V1 | 获取搜索框联想词 |
| 笔记投放信息 V1 | 获取笔记的投放或关联信息 |
| 商品搜索 V1 | 搜索小红书商品 |
| 商品详情 V1 | 获取商品详情 |
| 商品评论 V1 | 获取商品评论 |
| 视频笔记详情 | 获取视频笔记详情和视频资源信息 |
| 更新 `xsec_token` | 获取笔记当前可用的 `xsec_token` 及带令牌链接 |
| 话题标签笔记 | 获取指定话题下的笔记列表 |
| 笔记详情（兼容） | 兼容旧版笔记详情调用 |
| 用户信息（兼容） | 兼容旧版用户信息调用 |
| 用户作品列表（兼容） | 兼容旧版用户作品列表调用 |
| 笔记搜索（兼容） | 兼容旧版笔记搜索调用 |
| 一级评论（兼容） | 兼容旧版一级评论调用 |
| 二级评论（兼容） | 兼容旧版二级评论调用 |

### 小红书 Web

| 接口名称 | 说明 |
| :-- | :-- |
| 笔记详情 | 获取 Web 端笔记详情 |
| 红薯号转用户 ID | 将小红书号转换为用户 ID |
| 用户搜索 | 搜索小红书用户 |
| 笔记搜索 | 搜索公开笔记，支持类型、排序和时间筛选 |
| 搜索联想词 | 获取 Web 搜索框联想词 |
| 一级评论 | 获取笔记一级评论 |
| 二级评论 | 获取指定一级评论的回复 |
| 用户发帖 | 获取用户在 Web 端发布的笔记 |
| 首页推荐 | 获取小红书 Web 首页推荐流 |
| 达人商品笔记列表 | 获取指定达人的商品笔记 |
| 商品详情 | 通过商品 ID 或商品短链获取商品详情 |

### rNote App

| 接口能力 | 说明 |
| :-- | :-- |
| **图文 / 视频详情** | 获取不同类型的笔记详情 |
| **笔记 / 用户搜索** | 搜索笔记或用户 |
| **用户作品 / 收藏** | 获取用户公开作品或收藏 |
| **评论 / 二级评论** | 获取笔记评论数据 |
| **商品搜索 / 详情 / 评论** | 获取公开电商数据 |
| **话题详情 / 话题笔记** | 获取话题及其笔记列表 |

### 抖音 App

| 接口能力 | 说明 |
| :-- | :-- |
| **视频详情** | 获取公开视频信息 |
| **视频评论** | 获取视频一级评论 |
| **视频二级评论** | 获取评论回复 |
| **用户信息** | 获取用户公开资料 |
| **用户作品列表** | 获取用户公开视频列表 |
| **综合搜索** | 搜索公开视频与相关内容 |

### 小红书蒲公英

| 接口名称 | 说明 |
| :-- | :-- |
| 作者信息 | 获取作者基础资料 |
| 作者数据表现 | 获取作者内容和商业数据表现 |
| 作者成长表现 | 获取作者成长趋势 |
| 作者笔记列表 | 获取作者笔记列表 |
| 作者推广成本 | 获取作者推广成本参考数据 |
| 达人列表 | 按条件查询蒲公英达人 |
| 核心指标 | 获取账号核心指标 |
| 数据概览 | 获取账号数据概览 |
| 粉丝增长 | 获取粉丝增长数据 |
| 粉丝标签 | 获取粉丝标签分布 |
| 笔记详情 | 获取蒲公英笔记详情 |
| 笔记搜索 | 搜索蒲公英笔记 |
| 评论列表 | 获取蒲公英笔记评论 |
| 批量笔记详情 | 批量获取笔记详情 |
| 直播概览 | 获取作者直播概览 |
| 直播商业转化 | 获取直播商业转化数据 |
| 直播投入 | 获取直播场次、时长和投入相关数据 |
| 直播感知 | 获取直播互动和观众反馈数据 |
| 直播粉丝购买 | 获取直播粉丝购买数据 |
| 直播场次明细 | 获取直播场次明细 |

> [!TIP]
> 完整参数、请求方式和返回示例请查看 [API 文档](https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service)。

<a id="examples"></a>

## 调用示例

**cURL**

```bash
curl -G 'https://api.galaxysapi.com/api/get_note_detail' \
  -H 'Authorization: YOUR_AUTH_KEY' \
  --data-urlencode 'note_id=NOTE_ID'
```

**Python**

```python
import requests

response = requests.get(
    "https://api.galaxysapi.com/api/get_note_detail",
    headers={"Authorization": "YOUR_AUTH_KEY"},
    params={"note_id": "NOTE_ID"},
    timeout=30,
)

print(response.json())
```

<a id="contact"></a>

## 联系方式

<p align="center">
  <a href="https://t.me/luckfezx"><img src="https://img.shields.io/badge/Telegram-@luckfezx-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram @luckfezx"></a>
</p>

> [!IMPORTANT]
> 请在遵守目标平台规则及相关法律法规的前提下使用本服务，不得用于侵犯个人隐私或其他非法用途。

---

最后更新：2026-12-30
