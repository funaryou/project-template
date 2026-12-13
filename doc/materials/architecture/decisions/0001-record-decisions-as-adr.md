---
title: "ADR で決定を記録する"
description: "決定記録の置き場所・分割単位・status を ADR として定める"
author: "SubQ Savant 1.4 Free"
date: 2026-12-14
version: "0.1.0"
status: accepted
tags:
  - architecture
  - adr
---

# ADR-0001: 決定を ADR で記録する

## 背景

テンプレート化のロードマップで、セッション中に決まったことを doc に残す仕組みが必要になった。決定がチャットログにしか残らないと、別セッションのエージェントが前提を再構築できない。また、既存の設計資料は決定の一覧ではなく説明文なので、「なぜそう決めたか」を追いにくい。

## 決定

`doc/materials/architecture/decisions/` に 1 決定 1 ファイルで ADR（Architecture Decision Record）を置く。ファイル名は `NNNN-kebab-case.md`、`status` は `proposed` / `accepted` / `superseded` の 3 値とする。フォーマットは `doc/rules/adr-rule.md` に定義する。

## 理由

- 1 決定 1 ファイルは、決定単位で探す・参照する・supersede するのが簡単。
- status を 3 値に絞ると、有効な決定の一覧が一目で分かる。
- フォーマットを `doc/rules/` に置くと、人間と AI が同じ定義を参照できる。

## 影響

- 決定のたびにファイルが増える。窓口ルールは `.agents/rules/adr-rule.md` に置き、AGENTS.md から参照する。
- 決定を変えるときは旧 ADR を書き換えず、新規 ADR + `superseded` にするため履歴が残る。

## 代替案

- セッション終了時にまとめて記録する: 文脈を失い、書かれないまま終わりやすい。
- doc 内の任意の場所にメモする: 後から決定を列挙できず、status も持てない。
