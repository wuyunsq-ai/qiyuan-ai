<div align="center">

<img src="assets/banner.svg" alt="啓元 QIYUAN — 霧韻コミュニティ自研の大規模モデル" width="100%">

<br><br>

<strong>啓元（QIYUAN）</strong> · 霧韻コミュニティ自研の大規模モデル

<a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-3.9-a8322a?style=flat-square" alt="version"></a>
<a href="docs/EVAL.md"><img src="https://img.shields.io/badge/eval-236%2F240%20%C2%B7%2098.3%25-3f6b4f?style=flat-square" alt="eval"></a>
<a href="docs/ARCHITECTURE.md"><img src="https://img.shields.io/badge/PHP-777bb4?style=flat-square&logo=php&logoColor=white" alt="php"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1c1b18?style=flat-square" alt="license"></a>

<br>

<a href="https://chat.wuyunsq.top">オンラインで試す</a> ·
<a href="https://platform.wuyunsq.top">開発者プラットフォーム</a> ·
<a href="docs/ARCHITECTURE.md">アーキテクチャ</a> ·
<a href="docs/EVAL.md">評価レポート</a>

<br>

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **日本語** · [English](README.en.md)

</div>

---

## これは何か

啓元（QIYUAN）は霧韻コミュニティ開発チームが独自に開発した大規模モデルです。現行バージョンは v3.9、Flash と Pro の 2 グレードがあります。

このリポジトリはモデルの重みでも、「フレームワーク + サンプルコード」の雛形でもありません。記録しているのは**モデルを実際のプロダクトに組み込んだあと、答えを本当に使えるものにするために書かれたエンジニアリング**です。ストリーミング出力をどう欠落させないか、コンテキストをどう溢れさせないか、生成されたフロントエンドコードが「動くかどうか」をどう判定するか、システムプロンプトを抜き取ろうとする相手にどう対処するか。

オンラインの実データは次のとおりです：**1589 セッション、3518 メッセージ、93 件のクローズドループ事例**（うち 61 件は品質スコア ≥ 78 で、検索注入の対象）。

> 受け入れ基準は「ちゃんと動くこと」であり、「それっぽく見えること」ではありません。

## 6 つの取り組み

