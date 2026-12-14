---
title: "decisions"
description: "設計判断の記録（ADR）を置くディレクトリ"
author: "funa"
date: 2026-12-14
version: "0.1.0"
status: draft
tags:
  - architecture
  - adr
---

# decisions

設計判断を 1 決定 1 ファイルで記録します（ADR: Architecture Decision Record）。

- ファイル名: `NNNN-kebab-case.md`（例: `0001-use-adr.md`）
- `status`: `proposed` / `accepted` / `superseded`
- 決定を変えたら既存ファイルは残し、新しい ADR を追加して旧 ADR を `superseded` にします。

フォーマットの詳細は `doc/rules/adr-rule.md` を参照してください。
