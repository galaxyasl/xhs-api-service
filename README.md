<div align="center">

# Galaxy API · 小红书与短视频数据 API

<p>通过统一的 HTTP API 获取公开内容、评论、用户、商品和达人数据，减少账号、Cookie、代理以及平台风控适配的维护成本。</p>

<p>
  <a href="https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service"><img src="https://img.shields.io/badge/API_文档-0969da?style=for-the-badge" alt="API 文档"></a>
  <a href="https://galaxysapi.com/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service"><img src="https://img.shields.io/badge/服务主页-24292f?style=for-the-badge" alt="服务主页"></a>
  <a href="https://t.me/luckfezx"><img src="https://img.shields.io/badge/Telegram-@luckfezx-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram @luckfezx"></a>
</p>

</div>

## 这项服务解决什么问题

自己维护社交平台数据采集，通常需要处理账号状态、Cookie、代理、签名和平台策略变化。Galaxy API 将这些工作封装在服务端，调用方只需要使用 API Key，通过标准 HTTP 请求获取数据。

它适合以下场景：

- 内容运营和竞品研究
- 品牌口碑与评论分析
- 电商选品和商品研究
- 达人筛选与投放评估
- 数据看板、内部工具和批量处理脚本
- 需要结构化中文内容数据的研发团队

## 接口能力

### 小红书 App

笔记详情、视频笔记详情、关键词搜索、一级评论、二级评论、用户信息、用户作品列表、话题标签笔记。

### 小红书 Web

笔记详情、笔记搜索、用户搜索、关联词搜索、一级评论、二级评论、达人商品笔记、商品详情、`xsec_token` 更新。

### rNote App

图文和视频详情、笔记搜索、用户搜索、用户作品、用户收藏、一级评论、二级评论、商品搜索、商品详情、商品评论、话题详情、话题笔记。

### 抖音 App

视频详情、视频评论、视频二级评论、用户信息、用户作品列表、综合搜索。

### 小红书蒲公英

作者信息、作者数据表现、作者成长表现、作者笔记列表、作者推广成本、达人列表、核心指标、数据概览、粉丝增长、粉丝标签、蒲公英笔记详情。

> 接口名称、参数、分页方式、返回字段和错误码以 [API 文档](https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service) 为准。

## 快速开始

### 1. 准备 API Key

在服务端获取 API Key，并放入环境变量。不要把密钥提交到代码仓库或写入前端代码。

```bash
export GALAXY_AUTH_KEY='YOUR_AUTH_KEY'
```

### 2. 发起第一次请求

下面以获取小红书笔记详情为例：

```bash
curl -G 'https://api.galaxysapi.com/api/get_note_detail' \
  -H "Authorization: ${GALAXY_AUTH_KEY}" \
  --data-urlencode 'note_id=NOTE_ID'
```

### 3. 在 Python 中调用

```python
import os
import requests

response = requests.get(
    "https://api.galaxysapi.com/api/get_note_detail",
    headers={"Authorization": os.environ["GALAXY_AUTH_KEY"]},
    params={"note_id": "NOTE_ID"},
    timeout=30,
)

response.raise_for_status()
print(response.json())
```

更多请求方式和参数示例请查看 [API 文档](https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service)。

## 接入建议

- 为每次请求设置合理的超时时间
- 对网络错误和限流响应采用退避重试，避免无间隔重试
- 对笔记详情、用户资料等重复查询做好缓存
- 批量任务记录请求参数、响应状态和失败原因，便于补偿
- 先用少量数据验证字段，再扩大并发和采集范围
- 将 API Key 放在服务端环境变量或密钥管理系统中

## 常见问题

<details>
<summary><strong>需要自己准备账号、Cookie 或代理吗？</strong></summary>

不需要自行维护这些采集基础设施。服务通过 API 提供数据，具体可用接口和调用限制以文档及服务端返回为准。

</details>

<details>
<summary><strong>完整接口列表在哪里？</strong></summary>

请访问 [API 文档](https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service)，其中包含接口参数、请求方式、返回示例和错误说明。

</details>

<details>
<summary><strong>数据使用时需要注意什么？</strong></summary>

请只在有权使用的范围内处理公开可见数据，遵守目标平台规则及相关法律法规，不得用于侵犯个人隐私、骚扰他人或其他非法用途。

</details>

## 联系方式

- Telegram：[[@luckfezx](https://t.me/luckfezx)]
- API 文档：[api.galaxysapi.com/doc](https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service)
- 服务主页：[galaxysapi.com](https://galaxysapi.com/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service)

---

最后更新：2026-12-30
