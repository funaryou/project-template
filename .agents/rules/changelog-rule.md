# 変更履歴ルール

- project-template の配布物（`doc/`、`skills/`、`.agents/` など）を変更したら、同じコミットで `CHANGELOG.md` に追記する。
- バージョンは semver で上げ、`.agents/template-version` も同じ値に更新する。
  - 追加 = minor / 修正 = patch / 破壊的変更 = major
- 各エントリに `適用方法（旧 → 新）` を書く。既存プロジェクトへ反映するエージェントが読む。
- バージョン見出しの直下に `意図` と `影響`（生成プロジェクトへの影響の有無）を1〜2行で書く。
- `.agents/template-version` を更新すると、master push 時に GitHub Release が自動作成される（`.github/workflows/release-notes.yml`）。
- ファイルパスはプロジェクトルートからの相対パスで書く。
- 既存ファイルを上書きする前提の手順は書かない。マージ手順を書く。
