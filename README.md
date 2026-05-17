# exercise-coach

じゅげむ（Zygm）の自宅運動を毎朝コーチングするClaude Code駆動プロジェクト。

## アーキテクチャ

```
[朝] Claude Code (CLI)
  └ zygm-exercise-coach Skill 起動
      ├ 体調ヒアリング（5項目）
      ├ メニュー生成（安全制約 + カタログ参照）
      └ 出力
          ├ Obsidian: Diary/exercise/YYYY-MM-DD.md
          └ Obsidian: Diary/exercise/timer.html

[運動中] スマホ
  └ timer.html を開く（タイマー＋音声ガイド＋次動作表示）

[完了後] Claude Code
  └ 「完了」報告 → _state.md と日次md更新

[月末] Claude Code
  └ 月次レポート → Articles/Note/yuraiki/drafts/ へ
```

## ファイル構成

```
exercise-coach/
├── CLAUDE.md                     # Claude Code向けプロジェクト案内
├── README.md                     # このファイル
├── .gitignore
├── .claude/
│   └── skills/
│       └── zygm-exercise-coach/
│           ├── SKILL.md          # 安全制約・三本柱・ワークフロー
│           └── templates/
│               └── timer-template.html
├── config/
│   ├── paths.yaml.example        # パス設定テンプレ（コミット対象）
│   ├── paths.yaml                # 実際のパス（gitignore）※自分で作成
│   └── menu_catalog.yaml         # 事前承認済み運動カタログ
└── docs/
    └── architecture.md
```

## セットアップ

### 1. プロジェクトの配置

このフォルダ一式を `C:\Users\<USERNAME>\exercise-coach\` に展開する。

### 2. パス設定

```powershell
cd C:\Users\<USERNAME>\exercise-coach
copy config\paths.yaml.example config\paths.yaml
```

`config\paths.yaml` を開き、`obsidian_vault` を実際のVaultパスに書き換える。例:

```yaml
obsidian_vault: "C:/Users/<USERNAME>/Documents/ObsidianVault"
```

### 3. Obsidianに運動記録ディレクトリを作成

Vault配下に以下を作成しておく:

```
<vault>/Diary/exercise/
<vault>/Articles/Note/yuraiki/drafts/   # 月次レポート用（既存ならOK）
```

### 4. 起動

プロジェクトフォルダで `claude` を実行し、起動フレーズを入力:

```
今日の稽古
```

または:

```
朝の稽古を始める
```

Skillが体調をヒアリングし、メニューを生成して、`timer.html` と `YYYY-MM-DD.md` を書き出す。

### 5. スマホでtimer.htmlを開く

PCとスマホを同じWiFiにつなぎ、ファイル共有 or 簡易ファイルサーバでtimer.htmlを開く。最も簡単な方法:

```powershell
cd <vault>\Diary\exercise
python -m http.server 8000
```

スマホブラウザで `http://<PCのLAN IP>:8000/timer.html` を開く。

### 6. 運動を実施

タイマーの指示に従って実施。種目開始時に音声ガイド（Web Speech API）が動作する（ミュートも可）。

### 7. 完了報告

Claude Codeに戻り「完了」と入力すると、`_state.md` と日次mdが更新される。

## 安全に関する重要事項

このプロジェクトは医療アドバイスではない。各種運動メニューは安全制約に基づいて設計されているが、新たな症状や違和感が出た場合は中止し、必要に応じて主治医に相談すること。

特に以下に該当する日は実施しないか、レベルを下げること:

- 強い倦怠感・発熱
- 胸痛・動悸の異常
- ヘルニア症状の急な悪化
- 関節の鋭い痛み

## 安全制約の追加・更新

主治医から新たな禁忌指示があった場合、`.claude/skills/zygm-exercise-coach/SKILL.md` の「2. 絶対遵守の安全制約」セクションに追記する。それに応じて `config/menu_catalog.yaml` の該当エントリを削除または `level_min` を上げて調整する。

## 月次レポート公開時の注意

月次レポートをNote.comなどに公開する場合、本人特定につながる情報は事前にマスクすること:

- 具体的な体重数値 → 「BMI推移」や定性表現に置換
- 既往症の固有名 → 「メタボリックシンドローム傾向」「消化器系の既往」など抽象化
- 通院先・薬剤名 → 公開しない

デフォルトでドラフトには実数値が入る想定。公開する判断をした時点で置換する。

## ライセンス

個人利用のみ。本人以外への配布は想定していない。
