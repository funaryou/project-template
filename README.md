## project-template

`ptcli` が配布する文書・AI用スキルの原本です。テンプレートの変更は、このリポジトリの `doc/` と `skills/` に反映します。

| ディレクトリ | 用途 |
|--------------|------|
| `doc/` | 配布する文書テンプレート |
| `skills/` | 配布するAI用スキル |
| `.agents/` | エージェント共通のルール（`rules/`）と読込ログ（`read-log/`、非追跡） |
| `project/` | 既存の空ディレクトリ。npmへの配布対象外です |

## ptcliとの関係

[ptcli](https://github.com/funaryou/ptcli) は、このリポジトリの特定コミットを `assets/template/` のGit submodule（別リポジトリのコミットを固定して参照する仕組み）として使用します。

npm公開時には `doc/` と `skills/` の実ファイルを同梱するため、CLI利用者によるGitやsubmoduleの操作は不要です。

## テンプレートの更新

1. このリポジトリの `doc/`、`skills/`、`.agents/` を編集し、変更をコミットして `master` へpushします。
2. push を契機に `.github/workflows/notify-ptcli.yml` が `ptcli` へ `repository_dispatch`（`template-updated`）を送信し、`ptcli` の `release` ワークフローが submodule 更新 → テスト → バージョン更新・タグpush を自動で行います。タグpushにより `publish` ワークフローが npm へ公開します。
3. dispatch が届かなかった場合は、`ptcli` の `release` ワークフローを手動実行するか、次の手順で submodule を更新します。

```bash
# ptcliのルートで実行します
git submodule update --init --remote -- assets/template
npm test
git add assets/template
git commit -m "chore: update bundled template"
```

dispatch には project-template リポジトリの `PTCLI_DISPATCH_TOKEN` が必要です。`.github/workflows/check-template-pin.yml`（週次）が固定コミットのずれを検知します。submoduleの固定参照により、過去のCLIが使用したテンプレートを再現できます。

CLIの利用・公開手順は [ptcli README](https://github.com/funaryou/ptcli/blob/main/README.md) を参照してください。
