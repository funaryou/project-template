---
title: "ADR フォーマットルール"
description: "Architecture Decision Record の命名・front matter・構成・status の扱いを定義する"
author: "funa"
date: 2026-12-14
version: "0.1.0"
status: draft
tags:
  - documentation
  - architecture
  - adr
  - rule
---

# ADR — 決定記録のフォーマット

> **目的**: 設計判断を1決定1ファイルで残し、後から「なぜそう決めたか」を辿れるようにする。
> **対象**: `doc/materials/architecture/decisions/` に ADR を作成・更新するすべての開発者・AI。

---

## 1. 基本原則

- 1 決定 1 ファイル。複数の決定を1ファイルにまとめない。
- 決定した時点で書く。セッション終了時にまとめて書かない。
- 決定を変えたら既存ファイルを書き換えず、新しい ADR を追加して旧 ADR を `superseded` にする。
- 実装の詳細や手順は書かない。判断とその理由を書く。

---

## 2. 置き場所と命名

- 置き場所: `doc/materials/architecture/decisions/`
- ファイル名: `NNNN-kebab-case.md`（例: `0001-use-adr.md`）
- `NNNN` は 4 桁の連番。既存の最大番号 + 1 を使う。

---

## 3. front matter

`md-rule.md` の必須フィールドに加え、ADR では `status` に ADR 固有の値を使う。

| フィールド | 値 |
|---|---|
| `title` | 決定の要約（例: "ADR で決定を記録する"） |
| `description` | 何を決めたかの一文要約 |
| `author` | 決定した人（AI の場合はモデル名） |
| `date` | 決定日（`YYYY-MM-DD`） |
| `version` | 文書の版（初版は `0.1.0`） |
| `status` | `proposed` / `accepted` / `superseded` |
| `superseded_by` | `status: superseded` のとき、後継 ADR のファイル名（任意） |
| `tags` | 関連タグ（任意） |

- `proposed`: 提案中。合意前。
- `accepted`: 採用済み。この決定に従う。
- `superseded`: 後継 ADR に置き換えられた。本文は残す。

---

## 4. 構成

```markdown
# ADR-NNNN: {決定の要約}

## 背景

{決定が必要になった状況・制約}

## 決定

{採用した案を一文で}

## 理由

{採用した理由。比較した案との差}

## 影響

{良い影響・悪い影響・移行作業など}

## 代替案

{検討して却下した案と却下理由}（任意）
```

---

## 5. フォーマットチェックリスト

### ADR（`NNNN-kebab-case.md`）
- [ ] ファイル名が `NNNN-kebab-case.md` で、番号が重複していない
- [ ] front matter に必須フィールドがある
- [ ] `status` が `proposed` / `accepted` / `superseded` のいずれか
- [ ] `superseded` の場合、`superseded_by` に後継ファイル名がある
- [ ] 背景・決定・理由・影響が書かれている
- [ ] 1 ファイル 1 決定になっている
