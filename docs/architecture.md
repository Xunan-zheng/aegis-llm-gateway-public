# 架构与边界

## 目标

在同一个仓库里放两件事：

1. **LLM 应用实验台**：流式聊天、结构化抽取、Agent 工具调用、RAG。
2. **安全网关**：模型请求先经过认证、防护、路由、审计，再发往上游。

网关回答三个工程问题：

- 请求是谁发的、还能发多少（认证 / 配额）
- 请求和回复是否安全（输入防护 / 流式输出脱敏）
- 出问题时能否复盘（审计 / 用量）

## 请求生命周期

```
client
  |  Authorization: Bearer sk-gw-...
  v
Caddy (TLS, security headers)
  |
  v
FastAPI gateway (127.0.0.1:8001)
  |
  +-- 1. authenticate(key)        SQLite api_keys, SHA-256 hash
  +-- 2. consume quota            per-key daily + global daily
  +-- 3. input guard              injection / secret / PII / encoding
  +-- 3b. judge (optional)        review findings only; default off
  +-- 4. upstream                 DeepSeek | Ollama | vLLM | mock
  +-- 5. output guard             redact secrets/PII/canary, streaming safe
  +-- 6. audit                    SQLite audit_log + usage_daily
  |
  v
OpenAI-compatible SSE or JSON
```

## 模块

| 路径 | 职责 |
|---|---|
| `app/` | 四链路实验台；网关复用其中的 provider 抽象 |
| `gateway/config.py` | `GATEWAY_*` 环境变量 |
| `gateway/store.py` | SQLite：API key、日配额、审计、用量 |
| `gateway/guards/` | 规则、敏感信息识别、编码归一化、流式脱敏 |
| `gateway/upstream.py` | 把 `LLMClient` 包成网关上游 |
| `gateway/judge.py` | 二阶段判官原型（默认关闭） |
| `gateway/main.py` | OpenAI 兼容 `/v1/chat/completions` |
| `gateway/admin.py` | 建 key、列表、吊销、查用量 |
| `tests/test_gateway_*` | 网关离线测试，全部走 mock 上游 |

## 威胁模型（OWASP LLM Top 10 映射）

| 风险 | 当前措施 | 状态 |
|---|---|---|
| LLM01 Prompt Injection | 规则、NFKC/零宽/base64 归一化、编码绕过检测 | 规则层已完成；判官原型可选 |
| LLM02 Sensitive Information Disclosure | 输入/输出 PII 与密钥识别、掩码 | 规则层已完成 |
| LLM06 Excessive Agency | 工具白名单、参数校验、高危操作确认 | 待做 |
| LLM07 System Prompt Leakage | canary 输出检测 | 检测完成；注入待接入 |
| LLM10 Unbounded Consumption | per-key 配额、全局日限额、max_tokens 上限 | 基础版完成 |

## 数据与隐私

- 默认**不存原文**：审计只存 prompt 的 SHA-256 和可选的前 200 字符预览。
- API key 只存 SHA-256；明文只在创建时显示一次。
- 被拦截的请求也计入用量，避免用拦截请求做无限探测。
- 日志、数据库、`.env` 都不进入 git。
- 可选 LLM 判官会把**掩码后的** prompt 发给 judge provider；敏感部署应使用本地判官。

## 费用边界

- 网关 key `sk-gw-...` 只用于认证、配额、审计，不是模型 key，也不产生计费。
- 上游模型和可选判官都使用部署实例 `.env` 中的 provider key，费用由部署者承担。
- 当前不支持 BYOK / 多租户 hosted。

## 非目标（当前阶段）

- 不做模型训练/微调；GPU 只用于按小时验证 vLLM 部署。
- 不做通用 WAF；只处理 LLM 请求语义层的风险。
- 不追求零误报；先量化误报，再决定拦截还是标记。
- 不做独立网站/控制台。

## 后续迭代

- 已完成：规则、NFKC/零宽/base64 归一化、流式脱敏边界、红队离线评测。
- 下一步：复核队列、控制台/指标、Agent 工具护栏、RAG 间接注入、vLLM provider。
