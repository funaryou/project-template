---
name: github-actions
description: GitHub Actions の CI・セキュリティ・レビュー支援テンプレートを生成する。
license: Proprietary
compatibility: opencode
metadata:
  domain: ci
  audience: project
  output: workflow-template
---

## What I do

生成プロジェクト向けの GitHub Actions テンプレート（CI、セキュリティ、レビュー支援）と導入メモを提供します。

## When to use me

- 新しいプロジェクトに CI を入れたいとき
- CodeQL・Dependabot・secret scanning を有効にしたいとき
- PR のレビュー支援（AI レビュー、静的チェック）を整えたいとき

## 導入順

1. `ci.yml`: lint / typecheck / test を最初に入れる。
2. `codeql.yml` + `dependabot.yml`: セキュリティの自動チェック。
3. リポジトリ設定で secret scanning と Copilot code review を有効にする。
4. 必要になったら reviewdog / Danger JS を足す。

---

## ci.yml（Node.js の例）

言語に合わせて `setup-node` とコマンドを置き換える。

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint --if-present
      - run: npm run typecheck --if-present
      - run: npm test
```

## codeql.yml

```yaml
name: CodeQL
on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: "0 3 * * 1"
jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript-typescript
      - uses: github/codeql-action/analyze@v3
```

- `languages` はリポジトリに合わせる（例: `python`, `go`, `ruby`）。

## dependabot.yml（`.github/dependabot.yml`）

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

## secret scanning

- ワークフローではなくリポジトリ設定で有効にする（Settings → Code security）。
- push protection も有効にする。

## レビュー支援

- GitHub Copilot code review: リポジトリ設定で有効化（既製品。自作 bot は必要になってから）。
- reviewdog: lint 結果を PR のインラインコメントにする場合に導入する。

```yaml
      - uses: reviewdog/action-eslint@v1
        with:
          reporter: github-pr-review
```

## 注意

- Actions はメジャーバージョンタグ（`@v4`）で固定し、必要なら SHA 固定にする。
- `permissions` は最小限にする（デフォルトは `contents: read`）。
- 秘密情報は Secrets に置き、ワークフローに直書きしない。
