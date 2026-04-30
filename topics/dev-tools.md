# Agents & Dev Tools

コーディングアシスタント・エージェントツールのトラッキング。Claude Code / Cursor / GitHub Copilot / OpenAI Codex を中心に。

---

## ツール比較マップ (2026-04 時点)

| ツール | 運営 | モデル | 方向性 | 料金 |
|---|---|---|---|---|
| **Claude Code** | Anthropic | Claude Opus 4.7 | ターミナルベース・エージェント自律実行 | Pro $20/月〜 |
| **Cursor** | Anysphere | Composer 2 他 | IDE 統合・エージェントファースト | Pro $20/月〜 |
| **GitHub Copilot** | Microsoft | Claude / GPT 系 | IDE 深部統合・従量課金移行中 | Pro $10/月〜 (6/1〜従量) |
| **OpenAI Codex** | OpenAI | GPT-5.5 系 | フルスタック開発エージェント・並列実行 | API 従量 |
| **Windsurf** | OpenAI (買収交渉中) | — | AI ネイティブ IDE | Pro $20・Max $200/月 |

---

## ニュースインデックス

### Claude Code

| ニュース | 日付 | ポイント |
|---|---|---|
| [/recap・PowerShell 対応・ultrareview など 30+ 更新](https://github.com/anthropics/claude-code/releases) | 2026-04 (複数) | CI 統合・Windows ネイティブ対応が加速 |
| [Blender・Adobe 等 9 種 MCP コネクター](https://9to5mac.com/2026/04/28/anthropic-releases-9-new-claude-connectors-for-creative-tools-including-blender-and-adobe/) | 2026-04-28 | クリエイティブツールを自然言語で操作 |
| [Managed Agents パブリックベータ](https://venturebeat.com/technology/anthropics-claude-cowork-finally-lands-on-windows-and-it-wants-to-automate) | 2026-04-09 | $0.08/セッション時間 + トークン料金 |
| [Managed Agents に永続メモリ](https://www.infoworld.com/article/4156852/anthropic-rolls-out-claude-managed-agents.html) | 2026-04-23 | セッション跨ぎの記憶をパブリックベータで提供 |

### Cursor

| ニュース | 日付 | ポイント |
|---|---|---|
| [Cursor 3 リリース](https://www.infoq.com/news/2026/04/cursor-3-agent-first-interface/) | 2026-04-02 | エージェントファースト設計に全面刷新 |
| Cursor 3.2 `/multitask` | 2026-04-24 | 並列サブエージェント生成コマンド |

### GitHub Copilot / Microsoft

| ニュース | 日付 | ポイント |
|---|---|---|
| [従量課金移行発表 (6/1 施行)](https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/) | 2026-04-28 | AI 開発ツールの収益モデル転換の先例 |
| [Visual Studio クラウドエージェント統合](https://www.helpnetsecurity.com/2026/04/29/microsoft-visual-studio-cloud-agent-integration/) | 2026-04-29 | IDE から直接エージェント起動 |

### OpenAI Codex

| ニュース | 日付 | ポイント |
|---|---|---|
| [並列エージェント・ブラウザプレビュー・90+ プラグイン](https://openai.com/index/codex-for-almost-everything/) | 2026-04-16 | Claude Code / Cursor との三つ巴が本格化 |

---

## エージェント設計の主要パターン

| パターン | 代表ツール | 特徴 |
|---|---|---|
| ターミナルベース | Claude Code | エディタ外で動く。CI/CD 統合しやすい |
| IDE 深部統合 | Copilot / Cursor | 文脈スイッチが少ない。既存ワークフローに乗る |
| クラウドエージェント | Codex・Managed Agents | バックグラウンド並列実行。ローカル不要 |
| MCP 連携 | Claude Code + Blender 等 | 外部ツールを自然言語で制御 |