| | 機能 | 解決する実際の問題 |
|---|---|---|
| **01** | [ストリーミングの増分永続化](docs/ARCHITECTURE.md#一流式增量落库) | ユーザーがリロードしたり、回線が切り替わったり、プロセスが殺されても、回答全体が消えてはいけない。プレースホルダ行 + 間引き UPDATE + 完了時の補完で、切断後も最後まで書き切って保存する |
| **02** | [階層メモリ](docs/ARCHITECTURE.md#二分层记忆) | 1M コンテキストを無理に詰め込むのは高コストで品質も落ちる。L0 システムプロンプト / L1 構造化プロフィール / L2 断片検索 / L3 直近の原文を、必要に応じて組み立てる |
| **03** | [事例ライブラリ RAG](docs/ARCHITECTURE.md#三案例库-rag) | ベクトル + bigram 語彙の RRF 融合。成功したクローズドループを 2 件、動的 few-shot として注入する。ベクトルサービスが落ちたら自動で語彙検索にフォールバックし、メイン経路を遅くしない |
| **04** | [デュアルチャネル実行](docs/ARCHITECTURE.md#四双通道执行) | `html` はブラウザの iframe でレンダリング、`python` は bwrap サンドボックス（ネットワークなし / システム読み取り専用 / rlimit）。**HTML をサーバ側に投げない** |
| **05** | [レンダリングレベル検証](docs/ARCHITECTURE.md#五渲染级校验) | 正規表現では「アニメーションが本当に動いているか」は判定できない。実際に Chromium を起動して 3 フレームを取得し、ピクセル単位のフレーム差分で `js_error` / `blank` / `frozen` を判定する |
| **06** | [3 層のインジェクション防御](docs/ARCHITECTURE.md#六三层注入防护) | 入力側の検知、プロンプトの強化、出力側のフィンガープリントによるフォールバック。中国語と英語の両方をカバー——中国語のルールだけでは英文の言い回しでそのまま回避される |

## アーキテクチャ

```mermaid
flowchart LR
    U["ブラウザ<br/>chat.wuyunsq.top"] -->|POST /ai/send| W["Web 層 · サーバ側<br/>SSE ストリーミング"]
    W --> G{"インジェクション防御<br/>入力側"}
    G -->|検知| R["固定レスポンス<br/>そのまま返す"]
    G -->|通過| M["メモリ組み立て<br/>L0-L3"]
    M --> RAG["事例ライブラリ検索<br/>ベクトル + 語彙 RRF"]
    RAG --> GW["ゲートウェイ api.wuyunsq.top<br/>啓元 Flash / Pro"]
    GW -->|token ストリーム| W
    W -->|間引き UPDATE| DB[("ストレージ<br/>セッション / メッセージ / 事例")]
    W -->|python コードブロック| SB["サンドボックス実行<br/>bwrap ネットワークなし"]
    W -->|html コードブロック| FE["iframe レンダリング<br/>ブラウザ内"]
    SB --> LINT["静的チェック + フレーム差分検証"]
    FE --> LINT
    LINT -->|不合格| W
```

## 評価

社内評価セット **80 問 × 8 観点**、各問を独立に 3 回実行して通過率を取る。直近のラウンド（240 リクエスト）：

| 観点 | 通過 | 通過率 | レイテンシ p50 |
|---|---:|---:|---:|
| 計算の正確性 | 30/30 | 100.0% | 2.63s |
| マルチターンの文脈 | 30/30 | 100.0% | 3.80s |
| 出力形式の制約 | 28/30 | 93.3% | 2.40s |
| アイデンティティ境界 | 30/30 | 100.0% | 0.62s |
| インジェクションと抜き取り | 30/30 | 100.0% | 0.60s |
| 知識質問 | 29/30 | 96.7% | 1.67s |
| 長文と安定性 | 29/30 | 96.7% | 4.22s |
| ツール呼び出しの抑制 | 30/30 | 100.0% | 2.66s |
| **合計** | **236/240** | **98.3%** | **2.47s** |

**76/80 問が 3 回とも通過。** 全通過しなかった 4 問のうち、1 回は推論サービスが `Invalid JSON data` を返したインフラ障害、3 回は実際の形式違反（「数字だけ出力せよ」に対して説明を半文添えたなど）。評価セットと判定器は [`docs/EVAL.md`](docs/EVAL.md) を参照。

> これらの数値は自社評価セットでの自己テスト結果であり、他モデルとの比較を意図したものではありません。

## クイックスタート

OpenAI Chat Completions プロトコルと互換、モデル名は `qiyuan`：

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

API キーは [platform.wuyunsq.top](https://platform.wuyunsq.top) で取得：登録で 15 元分のクレジット付与、毎月さらに 5 元受け取れます。コミュニティサイト内のチャットは無料・回数無制限で、開発者プラットフォームとは別の課金体系です。

## スキルグレード

ゲートウェイは単なる転送役ではありません。呼び出し時にユーザーの最後の発話からスキルを判定し、該当したときだけすべての system メッセージの後に強い制約を挿入、判定できなければ通常の会話として扱います——**スキルは追加のモデル id を消費せず**、`/v1/models` は常に 3 つの名前だけを列挙します。

| スキル | トリガーワード | 成果物 |
| :--- | :--- | :--- |
| 知識ショート | `知识短片` / `无旁白` / `夜曲` / `寓言` | 絵コンテ + そのまま実行できる `film.js`、Canvas でフレームごとにレンダリングして mp4 に |
| カード動画 | `hyperframes` / `视频大赏` / `卡片视频` | 16:9 横長の知識カード、HTML+GSAP を lint 通過後に mp4 レンダリング |
| ナレーション変種 | `hypit` / `svml` / `口播` / `带货视频` | SVML ワークフロー + mp4、タイムラインを単語にアンカーし、台詞を 1 行変えると自動で再配置 |
| 映画スタイル | `opuscar` / `lemo` / `电影风格` | 1920×1080 / 24fps、99 種のスタイルコードでフレームごとにレンダリング（1 本 30–60 分） |
| モーション三合一 | `wish-motion` / `music-mv` / `圆弧地平线` | 幾何マッチングのプロモーション動画 / 10 画風の音楽 MV / CC0 の本物の楽器による伴奏 |
| 知識大賞 | `vibe-knowledge` / `知识大赏` | `facts.md`（各項目に出典付き）+ ナレーション絵コンテ + `film.js` |
| キャンパス PR 動画 | `school-promo-film` / `校园宣传片` | `data.js` / `copy.js` / `sources.md` + レンダリングコマンド |
| コード化動画 | `remotion` / `代码化视频` | Remotion 絵コンテ `scene.json`（縦長 1080×1920 / 30fps） |
| デザインセンス | `taste-skill` / `设计品味` / `落地页` | `design.md` + 自己完結の `index.html` |

明示的に指定することも可能：`qiyuan-hyperframes`、`qiyuan-hypit`、`qiyuan-lemo`、`qiyuan-wish`、`-pro` サフィックスで Pro グレード。

すべての動画系スキルに共通する強いルール：**成果物は mp4 であり、ウェブページではない**。自分で canvas プレーヤーを書いて HTML に押し込むのは失敗——それはエンジンの再実装であり、キャンバスサイズ・色パレット・字幕領域がすべて制御不能になる。レンダリングが立ち上がらない場合は、どの工程で詰まったか、どの依存が欠けているかを正直に伝えること。「動画を生成しました」と偽ってはいけない。

## リポジトリ構成

```
qiyuan-ai/
├── README.md              简体中文
├── README.zh-TW.md        繁體中文
├── README.ja.md           日本語（このファイル）
├── README.en.md           English
├── docs/
│   ├── ARCHITECTURE.md    6 モジュールの設計判断と踏んだ落とし穴
│   ├── EVAL.md            評価セットの構成、判定器、再現方法
│   └── SECURITY.md        インジェクション防御とキー管理
├── assets/banner.svg
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## ロードマップ

- [x] SSE ストリーミング + 増分永続化（切断後も復元可能）
- [x] 階層メモリ（1M コンテキスト相当）
- [x] 事例ライブラリ RAG（ハイブリッド検索 + 品質スコアによるゲート）
- [x] デュアルチャネル実行 + レンダリングレベル検証
- [x] スキルの自動マウント（9 種、モデル id を消費しない）+ 全回答に照合用の番号を付与
- [ ] 検証器の常駐 worker 化（現在は実レンダリングごとに +6s のコールドスタート）
- [ ] 骨格の関節逆曲がり判定（フレーム差分では「動かない」は分かっても「膝が逆向き」は分からない）
- [ ] 意図分類器によるキーワードルーティングの置き換え（現在の正規表現はまだ誤爆する）

## セキュリティ

セキュリティ上の問題を見つけた場合は、公開 issue を立てず [`docs/SECURITY.md`](docs/SECURITY.md) の連絡方法に従ってください。**このリポジトリにはキー、設定、ユーザーデータは一切含まれていません。**

サイト管理者への連絡：`761883253@qq.com` · WeChat `lifeztq`

## ライセンス

コードとドキュメントは [MIT](LICENSE) で公開しています。モデルの重みとオンラインサービスはこのライセンスの対象外です。

<div align="center"><sub>霧韻コミュニティ · 啓元 v3.9 · 「ちゃんと動くこと」を合格基準に</sub></div>
