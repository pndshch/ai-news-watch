# Models & Reasoning

新モデルのリリース・ベンチマーク・能力比較。LLM・マルチモーダルモデル・推論モデルを横断するインデックス。

---

## モデルインデックス (2026-04 現在)

### Anthropic / Claude

| モデル | 発表 | 特徴 | 詳細 |
|---|---|---|---|
| Claude Opus 4.7 | 2026-04-16 | 高解像度画像 (3.75MP)・推論強化。$5/$25 per MTok | [2026-04](../monthly/2026-04.md#1-claude-opus-47-ga-416) |
| Claude Mythos (非公開) | 2026-04-07 | サイバーセキュリティ特化。50 社限定提供 | [2026-04](../monthly/2026-04.md#6-claude-mythos-preview-非公開-47-8) |

### OpenAI / GPT

| モデル | 発表 | 特徴 | 詳細 |
|---|---|---|---|
| GPT-5.5 / Thinking / Pro | 2026-04-23 | 最新フラッグシップ。エージェント・コーディング強化 | [2026-04](../monthly/2026-04.md#8-gpt-55-リリース-423-24) |
| GPT-5.3 Instant Mini | 2026-04-23 | 新フォールバックモデル | — |

### Google DeepMind / Gemini

| モデル | 発表 | 特徴 | 詳細 |
|---|---|---|---|
| Gemini 3.1 Pro | 2026-04 (GA) | 1M コンテキスト・マルチモーダル | [2026-04](../monthly/2026-04.md#12-gemini-31-pro-グローバル展開) |
| Gemini 3.1 Flash TTS Preview | 2026-04 | 音声合成プレビュー | — |

### Meta / Llama

| モデル | 発表 | 特徴 | 詳細 |
|---|---|---|---|
| Llama 4 Scout (17B active) | 2026-04-05 | ネイティブマルチモーダル・MoE。オープンウェイト | [2026-04](../monthly/2026-04.md#16-meta-llama-4-scoutmaverick-リリース-45) |
| Llama 4 Maverick (17B active / 400B total) | 2026-04-05 | Scout の大型版 MoE | [2026-04](../monthly/2026-04.md#16-meta-llama-4-scoutmaverick-リリース-45) |
| Muse Spark (プロプライエタリ) | 2026-04-08 | Meta Superintelligence Labs の初モデル | [2026-04](../monthly/2026-04.md#17-meta-muse-spark-48) |

### DeepSeek

| モデル | 発表 | 特徴 | 詳細 |
|---|---|---|---|
| DeepSeek V4 Flash / Pro | 2026-04-24 (preview) | 1.6T パラメータ・Huawei Ascend 950 | [2026-04](../monthly/2026-04.md#22-deepseek-v4-プレビュー-424) |

### xAI / Grok

| モデル | 発表 | 特徴 | 詳細 |
|---|---|---|---|
| Grok 4.3 Beta | 2026-04-17 | 動画理解・音声 API 開放 | [2026-04](../monthly/2026-04.md#21-grok-43-beta-417) |

---

## ベンチマーク比較 (2026-04 時点)

| ベンチマーク | 1 位 | 2 位 | 3 位 |
|---|---|---|---|
| Terminal-Bench 2.0 | Claude Mythos (非公開) | GPT-5.5 | — |
| DeepSearchQA | Gemini Deep Research 93.3% | — | — |
| Humanity's Last Exam | Gemini Deep Research 54.6% | — | — |

> ベンチマークは各社の自己申告が混在しており、独立評価と乖離することが多い。数字より「何が得意か」の質的評価を重視すること。

---

## 見方・注意点

- **自己申告ベンチマークは割引いて読む:** 各社が有利なベンチマークを選んで公表する傾向がある
- **「フロンティアモデル」の頻度が上がっている:** 2025 年は 3〜4 ヶ月に 1 回が、2026 年は月次・週次に近くなっている
- **オープン vs クローズド:** Meta Muse Spark の登場で「オープンソース = Meta」の図式が崩れた。Llama 系と Muse Spark の性能・用途差を追うことが重要
