# AGENTS.md

このリポジトリは project-template（配布用テンプレート）です。詳細ルールは必要なときだけ参照してください。

## 常に守るルール

- 配布物（`doc/`、`skills/`、`.agents/`）を変更したら、同じコミットで `CHANGELOG.md` に追記し、`.agents/template-version` を更新する。
  - 詳細: `.agents/rules/changelog-rule.md`
- 一度読んだファイルは再読しない。再読前に変更を確認する。
  - 詳細: `.agents/rules/read-rule.md`
- 既存ファイルは上書きせず、プロジェクト固有の内容を残してマージする。
- 長期的に残す判断をしたら、その場で ADR を書き、決定台帳（`doc/materials/architecture/decisions/decision-ledger.hm.md`）に 1 行追記する。台帳は要約のみ、詳細は個別 ADR を参照する。
  - 詳細: `.agents/rules/adr-rule.md`
- ツールの返り値は必要範囲・集計値のみ返し、全文が必要ならファイルに保存してパスだけ参照する。
- 長時間のセッションでは作業の区切りで compaction を実行する。
- 非自明なロジックにはテストを書き、テストは実装と同じチェンジに含める。
  - 詳細: `.agents/rules/testing-rule.md`
- レビュー前に CI を通し、レビュー記録は `doc/materials/review/` に残す。
  - 詳細: `.agents/rules/review-rule.md`

## 参照

- 文書の規約: `doc/RULE.md`、`doc/rules/`
- ディレクトリ構成: `README.md`
