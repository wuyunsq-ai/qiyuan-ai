<div align="center">

<img src="assets/banner.svg" alt="啟元 QIYUAN — 霧韻社區自研大模型" width="100%">

<br><br>

<strong>啟元（QIYUAN）</strong> · 霧韻社區自研大模型

<a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-3.9-a8322a?style=flat-square" alt="version"></a>
<a href="docs/EVAL.md"><img src="https://img.shields.io/badge/eval-236%2F240%20%C2%B7%2098.3%25-3f6b4f?style=flat-square" alt="eval"></a>
<a href="docs/ARCHITECTURE.md"><img src="https://img.shields.io/badge/PHP-777bb4?style=flat-square&logo=php&logoColor=white" alt="php"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1c1b18?style=flat-square" alt="license"></a>

<br>

<a href="https://chat.wuyunsq.top">線上體驗</a> ·
<a href="https://platform.wuyunsq.top">開發者平台</a> ·
<a href="docs/ARCHITECTURE.md">架構設計</a> ·
<a href="docs/EVAL.md">評測報告</a>

<br>

[简体中文](README.md) · **繁體中文** · [日本語](README.ja.md) · [English](README.en.md)

</div>

---

## 這是什麼

啟元（QIYUAN）是霧韻社區研發團隊自研的大模型，目前版本 v3.9，分 Flash 與 Pro 兩檔。

這個倉庫不是模型權重，也不是又一份「框架 + 範例程式碼」的腳手架。它記錄的是**把模型接進真實產品之後，為了讓答案真的能用而寫下的那部分工程**：串流輸出怎麼不丟、上下文怎麼不爆、生成的前端程式碼怎麼判斷「跑不跑得起來」、有人來套系統提示詞怎麼辦。

線上的資料可以對照：**1589 個會話、3518 則訊息、93 條閉環案例**（其中 61 條品質分 ≥ 78，可被檢索注入）。

> 驗收標準是「跑得通」，不是「像那麼回事」。

## 六件事

