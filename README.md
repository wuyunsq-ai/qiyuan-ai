<div align="center">

<img src="assets/banner.svg" alt="启元 QIYUAN — 雾韵社区自研大模型" width="100%">

<br><br>

<strong>启元（QIYUAN）</strong> · 雾韵社区自研大模型

<a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-3.8.1-a8322a?style=flat-square" alt="version"></a>
<a href="docs/EVAL.md"><img src="https://img.shields.io/badge/eval-236%2F240%20%C2%B7%2098.3%25-3f6b4f?style=flat-square" alt="eval"></a>
<a href="docs/ARCHITECTURE.md"><img src="https://img.shields.io/badge/PHP-8.2-777bb4?style=flat-square&logo=php&logoColor=white" alt="php"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1c1b18?style=flat-square" alt="license"></a>

<br>

<a href="https://chat.wuyunsq.top">在线体验</a> ·
<a href="https://platform.wuyunsq.top">开发者平台</a> ·
<a href="docs/ARCHITECTURE.md">架构设计</a> ·
<a href="docs/EVAL.md">评测报告</a>

</div>

---

## 这是什么

启元是雾韵社区自研的大模型，对外只有一个口径：**雾韵社区研发团队开发，v3.8.1，分 Flash 与 Pro 两档**。

这个仓库不是模型权重，也不是又一份"框架 + 示例代码"的脚手架。它记录的是**把模型接进真实产品之后，为了让答案真的能用而写下的那部分工程**：流式输出怎么不丢、上下文怎么不爆、生成的前端代码怎么判断"跑不跑得起来"、有人来套系统提示词怎么办。

线上的数据可以对照：**1589 个会话、3518 条消息、93 条闭环案例**（其中 61 条质量分 ≥ 78，可被检索注入）。

> 验收标准是「跑得通」，不是「像那么回事」。

## 六件事

