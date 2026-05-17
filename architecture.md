# Architecture

## 設計方針

### Why Claude Code (CLI) + Obsidian, not Streamlit

- 常駐プロセスを持たない。必要なときに `claude` を叩く方式
- データの正はObsidian Vault。SQLiteも持たない。markdown frontmatter（YAML）で構造化
- 既存のObsidian + MCPワークフローに統合される
- 運動中の表示は静的HTMLで、外部依存なし（CDN不要）

### Why static HTML for timer

- スマホで開けば動く
- Web Speech APIだけでTTS実装可能
- ファイル単体なのでスマホへの転送が容易（HTTPサーバ・ファイル共有・AirDrop等）
- Wake Lock APIで画面ロック防止

### Why catalog YAML for menus

- 安全タグでフィルタリングできる
- 新規メニューの追加が宣言的
- skillのプロンプトサイズを抑制（毎回全種目をテキストで列挙しなくて済む）

## データフロー

```
┌──────────────────┐
│ ユーザー入力      │ ─── "今日の稽古"
└────────┬─────────┘
         ▼
┌──────────────────┐    ┌──────────────────────┐
│ Claude Code      │ ─→ │ SKILL.md読み込み      │
│ + zygm-exercise- │    └──────────────────────┘
│   coach Skill    │ ─→ ┌──────────────────────┐
└────────┬─────────┘    │ paths.yaml読み込み    │
         │              └──────────────────────┘
         │              ┌──────────────────────┐
         │           ─→ │ _state.md読み込み     │
         │              │ （cumulative_days等） │
         │              └──────────────────────┘
         ▼
┌──────────────────┐
│ 体調5項目ヒアリング│
└────────┬─────────┘
         ▼
┌──────────────────┐    ┌──────────────────────┐
│ メニュー生成      │ ─→ │ menu_catalog.yaml    │
│  安全制約適用     │    │ から選定             │
│  レベル別構成      │    └──────────────────────┘
└────────┬─────────┘
         ▼
┌──────────────────┐
│ 書き出し          │
│  ① 日次md         │ ─→ <vault>/Diary/exercise/YYYY-MM-DD.md
│  ② timer.html     │ ─→ <vault>/Diary/exercise/timer.html
└──────────────────┘
```

完了報告時:

```
┌──────────────────┐
│ "完了"            │
└────────┬─────────┘
         ▼
┌──────────────────┐
│ _state.md更新     │ ─→ cumulative_days++
│                  │    streak判定（前日状態を見る）
│                  │    last_session_*更新
└──────────────────┘
         ▼
┌──────────────────┐
│ 日次md更新        │ ─→ status: completed
│                  │    完了後の記録欄に追記
└──────────────────┘
```

## 安全制約の二層構造

```
Layer 1: SKILL.md「2. 絶対遵守の安全制約」
  → 抽象的な原則（ジャンプ禁止、バルサルバ禁止 等）
  → Claudeの判断に常時影響する

Layer 2: menu_catalog.yaml の safety_tags
  → 各メニューの属性タグ
  → フィルタリングのロジックで使う
```

新しい禁忌が判明したら:
1. Layer 1 の SKILL.md に原則を追記
2. Layer 2 で抵触する種目を削除 or level_minを上げる
3. 必要なら新しい safety_tag を導入

## レベル進行

cumulative_days をベースに、SKILL.mdの表に従って自動的に進級する。streak（連続日数）は装飾的指標で、進級判定には使わない。これは「体調が悪い日に無理して連続を維持する」インセンティブを排除するため。

## 月次レポート

月末に Claude Code が `<vault>/Diary/exercise/` 配下の日次mdをスキャンし、frontmatterを集計してレポートを生成する。出力先は `<vault>/Articles/Note/yuraiki/drafts/` とするが、Note公開を前提とせず「個人記録の月次まとめ」として位置づける。

公開する判断をした時点で、個人特定情報（体重実数値・既往の固有名）をマスクする処理を別途実施する。

## 拡張余地

- TTSの台詞バリエーション拡充
- Apple Watch / Fitbit連携で心拍・歩数自動取り込み（MVP後）
- 落語演目との紐付け（オプションフラグでON）
- 与太さん×じゅげむ演出モード（明示的にONで切替）
- Obsidian Dataviewによる体調指標のグラフ表示
