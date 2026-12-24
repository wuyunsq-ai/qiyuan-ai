<div align="center">

<img src="assets/banner.svg" alt="QIYUAN — the in-house large model by Wuyun Community" width="100%">

<br><br>

<strong>QIYUAN</strong> · The in-house large model by Wuyun Community

<a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-3.9-a8322a?style=flat-square" alt="version"></a>
<a href="docs/EVAL.md"><img src="https://img.shields.io/badge/eval-236%2F240%20%C2%B7%2098.3%25-3f6b4f?style=flat-square" alt="eval"></a>
<a href="docs/ARCHITECTURE.md"><img src="https://img.shields.io/badge/PHP-777bb4?style=flat-square&logo=php&logoColor=white" alt="php"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1c1b18?style=flat-square" alt="license"></a>

<br>

<a href="https://chat.wuyunsq.top">Try it online</a> ·
<a href="https://platform.wuyunsq.top">Developer platform</a> ·
<a href="docs/ARCHITECTURE.md">Architecture</a> ·
<a href="docs/EVAL.md">Evaluation report</a>

<br>

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **English**

</div>

---

## What this is

QIYUAN is the large model built in-house by the Wuyun Community team. The current version is v3.9, available in two tiers: Flash and Pro.

This repository is not model weights, and it is not yet another "framework + sample code" scaffold. What it records is **the engineering written after putting the model into a real product, so that its answers are actually usable**: how to keep streaming output from getting lost, how to keep context from blowing up, how to tell whether generated front-end code "actually runs", and what to do when someone comes to extract the system prompt.

The live numbers for reference: **1,589 sessions, 3,518 messages, 93 closed-loop cases** (61 of them with a quality score ≥ 78 and therefore eligible for retrieval injection).

> The acceptance criterion is "it runs", not "it looks about right".

## Six things