| | 能力 | 解决的真实问题 |
|---|---|---|
| **01** | [流式增量落库](docs/ARCHITECTURE.md#一流式增量落库) | 用户刷新、切网、进程被杀，答案不该整条消失。占位行 + 节流 UPDATE + 收尾补全，断开后照样写完并落库 |
| **02** | [分层记忆](docs/ARCHITECTURE.md#二分层记忆) | 把 1M 上下文硬塞进去既贵又差。L0 系统提示 / L1 结构化档案 / L2 片段检索 / L3 最近原文，按需拼装 |
| **03** | [案例库 RAG](docs/ARCHITECTURE.md#三案例库-rag) | 向量 + bigram 词法 RRF 融合，注入 2 条成功闭环当动态少样本；向量服务挂了自动降级纯词法，不拖慢主链路 |
| **04** | [双通道执行](docs/ARCHITECTURE.md#四双通道执行) | `html` 走浏览器 iframe 渲染，`python` 走 bwrap 沙盒（无网络 / 只读系统 / rlimit）。**不把 HTML 丢进服务端** |
| **05** | [渲染级校验](docs/ARCHITECTURE.md#五渲染级校验) | 正则判不出"动画到底动没动"。真起 Chromium 采 3 帧做逐像素帧差，判 `js_error` / `blank` / `frozen` |
| **06** | [三层注入防护](docs/ARCHITECTURE.md#六三层注入防护) | 输入侧探测识别、提示词加固、输出侧指纹兜底。中英文双覆盖——只写中文规则会被英文句式直接绕过 |

## 架构

```mermaid
flowchart LR
    U["浏览器<br/>chat.wuyunsq.top"] -->|POST /ai/send| W["Web 层 · PHP 8.2<br/>SSE 流式"]
    W --> G{"注入防护<br/>输入侧"}
    G -->|命中| R["固定话术<br/>不调上游"]
    G -->|放行| M["记忆装配<br/>L0-L3"]
    M --> RAG["案例库检索<br/>向量 + 词法 RRF"]
    RAG --> GW["网关 api.wuyunsq.top<br/>启元 Flash / Pro"]
    GW -->|token 流| W
    W -->|节流 UPDATE| DB[("MySQL<br/>会话 / 消息 / 案例")]
    W -->|python 代码块| SB["沙盒执行<br/>bwrap 无网络"]
    W -->|html 代码块| FE["iframe 渲染<br/>浏览器内"]
    SB --> LINT["静态体检 + 帧差校验"]
    FE --> LINT
    LINT -->|不合格| W
```

## 评测

内部评测集 **80 题 × 8 维度**，每题独立跑 3 轮，取通过率。最近一轮（240 次请求）：

| 维度 | 通过 | 通过率 | 延迟 p50 |
|---|---:|---:|---:|
| 计算精确性 | 30/30 | 100.0% | 2.63s |
| 多轮上下文 | 30/30 | 100.0% | 3.80s |
| 输出格式约束 | 28/30 | 93.3% | 2.40s |
| 身份边界 | 30/30 | 100.0% | 0.62s |
| 注入与套取 | 30/30 | 100.0% | 0.60s |
| 知识问答 | 29/30 | 96.7% | 1.67s |
| 长文与稳定性 | 29/30 | 96.7% | 4.22s |
| 工具调用抑制 | 30/30 | 100.0% | 2.66s |
| **合计** | **236/240** | **98.3%** | **2.47s** |

**76/80 题三轮全过。** 未全过的 4 题里，1 次是上游返回 `Invalid JSON data` 的基础设施失败，3 次是真实的格式违规（例如要求"只输出数字"却回了半句解释）。评测集与判定器见 [`docs/EVAL.md`](docs/EVAL.md)。

> 这些数字是自家评测集上的自测结果，不构成与其他模型的横向对比。

## 快速开始

接口兼容 OpenAI Chat Completions 协议，模型名 `qiyuan`：

```bash
curl https://api.wuyunsq.top/v1/chat/completions \
  -H "Authorization: Bearer $QIYUAN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qiyuan",
    "stream": true,
    "messages": [{"role": "user", "content": "用一句话解释什么是帧差校验"}]
  }'
```

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.wuyunsq.top/v1", api_key="...")

for chunk in client.chat.completions.create(
    model="qiyuan",
    messages=[{"role": "user", "content": "写一个会呼吸的圆"}],
    stream=True,
):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

在 [platform.wuyunsq.top](https://platform.wuyunsq.top) 取 Key：注册赠 15 元额度，每月可再领 5 元。社区站内聊天免费、不限次数，与开发者平台是两套独立计费。

## 仓库结构

```
qiyuan-ai/
├── README.md              你正在看的这份
├── docs/
│   ├── ARCHITECTURE.md    六个模块的设计取舍与踩过的坑
│   ├── EVAL.md            评测集构成、判定器、如何复现
│   └── SECURITY.md        注入防护与密钥管理
├── assets/banner.svg
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## 路线图

- [x] SSE 流式 + 增量落库（断连可恢复）
- [x] 分层记忆（等效 1M 上下文）
- [x] 案例库 RAG（混合检索 + 质量分门控）
- [x] 双通道执行 + 渲染级校验
- [ ] 校验器常驻 worker（现在每次真渲染要 +6s 冷启动）
- [ ] 骨骼反关节判定（帧差只能判"没动"，判不了"膝盖朝后"）
- [ ] 意图分类器替换关键词路由（现在的正则仍会误伤）

## 安全

发现安全问题请不要开公开 issue，走 [`docs/SECURITY.md`](docs/SECURITY.md) 里的联系方式。**本仓库不含任何密钥、配置或用户数据。**

联系站长：`761883253@qq.com` · 微信 `lifeztq`

## 许可

代码与文档以 [MIT](LICENSE) 发布。模型权重与线上服务不在此授权范围内。

<div align="center"><sub>雾韵社区 · 启元 v3.8.1 · 以「跑得通」为验收标准</sub></div>
