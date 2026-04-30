# ai-news-watch

AI 全般のニュース・リリース・動向を週次でまとめるリポジトリ。  
モデルリリース・開発ツール・マルチモーダル・業界動向をカバー。

各エントリは **ざっくり一行** と **詳細解説** の両方で構成する。

---

## ナビゲーション

| 何を見たいか | 見る場所 |
|---|---|
| 今週のニュースをさっと把握 | [weekly/](weekly/) の最新ファイル |
| 今月の全体感 | [monthly/](monthly/) の最新ファイル |
| テーマ別に横断して見る | [topics/](topics/) |

---

## 週次ダイジェスト (最新順)

| 週 | 期間 | ざっくり |
|---|---|---|
| [2026-W18](weekly/2026-W18.md) | 2026-04-27〜04-30 | Claude + Blender MCP、GitHub Copilot 従量課金移行、VS Cloud Agent |

## 月次まとめ

| 月 | 件数 | ざっくり |
|---|---|---|
| [2026-04](monthly/2026-04.md) | 27件 | Claude Opus 4.7・GPT-5.5・Llama 4、エージェント本格化、Blender MCP、DeepSeek V4、AI投資バブル |

---

## トピック別インデックス

| トピック | 何をカバーするか |
|---|---|
| [Models & Reasoning](topics/models.md) | 新モデルのリリース・ベンチマーク・能力比較。GPT / Claude / Gemini / Llama など |
| [Agents & Dev Tools](topics/dev-tools.md) | コーディングアシスタント・エージェントツール。Claude Code / Cursor / Copilot / Codex |
| [Multimodal](topics/multimodal.md) | 画像・動画・音声生成。Veo / ChatGPT Images / Grok 動画・音声 |
| [Industry](topics/industry.md) | 資金調達・買収・規制・競争動向 |

---

## 週次更新の依頼フォーマット

```
「今週の AI ニュースをまとめて、ai-news-watch リポジトリに追記してください。
以下のソースを中心に調べてください：
- Anthropic / OpenAI / Google / Meta / Microsoft の公式ブログ
- TechCrunch / The Verge / VentureBeat / Ars Technica
- GitHub リリースノート (Claude Code など)

weekly/YYYY-WXX.md を新規作成し、monthly/YYYY-MM.md に追記、
topics/ も更新して push してください。

各エントリは『ざっくり一行』と『詳細解説』の両方を書いてください。」
```

---

## エントリのフォーマット

```markdown
### [タイトル](公式URL)
**ざっくり:** 何が起きたか一文で。誰でも分かる言葉で。

**詳細:**
- **何が:** 具体的な機能・変更内容
- **なぜ重要:** 業界・ユーザーへのインパクト
- **注意点・背景:** 価格・制限・競合との比較など
```
