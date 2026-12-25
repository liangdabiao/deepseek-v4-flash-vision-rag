# DeepSeek Vision API 实测笔记

模型 `deepseek-flash`（展示名 DeepSeek-V4.1-Flash，2026-12 为 V4.1-Flash-1214），
base_url `https://api.deepseek.com`，OpenAI 兼容。
于 2026-12-25 在 `deepseek-flash` 上复测；修改 `ds_client.py` 前务必先读本文。

> 模型名只写 `deepseek-flash`。旧名 `deepseek-v4-flash`、`deepseek-v4-flash-vision-exp`
> 官方已下线，只保留兼容路由（请求会被转到 V4.1-Flash 并按 Flash 计费）。

## 模型规格（GET /models）

| 项 | 值 |
|---|---|
| id | `deepseek-flash` |
| 上下文窗口 | 1,048,576（1M） |
| 单次输出上限（max_tokens） | 393,216（384K） |
| 输入模态 | text + image |
| 思考模式 | 支持；默认开启，effort 默认 high |
| effort 档位 | low / high / max（顶层参数 `reasoning_effort`） |

## 关键坑（都踩过）

### 1. 默认是思考模式，reasoning 计入 max_tokens
- 不关思考时，`completion_tokens` 包含 reasoning tokens；实测 `max_tokens=20`
  会在推理中途被截断，content 为空、`finish_reason=length`，不报错。
- **关闭思考**：`extra_body={"thinking": {"type": "disabled"}}`，实测生效
  （`reasoning_tokens=0`，直接出答案）。
- **思考强度**：`reasoning_effort="low" | "high" | "max"`（顶层参数，默认 high）；
  开思考的调用（深读问答）`max_tokens` 必须给足（本项目用 16384）。
- 思考模式下 `temperature` / `presence_penalty` / `frequency_penalty` 不生效
  （传了也被忽略）；`ds_client.chat()` 只在关思考时传 temperature。

### 2. 空内容概率性出现
即使不用 JSON Output 也可能偶发空 content。`ds_client.chat()` 已内置重试
（指数退避 + 抖动），不要绕过它直接调 OpenAI SDK。

### 3. JSON Output
- `response_format={"type": "json_object"}`，system/user prompt 中必须含 "json"
  字样并给出格式示例（本项目所有 system prompt 已满足）。
- 与关闭思考可正常共用（实测）。
- 解析仍可能带围栏/尾逗号/None，用 `ds_client.parse_json_lenient()`。

### 4. 图片 token 与限制（2026-12 实测）
| 项 | 值 |
|---|---|
| 单图 token | 按像素面积计：≈ 宽×高 / 1600，封顶约 **1000** |
| 实测参考 | 640×360≈180｜960×540≈310｜1280×720≈580｜1920×1080≈970｜1240×1754(150dpi A4)≈1000｜≥1600×1200≈1000 |
| `detail="low"` | 约 190 token，但小字/细节明显变糊（实测把 "BIG 42" 读成 "COM 02"）→ **禁用** |
| 多图 | 按张数线性叠加（2 张 1600×1200 实测 2014 prompt token） |
| 单请求图片数 | 600 张 |
| 15+ 图/请求时 | 单边最长 **4096px**（实测 15 张 4300px 报 400；故渲染钳制在 3600px） |
| base64 内联 | 计入 48MiB 请求体，单图 ≤32MiB |
| Files API file_id | 单图 ≤64MiB，请求总限 200MiB |

### 5. Files API
- 上传：`client.files.create(file=f, purpose="user_data")` → `file-api-...`
- 引用：content 块 `{"type": "file", "file_id": "..."}`，可与 text 块交错排列
  （本项目用 `[第N页]` 文本标签 + file 块交错，实测有效，页码不乱）。
- openai SDK 的 `files.create()` **不接受 `expires_after`**（会 TypeError），
  文件默认永久有效；配额 25GiB / 10000 个文件，足够。
- `files.retrieve(fid)` 可校验存在性（免费、不耗 token）——ask.py 用它做失效重传。

## 设计决策（为什么这样做）

- **批量单请求**（25 页/请求）而非逐页调用：150dpi 页图 ≈1000 token/页，25 页
  ≈2.5 万 image token，1M 上下文远在配额内；比 PageIndex 的上百次小调用快一个
  数量级、便宜且稳。
- **思考双模式**：批量结构化抽取关思考（快/省/稳），最终深度回答开思考（质量，effort 默认 high）。
- **页码来自渲染**：每页图像由物理页码渲染而来并打上 `[第N页]` 标签，天然精确，
  不需要 PageIndex 那套"LLM 猜页码 → 验证 → 修复"循环。
- **成本**：官方输入价高峰 2 元 / 百万 token（空闲 1 元；缓存命中 0.02~0.04 元），
  120 页建索引 ≈12 万 token ≈0.24 元（高峰），一次提问 ≈2~2.5 万 token ≈0.05 元。
