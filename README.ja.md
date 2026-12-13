# Living Documentation（ユビキタス言語＆コンテキストマップ）

[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [繁體中文（台灣）](README.zh-TW.md) | **日本語**

ドメイン駆動設計（DDD）の **ユビキタス言語（Ubiquitous Language）** から **境界づけられたコンテキスト（Bounded Context）**、**コンテキストマップ（Context Map）** までを段階的に生成し、コードベースと歩調を合わせて継続更新できる「生きているドキュメント（Living Documentation）」スキルパッケージです。**Claude（Claude Code）、GPT（Codex）、Gemini（Gemini CLI・Antigravity）、Qwen（Qwen Code）** および各種 Web チャットで利用できます。

## 2 ステップ・ワークフロー概要

```text
[Step 1] プロジェクト説明（イベントストーミング結果の添付を推奨）
   │
   ▼  ubiquitous-language-ja（または他言語版）
   └─▶ terminology-manual/ubiquitous_language.md
       （ユビキタス言語用語集、推奨ドメイン名、集約 Aggregate、ドメインイベント等）
   │
   ▼  bounded-contexts-and-context-map-ja
[Step 2] terminology-manual/bounded-contexts-and-context-map-ja.md
       （境界づけられたコンテキスト 5 項目仕様、As-Is / To-Be マップ、統合・腐敗防止ルール）
```

## 収録スキル一覧

| スキル | 言語 | 入力 | 出力ドキュメント |
|---|---|---|---|
| `ubiquitous-language-ja` | 日本語 | プロジェクト説明、PRD、コードベース *（イベントストーミング併用で高精度化）* | `terminology-manual/ubiquitous_language.md` — 生きている用語集、推奨クラス／メソッド名、集約、ドメインイベント、同音異義語比較 |
| `bounded-contexts-and-context-map-ja` | 日本語 | `ubiquitous_language.md` と確定ドメイン名（＋プロジェクト説明） | `terminology-manual/bounded-contexts-and-context-map-ja.md` — コンテキスト 5 項目仕様、サブドメイン分類、9 パターン As-Is / To-Be マップ |
| `ubiquitous-language-en` / `bounded-contexts-and-context-map-en` | English | 同上 | 英語版 |
| `ubiquitous-language-ko` / `bounded-contexts-and-context-map-ko` | 한국어 | 同上 | 韓国語版 |
| `ubiquitous-language-zh-cn` / `bounded-contexts-and-context-map-zh-cn` | 简体中文 | 同上 | 簡体字中国語版 |
| `ubiquitous-language-zh-tw` / `bounded-contexts-and-context-map-zh-tw` | 繁體中文（台灣） | 同上 | 繁体字中国語（台湾）版 |

## 各スキルの主な生成内容

### 1. `ubiquitous-language-ja`（ユビキタス言語ジェネレーター）
プロジェクト説明（イベントストーミング結果があればさらに精緻）をもとに **`terminology-manual/ubiquitous_language.md`** を生成・維持します：
- **コアドメイン用語集**：業務定義、行為者（7 活動タイプ）、対象、前提条件、実例
- **推奨ドメイン名と集約（Aggregate）**：業務概念に一致したクラス名・メソッド名・集約・過去形ドメインイベント提案
- **コンテキスト別同音異義語比較**：4 カテゴリスキャンで「同じ語・違う意味」の齟齬を事前検知
- **未確定事項と変更履歴**：推測を断定せず `（仮定）` として企画レビュー議題に分離

### 2. `bounded-contexts-and-context-map-ja`（コンテキスト＆マップ生成）
Step 1 で作成したユビキタス言語とドメイン名をもとに **`terminology-manual/bounded-contexts-and-context-map-ja.md`** を生成・維持します：
- **境界づけられたコンテキスト導出**：サブドメイン分類（`Core`/`Supporting`/`Generic`）、3 シグナル検査、分割禁止ガードレールで境界を確定
- **5 項目コンテキスト仕様**：所有権、書き込み権（Source of Truth）、Inbound/Outbound 契約、境界外スコープ
- **As-Is / To-Be コンテキストマップ**：交渉力・調整コスト・コア汚染リスクから 9 つの DDD パターン（`ACL`、`OHS/PL`、`C/S`、`SK`、`CF`、`Partnership`、`Separate Ways`、`Big Ball of Mud`）を判別し、Mermaid 図と禁止ルールを明文化
- **双方向同期**：コンテキストの分割・統合時に `ubiquitous_language.md` の更新項目も併せて提案

## インストール方法

標準 `SKILL.md` 形式のため、**Claude・GPT（Codex）・Gemini（CLI・Antigravity）・Qwen（Qwen Code）** すべてで動作します。

### 1. `npx`（`skills` CLI）で一括インストール（推奨）

**Claude・GPT（Codex）・Gemini（CLI/Antigravity）・Qwen すべてに日本語版を一括インストール：**

```bash
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity qwen-code -s ubiquitous-language-ja bounded-contexts-and-context-map-ja --copy -y
```

**プラットフォーム別インストール：**

| プラットフォーム / モデル | Agent ID | グローバルインストールコマンド（日本語版） | インストール先 |
|---|---|---|---|
| **Claude**（Claude Code） | `claude-code` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s ubiquitous-language-ja bounded-contexts-and-context-map-ja --copy -y` | `~/.claude/skills/` |
| **GPT**（OpenAI Codex CLI） | `codex` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s ubiquitous-language-ja bounded-contexts-and-context-map-ja --copy -y` | `~/.codex/skills/` |
| **Gemini**（Gemini CLI・Antigravity） | `gemini-cli`, `antigravity` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s ubiquitous-language-ja bounded-contexts-and-context-map-ja --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Qwen**（Qwen Code CLI） | `qwen-code` | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a qwen-code -s ubiquitous-language-ja bounded-contexts-and-context-map-ja --copy -y` | `~/.qwen/skills/` |

> 現在のプロジェクトのみに入れる場合は `-g` を外してください。全言語版を一括導入する場合は `-s "*"` を指定します。更新は `npx skills update -g` で行えます。

### 2. Claude Code プラグインとしてインストール
```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3. Web チャット（ChatGPT・Claude.ai・Gemini・Qwen Chat）で CLI なし利用
以下の `SKILL.md` を Custom GPT / Claude Project / Gemini Gem またはチャットに添付し、プロジェクト説明と一緒に送信してください：
- Step 1：`skills/ubiquitous-language-ja/SKILL.md`
- Step 2：`skills/bounded-contexts-and-context-map-ja/SKILL.md`

## 使い方

| プラットフォーム | 呼び出し方 |
|---|---|
| **Claude Code / Gemini CLI / Antigravity / Qwen Code** | `/ubiquitous-language-ja` → `/bounded-contexts-and-context-map-ja` を入力 |
| **GPT（OpenAI Codex CLI）** | `$ubiquitous-language-ja` → `$bounded-contexts-and-context-map-ja` を入力 |
| **Web チャット** | `SKILL.md` を添付して下記 Step 1・Step 2 のプロンプトとプロジェクト説明を送信 |

### Step 1：ユビキタス言語・ドメイン名・集約の作成
```text
/ubiquitous-language-ja
以下のプロジェクト説明とイベントストーミング結果をもとに、ユビキタス言語・推奨ドメイン名・集約を
terminology-manual/ubiquitous_language.md として整理してください。
```

### Step 2：境界づけられたコンテキスト＆コンテキストマップの作成
```text
/bounded-contexts-and-context-map-ja
terminology-manual/ubiquitous_language.md と確定ドメイン名を参照し、
境界づけられたコンテキストと As-Is / To-Be コンテキストマップを作成してください。
```

## プライバシーとライセンス
本パッケージは純粋な Markdown 指示書のみで構成されており、コード実行・外部通信・データ収集は一切行いません（詳細は [PRIVACY.md](PRIVACY.md)）。  
[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
