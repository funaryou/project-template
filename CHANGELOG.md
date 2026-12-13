# Changelog

project-template の変更履歴。既存プロジェクトへ適用するエージェントが読むことを前提に、各エントリへ「適用方法」を書きます。

## 形式

- 新しいものを上に書く。
- バージョンは `.agents/template-version` と一致させる（semver）。
  - 追加 = minor、修正 = patch、破壊的変更 = major
- 各エントリに `適用方法（旧 → 新）` を書く。既存ファイルは上書きせず、内容をマージする前提で手順を書く。
- ファイルパスはプロジェクトルートからの相対パスで書く。
- ファイルの追加・削除・移動はパスを明記する。

## 2.1.0 - 2026-12-14

> **意図**: 既存プロジェクトへ安全にマージできる形で、共有ルール（`.agents/`）と更新の自動化を追加する。
> **影響**: 生成プロジェクトに `.agents/` が追加される。`AGENTS.md` に旧 `.agents/read-log.md` の参照があれば置き換えが必要。テンプレートリポジトリ専用の CI 変更（`.github/`）は適用不要。

### Added

- `.agents/` 共有領域（エージェント非依存のルール置き場）
  - `.agents/README.md`
  - `.agents/rules/read-rule.md`: 読込・再読のルール
  - `.agents/template-version`: 適用済みテンプレートバージョン
- `CHANGELOG.md`: この変更履歴
- `.github/workflows/notify-ptcli.yml`: テンプレート push 時に ptcli へ `repository_dispatch` を送信
- `.github/workflows/release-notes.yml`: master push 時に `.agents/template-version` と `CHANGELOG.md` から GitHub Release を自動作成
- `.github/pull_request_template.md`
- `AGENTS.md`: このリポジトリで作業するエージェント向けの入口ルール（CHANGELOG 更新・再読禁止）

### Changed

- `README.md`: `.agents/` とテンプレート更新手順の説明を更新

### 適用方法（2.0.0 → 2.1.0）

1. `.agents/` が無ければ作成する。
2. `.agents/rules/read-rule.md` をテンプレートからコピーする。
3. `.agents/README.md` をテンプレートからコピーする。
4. `.agents/template-version` に `2.1.0` を書く。
5. `.gitignore` に `.agents/read-log/` を追加する。
6. `AGENTS.md` に `.agents/read-log.md` への参照があれば、`.agents/read-log/<harness>/<sessionID>.md` と `.agents/rules/read-rule.md` へ置き換える。
7. 既存ファイル（AGENTS.md など）は上書きしない。テンプレートとの差分のうち、プロジェクト固有でない部分だけを追記・マージする。
