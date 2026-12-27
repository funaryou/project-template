# ADR 記録ルール

- 長期的に残す判断（技術選定、構造、ルール、外部連携方針など）をしたら、その場で ADR を書く。セッション終了時にまとめて書かない。
- 置き場所は `doc/materials/architecture/decisions/`。命名・front matter・構成は `doc/rules/adr-rule.md` に従う。
- 既存 ADR は書き換えない。決定を変えたら新しい ADR を追加し、旧 ADR の `status` を `superseded`、`superseded_by` を後継ファイル名にする。
- ADR を追加・更新したら、決定台帳 `doc/materials/architecture/decisions/decision-ledger.hm.md` に 1 決定 1 行（番号・決定の要約・`status`・後継）を追記／更新する。台帳には要約だけを置き、背景・理由・代替案は個別 ADR を参照する。台帳を膨らませないため、常時読み込むのは台帳のみとする。
- 些細な実装上の選択（変数名、ファイル分割など）は ADR にしない。
- 生成プロジェクトの `doc/materials/architecture/decisions/` が無ければ作成する。