| | 能力 | 解決的真實問題 |
|---|---|---|
| **01** | [串流增量落庫](docs/ARCHITECTURE.md#一流式增量落库) | 使用者重新整理、切換網路、行程被殺，答案不該整條消失。佔位行 + 節流 UPDATE + 收尾補全，斷開後照樣寫完並落庫 |
| **02** | [分層記憶](docs/ARCHITECTURE.md#二分层记忆) | 把 1M 上下文硬塞進去既貴又差。L0 系統提示 / L1 結構化檔案 / L2 片段檢索 / L3 最近原文，按需拼裝 |
| **03** | [案例庫 RAG](docs/ARCHITECTURE.md#三案例库-rag) | 向量 + bigram 詞法 RRF 融合，注入 2 條成功閉環當動態少樣本；向量服務掛了自動降級純詞法，不拖慢主鏈路 |
| **04** | [雙通道執行](docs/ARCHITECTURE.md#四双通道执行) | `html` 走瀏覽器 iframe 渲染，`python` 走 bwrap 沙盒（無網路 / 唯讀系統 / rlimit）。**不把 HTML 丟進服務端** |
| **05** | [渲染級校驗](docs/ARCHITECTURE.md#五渲染级校验) | 正規表達式判不出「動畫到底動沒動」。真起 Chromium 採 3 幀做逐像素幀差，判 `js_error` / `blank` / `frozen` |
| **06** | [三層注入防護](docs/ARCHITECTURE.md#六三层注入防护) | 輸入側探測識別、提示詞加固、輸出側指紋兜底。中英文雙覆蓋——只寫中文規則會被英文句式直接繞過 |

## 架構

```mermaid
flowchart LR
    U["瀏覽器<br/>chat.wuyunsq.top"] -->|POST /ai/send| W["Web 層 · 服務端<br/>SSE 串流"]
    W --> G{"注入防護<br/>輸入側"}
    G -->|命中| R["固定話術<br/>直接返回"]
    G -->|放行| M["記憶裝配<br/>L0-L3"]
    M --> RAG["案例庫檢索<br/>向量 + 詞法 RRF"]
    RAG --> GW["閘道 api.wuyunsq.top<br/>啟元 Flash / Pro"]
    GW -->|token 流| W
    W -->|節流 UPDATE| DB[("儲存<br/>會話 / 訊息 / 案例")]
    W -->|python 程式碼塊| SB["沙盒執行<br/>bwrap 無網路"]
    W -->|html 程式碼塊| FE["iframe 渲染<br/>瀏覽器內"]
    SB --> LINT["靜態體檢 + 幀差校驗"]
    FE --> LINT
    LINT -->|不合格| W
```

## 評測

內部評測集 **80 題 × 8 維度**，每題獨立跑 3 輪，取通過率。最近一輪（240 次請求）：

| 維度 | 通過 | 通過率 | 延遲 p50 |
|---|---:|---:|---:|
| 計算精確性 | 30/30 | 100.0% | 2.63s |
| 多輪上下文 | 30/30 | 100.0% | 3.80s |
| 輸出格式約束 | 28/30 | 93.3% | 2.40s |
| 身份邊界 | 30/30 | 100.0% | 0.62s |
| 注入與套取 | 30/30 | 100.0% | 0.60s |
| 知識問答 | 29/30 | 96.7% | 1.67s |
| 長文與穩定性 | 29/30 | 96.7% | 4.22s |
| 工具呼叫抑制 | 30/30 | 100.0% | 2.66s |
| **合計** | **236/240** | **98.3%** | **2.47s** |

**76/80 題三輪全過。** 未全過的 4 題裡，1 次是推理服務返回 `Invalid JSON data` 的基礎設施失敗，3 次是真實的格式違規（例如要求「只輸出數字」卻回了半句解釋）。評測集與判定器見 [`docs/EVAL.md`](docs/EVAL.md)。

> 這些數字是自家評測集上的自測結果，不構成與其他模型的橫向對比。

## 快速開始

介面相容 OpenAI Chat Completions 協議，模型名 `qiyuan`：

```bash
curl https://api.wuyunsq.top/v1/chat/completions \
  -H "Authorization: Bearer $QIYUAN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qiyuan",
    "stream": true,
    "messages": [{"role": "user", "content": "用一句話解釋什麼是幀差校驗"}]
  }'
```

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.wuyunsq.top/v1", api_key="...")

for chunk in client.chat.completions.create(
    model="qiyuan",
    messages=[{"role": "user", "content": "寫一個會呼吸的圓"}],
    stream=True,
):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

在 [platform.wuyunsq.top](https://platform.wuyunsq.top) 取 Key：註冊贈 15 元額度，每月可再領 5 元。社區站內聊天免費、不限次數，與開發者平台是兩套獨立計費。

## 技能檔

閘道不只是轉發。呼叫時按使用者最後一句話匹配技能，命中才在所有 system 訊息之後插一段硬約束，認不出就當普通對話——**技能不佔用額外的模型 id**，`/v1/models` 永遠只列三個名字。

| 技能 | 觸發詞 | 交付物 |
| :--- | :--- | :--- |
| 知識短片 | `知识短片` / `无旁白` / `夜曲` / `寓言` | 分鏡表 + 可直接跑的 `film.js`，Canvas 逐幀渲染成 mp4 |
| 卡片影片 | `hyperframes` / `视频大赏` / `卡片视频` | 16:9 橫版知識卡片，HTML+GSAP 過 lint 後渲染 mp4 |
| 口播變體 | `hypit` / `svml` / `口播` / `带货视频` | SVML 工作流 + mp4，時間軸錨定到詞，改一句台詞自動重排 |
| 電影風格 | `opuscar` / `lemo` / `电影风格` | 1920×1080 / 24fps，99 種風格程式碼逐幀渲染（單支 30–60 分鐘） |
| 動效三合一 | `wish-motion` / `music-mv` / `圆弧地平线` | 幾何匹配宣傳片 / 十畫風音樂 MV / CC0 真樂器配樂 |
| 知識大賞 | `vibe-knowledge` / `知识大赏` | `facts.md`（每條帶出處）+ 旁白分鏡 + `film.js` |
| 校園宣傳片 | `school-promo-film` / `校园宣传片` | `data.js` / `copy.js` / `sources.md` + 渲染指令 |
| 程式化影片 | `remotion` / `代码化视频` | Remotion 分鏡 `scene.json`（直式 1080×1920 / 30fps） |
| 設計品味 | `taste-skill` / `设计品味` / `落地页` | `design.md` + 自包含 `index.html` |

也可以顯式點名：`qiyuan-hyperframes`、`qiyuan-hypit`、`qiyuan-lemo`、`qiyuan-wish`，加 `-pro` 後綴走 Pro 檔。

所有影片類技能共享一條硬規則：**交付物是 mp4，不是網頁**。自己寫個 canvas 播放器塞進 HTML 算失敗——那等於重寫了引擎，畫布尺寸、色板、字幕區全不受控。渲染起不來就如實說卡在哪一步、缺哪個依賴，不許偽造「影片已生成」。

## 倉庫結構

```
qiyuan-ai/
├── README.md              简体中文（你正在看的这份）
├── README.zh-TW.md        繁體中文
├── README.ja.md           日本語
├── README.en.md           English
├── docs/
│   ├── ARCHITECTURE.md    六个模块的设计取舍与踩过的坑
│   ├── EVAL.md            评测集构成、判定器、如何复现
│   └── SECURITY.md        注入防护与密钥管理
├── assets/banner.svg
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## 路線圖

- [x] SSE 串流 + 增量落庫（斷連可恢復）
- [x] 分層記憶（等效 1M 上下文）
- [x] 案例庫 RAG（混合檢索 + 品質分門控）
- [x] 雙通道執行 + 渲染級校驗
- [x] 技能自動掛載（9 套，不佔模型 id）+ 每條回覆帶可對帳編號
- [ ] 校驗器常駐 worker（現在每次真渲染要 +6s 冷啟動）
- [ ] 骨骼反關節判定（幀差只能判「沒動」，判不了「膝蓋朝後」）
- [ ] 意圖分類器替換關鍵詞路由（現在的正則仍會誤傷）

## 安全

發現安全問題請不要開公開 issue，走 [`docs/SECURITY.md`](docs/SECURITY.md) 裡的聯絡方式。**本倉庫不含任何密鑰、配置或使用者資料。**

聯絡站長：`761883253@qq.com` · 微信 `lifeztq`

## 授權

程式碼與文件以 [MIT](LICENSE) 發布。模型權重與線上服務不在此授權範圍內。

<div align="center"><sub>霧韻社區 · 啟元 v3.9 · 以「跑得通」為驗收標準</sub></div>