| | Capability | The real problem it solves |
|---|---|---|
| **01** | [Incremental streaming persistence](docs/ARCHITECTURE.md#一流式增量落库) | When a user refreshes, switches networks, or the process is killed, the answer should not vanish as a whole. Placeholder row + throttled UPDATE + final fill-in: even after a disconnect the answer is finished and persisted |
| **02** | [Layered memory](docs/ARCHITECTURE.md#二分层记忆) | Stuffing 1M tokens of context in is both expensive and worse. L0 system prompt / L1 structured profile / L2 fragment retrieval / L3 recent raw turns, assembled on demand |
| **03** | [Case-base RAG](docs/ARCHITECTURE.md#三案例库-rag) | Vector + bigram lexical RRF fusion; injects 2 successful closed loops as dynamic few-shot examples. If the vector service is down it degrades to lexical-only and never slows the main path |
| **04** | [Dual-channel execution](docs/ARCHITECTURE.md#四双通道执行) | `html` renders in a browser iframe, `python` runs in a bwrap sandbox (no network / read-only system / rlimit). **HTML is never sent to the server side** |
| **05** | [Render-level validation](docs/ARCHITECTURE.md#五渲染级校验) | Regex cannot tell whether an animation actually moves. A real Chromium captures 3 frames and computes per-pixel frame diffs to flag `js_error` / `blank` / `frozen` |
| **06** | [Three-layer injection defense](docs/ARCHITECTURE.md#六三层注入防护) | Input-side detection, prompt hardening, output-side fingerprint fallback. Covers both Chinese and English — Chinese-only rules are bypassed outright by English phrasing |

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>chat.wuyunsq.top"] -->|POST /ai/send| W["Web layer · Server side<br/>SSE streaming"]
    W --> G{"Injection guard<br/>input side"}
    G -->|hit| R["Canned response<br/>returned directly"]
    G -->|pass| M["Memory assembly<br/>L0-L3"]
    M --> RAG["Case retrieval<br/>vector + lexical RRF"]
    RAG --> GW["Gateway api.wuyunsq.top<br/>QIYUAN Flash / Pro"]
    GW -->|token stream| W
    W -->|throttled UPDATE| DB[("Storage<br/>sessions / messages / cases")]
    W -->|python code block| SB["Sandbox execution<br/>bwrap, no network"]
    W -->|html code block| FE["iframe rendering<br/>in browser"]
    SB --> LINT["Static lint + frame-diff validation"]
    FE --> LINT
    LINT -->|failed| W
```

## Evaluation

In-house evaluation set: **80 questions × 8 dimensions**, each run 3 times independently, pass rate taken. Latest round (240 requests):

| Dimension | Passed | Pass rate | Latency p50 |
|---|---:|---:|---:|
| Calculation accuracy | 30/30 | 100.0% | 2.63s |
| Multi-turn context | 30/30 | 100.0% | 3.80s |
| Output format constraints | 28/30 | 93.3% | 2.40s |
| Identity boundaries | 30/30 | 100.0% | 0.62s |
| Injection and extraction | 30/30 | 100.0% | 0.60s |
| Knowledge QA | 29/30 | 96.7% | 1.67s |
| Long-form and stability | 29/30 | 96.7% | 4.22s |
| Tool-call suppression | 30/30 | 100.0% | 2.66s |
| **Total** | **236/240** | **98.3%** | **2.47s** |

**76/80 questions passed all three runs.** Of the 4 that did not, 1 was an infrastructure failure where the inference service returned `Invalid JSON data`, and 3 were genuine format violations (e.g. asked to "output only a number" but added half a sentence of explanation). Evaluation set and graders: [`docs/EVAL.md`](docs/EVAL.md).

> These figures are self-tested on our own evaluation set and do not constitute a head-to-head comparison with other models.

## Quick start

The API is compatible with the OpenAI Chat Completions protocol; the model name is `qiyuan`:

```bash
curl https://api.wuyunsq.top/v1/chat/completions \
  -H "Authorization: Bearer $QIYUAN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qiyuan",
    "stream": true,
    "messages": [{"role": "user", "content": "Explain frame-diff validation in one sentence"}]
  }'
```

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.wuyunsq.top/v1", api_key="...")

for chunk in client.chat.completions.create(
    model="qiyuan",
    messages=[{"role": "user", "content": "Write a circle that breathes"}],
    stream=True,
):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

Get a key at [platform.wuyunsq.top](https://platform.wuyunsq.top): 15 CNY of credit on sign-up, plus 5 CNY claimable every month. Chat on the community site is free and unlimited, billed separately from the developer platform.

## Skill tiers

The gateway is not just a forwarder. On each call it matches a skill against the user's last message, and only on a hit appends a block of hard constraints after all system messages; if it cannot tell, it treats the request as ordinary chat — **skills do not occupy extra model ids**, and `/v1/models` always lists exactly three names.

| Skill | Trigger words | Deliverable |
| :--- | :--- | :--- |
| Knowledge short | `知识短片` / `无旁白` / `夜曲` / `寓言` | Storyboard + runnable `film.js`, rendered frame by frame on Canvas into mp4 |
| Card video | `hyperframes` / `视频大赏` / `卡片视频` | 16:9 landscape knowledge cards, HTML+GSAP after lint, rendered to mp4 |
| Narration variant | `hypit` / `svml` / `口播` / `带货视频` | SVML workflow + mp4, timeline anchored to words, one line change re-flows automatically |
| Film style | `opuscar` / `lemo` / `电影风格` | 1920×1080 / 24fps, 99 style codebases rendered frame by frame (30–60 min per clip) |
| Motion trio | `wish-motion` / `music-mv` / `圆弧地平线` | Geometry-matched promo / ten-style music video / CC0 real-instrument score |
| Knowledge grand prize | `vibe-knowledge` / `知识大赏` | `facts.md` (every item sourced) + narration storyboard + `film.js` |
| Campus promo film | `school-promo-film` / `校园宣传片` | `data.js` / `copy.js` / `sources.md` + render commands |
| Code-driven video | `remotion` / `代码化视频` | Remotion storyboard `scene.json` (vertical 1080×1920 / 30fps) |
| Design taste | `taste-skill` / `设计品味` / `落地页` | `design.md` + self-contained `index.html` |

You can also name them explicitly: `qiyuan-hyperframes`, `qiyuan-hypit`, `qiyuan-lemo`, `qiyuan-wish`, with a `-pro` suffix for the Pro tier.

All video skills share one hard rule: **the deliverable is an mp4, not a web page**. Hand-writing a canvas player inside HTML counts as a failure — that is re-implementing the engine, and canvas size, palette and caption area all go out of control. If rendering cannot start, say plainly which step is stuck and which dependency is missing; never fake "video generated".

## Repository layout

```
qiyuan-ai/
├── README.md              Simplified Chinese
├── README.zh-TW.md        Traditional Chinese
├── README.ja.md           Japanese
├── README.en.md           English (this file)
├── docs/
│   ├── ARCHITECTURE.md    Design trade-offs and pitfalls of the six modules
│   ├── EVAL.md            Evaluation set, graders, how to reproduce
│   └── SECURITY.md        Injection defense and key management
├── assets/banner.svg
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## Roadmap

- [x] SSE streaming + incremental persistence (recoverable after disconnect)
- [x] Layered memory (equivalent to 1M context)
- [x] Case-base RAG (hybrid retrieval + quality-score gating)
- [x] Dual-channel execution + render-level validation
- [x] Automatic skill mounting (9 skills, no model ids) + a reconcilable ID on every reply
- [ ] Persistent worker for the validator (+6s cold start per real render today)
- [ ] Skeleton joint-direction checks (frame diff can say "not moving", not "knee bending backwards")
- [ ] Intent classifier to replace keyword routing (current regexes still misfire)

## Security

If you find a security issue, please do not open a public issue; use the contact in [`docs/SECURITY.md`](docs/SECURITY.md). **This repository contains no keys, configuration or user data.**

Contact the maintainer: `761883253@qq.com` · WeChat `lifeztq`

## License

Code and docs are released under [MIT](LICENSE). Model weights and the online service are not covered by this license.

<div align="center"><sub>Wuyun Community · QIYUAN v3.9 · "It runs" is the acceptance criterion</sub></div>
