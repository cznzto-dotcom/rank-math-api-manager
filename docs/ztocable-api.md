# ZTO Cable 自定义 Polylang 翻译 API

来源：Plugin `Polylang API Translation Linker (Extended, Safe)` v1.3
Base: `https://www.ztocable.com/wp-json/ztocable/v1`

## 认证

所有写操作需要 Application Password（Basic Auth），读操作视 Polylang 权限而定。

## 端点

### 1. 链接翻译（安全合并）

```
POST /ztocable/v1/link-translations
```

关联多个语言的翻译。安全合并：保留已有翻译，仅覆盖/新增传入的语言映射。

**Body (JSON):**

```json
{
  "object_type": "post",
  "base_id": 2568,
  "translations": {
    "en": 2568,
    "zh": 30170
  }
}
```

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| object_type | string | 否 | `post`（默认）或 `term` |
| base_id | int | post 时必需 | 基准对象 ID |
| translations | object | 是 | `{ "语言slug": ID }` 映射 |
| taxonomy | string | term 时必需 | 分类法名称，如 `category` |

**成功响应:**

```json
{
  "success": true,
  "translations": {
    "en": { "id": 2568, "url": "...", "post_type": "page", "title": "Home", "status": "publish", "lang": "en" },
    "zh": { "id": 30170, "url": "...", "post_type": "page", "title": "首页", "status": "draft", "lang": "zh" }
  }
}
```

### 2. 获取单个翻译 ID

```
GET /ztocable/v1/get-translation?id=2568&lang=zh&type=post
```

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| id | int | 是 | 源对象 ID |
| lang | string | 是 | 目标语言 slug |
| type | string | 否 | `post`（默认）或 `term` |

**响应:**

```json
{ "translated_id": 30170 }
```

若未找到翻译则 `translated_id: null`。

### 3. 获取所有翻译

```
GET /ztocable/v1/get-all-translations?id=2568&type=post
```

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| id | int | 是 | 对象 ID |
| type | string | 否 | `post`（默认）或 `term` |
| taxonomy | string | term 时必需 | 分类法名称 |

**响应:**

```json
{
  "translations": {
    "en": { "id": 2568, "url": "...", "title": "Home", "lang": "en" },
    "zh": { "id": 30170, "url": "...", "title": "首页", "lang": "zh" },
    "es": { "id": 20396, "url": "...", "title": "Inicio", "lang": "es" }
  }
}
```

### 4. 按 URL 获取翻译

```
GET /ztocable/v1/get-translation-by-url?url=https://www.ztocable.com/&lang=zh
```

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| url | string | 是 | 完整 URL |
| lang | string | 是 | 目标语言 slug |

先尝试匹配 post/page，再尝试 term slug。

### 5. 批量获取翻译

```
POST /ztocable/v1/get-all-translations-batch
```

**Body (JSON):**

```json
{
  "items": [
    { "id": 2568, "type": "post" },
    { "id": 2353, "type": "post" },
    { "id": 42, "type": "term", "taxonomy": "category" }
  ]
}
```

返回以 ID 为 key 的结果对象，带 10 秒缓存。

## 语言 slug 参考

| 语言 | slug | locale |
|------|------|--------|
| English | en | en_US |
| 中文 | zh | zh_CN |
| Español | es | es_ES |
| Русский | ru | ru_RU |
