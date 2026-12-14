# Living Documentation（境界づけられたコンテキスト・ユビキタス言語・コンテキストマップ）

[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [繁體中文（台灣）](README.zh-TW.md) | **日本語**

ドメイン駆動設計（DDD）の **境界づけられたコンテキスト識別（`bounded-contexts`）→ コンテキスト別独立ユビキタス言語の精錬（`ubiquitous-language`）→ トポロジ適合コンテキストマップ作成（`contexts-map`）** を段階的に連携して生成し、コードベースの進化に合わせて継続更新する **3 段階「生きているドキュメント（Living Documentation）」スキルパッケージ**です。

**Claude（Claude Code）、GPT（OpenAI Codex）、Gemini（Gemini CLI・Antigravity）、Meta Muse（Muse・Muse Code）** および各種 Web チャット（ChatGPT、Claude.ai、Gemini Web）でそのまま動作します。

---

## 1. いつこのスキルを使うのか？（利用シーン）

1. **新規プロジェクト／MVP 実装着手直前（イベントストーミングや PRD 完成直後）**
   - コードを 1 行書く前に、**1:1 のパッケージ構造（`1 コンテキスト = 1 トップレベルパッケージ = 1 独立 DB スキーマ`）、クラス／メソッド／`Enum` 名、TDD 単体テスト用の不変条件、モジュール間イベント契約**を一気に確定させたいとき。
2. **複数エンジニアや複数の AI コーディングエージェントで並列開発に入る前**
   - 複数の開発者やサブエージェント（複数 Worktree）が同時に実装しても、ファイル競合・テーブル書き込み権限の重複・用語のブレが起きないよう物理・論理境界を切りたいとき。
3. **肥大化したモノリスや「神クラス（50 カラムの `User` / `Order`）」を分割・リファクタリングするとき**
   - 絡み合った既存コードベース（大きな泥だんご `Big Ball of Mud`）から境界を切り出し、腐敗防止層（`ACL`）とドメインに沿った命名への移行計画を立てたいとき。
4. **PM・ドメインエキスパート・開発者間の「脳内翻訳」をなくしドキュメントを生かし続けるとき**
   - 機能追加や仕様変更のたびにドキュメントを作り直さず、変更履歴（Living Changelog）と双方向同期提案によって仕様とコードを常に一致させたいとき。

---

## 2. どの順番で成果物が出力されるのか？（3 段階パイプライン）

パイプラインは **① まず境界を積極的に分割し（Step 1）→ ② 各境界内部の語彙を汚染なく 100% 独立固定し（Step 2）→ ③ 最後に境界間の接続線と防御契約を緻密に配置する（Step 3）** という因果順序で動作します。出力はすべて `terminology-manual/` 配下に保存されます。

```text
[事前入力] プロジェクト説明 / PRD / 既存コードベース（★ イベントストーミング結果の併用で最高精度）
   │
   ▼  Step 1. bounded-contexts-ja（パイプライン第 2 段階：積極的境界分割）
   ├─▶ 📄 terminology-manual/bounded-contexts.md
   │   • ピボットイベント（★）・自動ポリシー・変更周期・外部依存を基準に境界を細分化
   │   • 6 項目詳細仕様：サブドメイン等級、1:1 パッケージ＆DB スキーマ所有権、Inbound/Outbound、スコープ外
   │   • ステートレスな単純参照／タブ切替は Inbound Query に分離し、偽イベントによる下流汚染を遮断
   │
   ▼  Step 2. ubiquitous-language-ja（パイプライン第 3 段階：コンテキスト別独立言語の固定）
   ├─▶ 📄 terminology-manual/ubiquitous_language.md
   │   • bounded-contexts.md を自動参照し、コンテキストごとに 100% 独立した用語集を構築
   │   • 中核名詞（集約/エンティティ/値オブジェクト/ドメインサービス＋専用必須属性）→ 神クラス（God Class）防止
   │   • 中核動詞（Command / 過去形 Domain Event）、ステートマシン（Enum・逆遷移禁止）、不変条件（TDD 直結）
   │   • 4 カテゴリ横断スキャンによる同音異義語比較表＆未確定の検討事項（Open Questions）
   │
   ▼  Step 3. contexts-map-ja（パイプライン第 4 段階：隔離・契約パターンの全面配置）
   └─▶ 📄 terminology-manual/contexts-map.md
       • 上流 2 文書を自動参照し、全接続線（Edge）の上流／下流（U/D）方向と 9 つの DDD パターンを配置
       • デプロイ形態別に最適化：分散 MSA（Broker·Outbox·DLQ·Saga）vs モジュラーモノリス/ローカル DB（In-Process Bus·ローカル Outbox·Savepoint）
       • 2 つの Core 間の相互同期循環呼び出しを遮断、物理 FK/直接 JOIN 禁止（弱い ID 参照）、パーサー安全な Mermaid 図を出力
```

> **ショートカット利用について**：
> - 小規模機能や初期の用語整理だけなら **`ubiquitous-language-ja` の単独実行**も可能です。
> - 1 ファイルで素早く概要をまとめたい場合のために、後方互換の統合スキル（`bounded-contexts-and-context-map-*`）も同梱されています。

---

## 3. どのようなプロジェクト情報が必要か？（入力要件）

手元にある資料レベルに合わせて入力できます。**不足情報を勝手に捏造することはなく**、重要な不足項目だけを**1 回にまとめて質問**するか、「お任せで進めて」と指示すれば `（仮定）` タグを付けて **未確定事項（Open Questions）** 表へ安全に分離します。

| 入力レベル | 入力するとよいプロジェクト情報 | スキルの動作 |
|---|---|---|
| **最高精度入力（最推奨）** | **イベントストーミング成果物**（全ドメインイベント一覧、ピボットイベント `★`、自動ポリシー `A → B`、ルール束／集約、状態遷移表、未解決課題表） | **追加質問なしで即座に完全な初版を生成**し、文書内の `?`・`不明`・`（仮定）` を漏れなく未確定事項表へ移管 |
| **自由記述 / PRD 仕様書** | 下記 **5 つの要素**をわかる範囲で記述：<br>1. **プロダクト目的と主要フロー**：誰のどんな課題を解くか＋代表シナリオ 1〜3 件<br>2. **アクターとルール決定権者**：ユーザー、運用者、自動ルール／AI エージェント、チーム体制（複数チーム vs 個人／小規模チーム）<br>3. **主要な状態遷移と不変ルール**：中核対象がたどる段階と絶対に破れない業務制約<br>4. **外部連携とデプロイ形態**：外部 API／ローカルファイル／レガシー有無＋**分散 MSA vs モジュラーモノリス／ローカル単一 DB**<br>5. **現在の課題・紛らわしい用語**：領域ごとに意味が変わる言葉、デプロイ渋滞、連鎖障害箇所 | 記載済み情報を自動抽出し、**不足している重要項目のみを 1 回にまとめて質問** |
| **既存コードベース** | ローカルリポジトリまたは `src/` と DB スキーマディレクトリを指定 | パッケージ・エンティティ・テーブル・外部クライアントを先にスキャンし、7-2 節で既存アンチパターン命名と対比 |

---

## 4. 対応言語一覧（5 言語・各地域の開発現場標準用語に最適化）

| 言語 | Step 1：境界識別 | Step 2：独立言語精錬 | Step 3：コンテキストマップ | 現地エンジニア標準用語の特徴 |
|---|---|---|---|---|
| **日本語 (`-ja`)** | `bounded-contexts-ja` | `ubiquitous-language-ja` | `contexts-map-ja` | エヴァンス／ヴァーノン邦訳準拠（`ユビキタス言語`、`境界づけられたコンテキスト`、`集約`、`値オブジェクト`、`腐敗防止層`） |
| **한국어 (`-ko`)** | `bounded-contexts-ko` | `ubiquitous-language-ko` | `contexts-map-ko` | 바운디드 컨텍스트, 유비쿼터스 언어, 애그리거트, 도메인 서비스, 부패 방지 계층(`ACL`), 불변식 |
| **English (`-en`)** | `bounded-contexts-en` | `ubiquitous-language-en` | `contexts-map-en` | `Bounded Context`, `Ubiquitous Language`, `Aggregate`, `Domain Service`, `ACL`, `OHS/PL`, `Invariants` |
| **简体中文 (`-zh-cn`)** | `bounded-contexts-zh-cn` | `ubiquitous-language-zh-cn` | `contexts-map-zh-cn` | 中国本土標準（`统一语言`、`限界上下文`、`值对象`、`枚举`、`防腐层`、`共享内核`、`代码库`、`单测`） |
| **繁體中文 (`-zh-tw`)** | `bounded-contexts-zh-tw` | `ubiquitous-language-zh-tw` | `contexts-map-zh-tw` | 台湾開発現場標準（`通用語言`、`限界上下文`、`值物件`、`列舉`、`防腐層`、`共享核心`、`程式碼庫`） |

---

## 5. インストール方法

### 1）`npx`（`skills` CLI）で一括インストール（推奨）

```bash
# 日本語 3 段階パイプラインのみをインストール（Claude Code + Codex + Gemini CLI + Antigravity）
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s bounded-contexts-ja ubiquitous-language-ja contexts-map-ja --copy -y

# 全言語版を一括インストールする場合
npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code codex gemini-cli antigravity -s "*" --copy -y
```

| プラットフォーム / モデル | インストールコマンド（日本語 3 スキル例） | インストール先 |
|---|---|---|
| **Claude**（Claude Code） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a claude-code -s bounded-contexts-ja ubiquitous-language-ja contexts-map-ja --copy -y` | `~/.claude/skills/` |
| **GPT**（OpenAI Codex CLI） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a codex -s bounded-contexts-ja ubiquitous-language-ja contexts-map-ja --copy -y` | `~/.codex/skills/` |
| **Gemini**（Gemini CLI・Antigravity） | `npx -y skills add Jinhan-Han-Jeremy/ubiquitous-context-map -g -a gemini-cli antigravity -s bounded-contexts-ja ubiquitous-language-ja contexts-map-ja --copy -y` | `~/.agents/skills/`, `~/.gemini/config/skills/` |
| **Meta Muse**（Muse・Muse Code） | `skills/<スキル名>/SKILL.md` を `~/workspace/skills/<スキル名>/SKILL.md` に配置、または Muse チャットに貼り付けて記憶させる | `~/workspace/skills/` *（または `~/workspace/custom-skills/`）* |

> 現在のプロジェクトのみに導入する場合は `-g` を外してください。更新は `npx skills update -g` で行えます。

### 2）Claude Code プラグインとしてインストール

```text
/plugin marketplace add Jinhan-Han-Jeremy/ubiquitous-context-map
/plugin install living-documentation@pathcraft
```

### 3）Web チャット（ChatGPT・Claude.ai・Gemini Web・Meta Muse Web/App）で CLI なし利用

`skills/bounded-contexts-ja/SKILL.md` → `skills/ubiquitous-language-ja/SKILL.md` → `skills/contexts-map-ja/SKILL.md` を順番に添付・貼り付けし、下記のプロンプト例と一緒に送信してください。

---

## 6. 実践プロンプト例（コピー＆ペースト用）

> **呼び出しプレフィックス**：
> - **Claude Code / Gemini CLI / Antigravity / Meta Muse**：`/スキル名`（例：`/bounded-contexts-ja`）
> - **OpenAI Codex CLI**：`$スキル名`（例：`$bounded-contexts-ja`）

### A. 王道 3 段階パイプライン実行（イベントストーミングまたは詳細 PRD がある場合）

**Step 1 ― 境界づけられたコンテキストの細分化と物理隔離仕様の作成（`bounded-contexts.md`）**
```text
/bounded-contexts-ja
以下のプロジェクト説明とイベントストーミング結果をもとに、ピボットイベント・ポリシートリガー・
変更周期・外部依存を基準に境界を細分化し、terminology-manual/bounded-contexts.md を生成してください。
（デプロイ形態：ローカル単一 SQLite ベースのモジュラーモノリス / または分散マイクロサービス）

[ここにプロジェクト説明とイベントストーミング内容を貼り付け]
```

**Step 2 ― コンテキスト別 100% 独立ユビキタス言語と TDD 不変条件の精錬（`ubiquitous_language.md`）**
```text
/ubiquitous-language-ja
生成された terminology-manual/bounded-contexts.md と上記のイベントストーミング内容をもとに、
各コンテキスト内部の名詞（集約/エンティティ/値オブジェクト/ドメインサービス）、動詞（Command/Domain Event）、
ステートマシン（Enum）、専用必須属性と不変条件を独立定義して terminology-manual/ubiquitous_language.md を作成してください。
```

**Step 3 ― 全接続線の隔離・契約コンテキストマップの作成（`contexts-map.md`）**
```text
/contexts-map-ja
terminology-manual/bounded-contexts.md と terminology-manual/ubiquitous_language.md を読み込み、
全コンテキスト間の上流／下流（U/D）依存方向、9 つの DDD パターン（OHS/PL、ACL 等）、失敗補償戦略、
境界侵犯禁止ルールと Mermaid 図を含む terminology-manual/contexts-map.md を作成してください。
```

---

### B. シーン別活用プロンプト例

**シーン 1 ― 企画アイデア段階から仮定付きの設計ドラフトを素早く作りたいとき**
```text
/bounded-contexts-ja
中古ブランド品の委託販売・真贋鑑定・精算プラットフォームを作ります。出品者が商品を預けると鑑定士が真贋判定と
ランク付けを行い、購入者が決済するとエスクロー預かりとなり、配達完了 7 日後に手数料を引いて出品者へ精算します。
少人数チームの PostgreSQL モジュラーモノリスで始めます。未確定の仕様はお任せで進め、（仮定）を付けて未確定事項表に出してください。
```

**シーン 2 ― 既存のモノリスコードベースを解析して境界分割と悪しき命名を洗い出したいとき**
```text
/bounded-contexts-ja
このリポジトリの src/ 配下のドメインコードと DB スキーマをスキャンして密結合ボトルネックを診断し、
モジュラーモノリス分割に向けた terminology-manual/bounded-contexts.md を作成してください。
```
*（続けて `/ubiquitous-language-ja` を実行すると、既存のレガシークラス・メソッド名が `避けるべき命名 / 既存コード` 列に自動対比されます。）*

**シーン 3 ― 機能追加に伴い生きているドキュメントを増分更新したいとき**
```text
/bounded-contexts-ja
既存の terminology-manual/ ドキュメントの合意内容を維持したまま、新しく「パートナー紹介報酬・精算」機能を
追加します。既存コンテキストに含めるか新しい Bounded Context として分離するか判定して bounded-contexts.md を更新し、
ubiquitous_language.md と contexts-map.md で同期更新すべき項目も提示してください。
```

---

## プライバシーとライセンス

本パッケージは純粋な Markdown 指示書（`SKILL.md`）のみで構成されており、コード実行・外部通信・データ収集は一切行いません（詳細は [PRIVACY.md](PRIVACY.md)）。  
[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
