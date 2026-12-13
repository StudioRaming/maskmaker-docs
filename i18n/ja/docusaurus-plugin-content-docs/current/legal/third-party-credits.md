---
id: third-party-credits
title: サードパーティ表記
sidebar_position: 920
---

# サードパーティ表記

**このページを読むと** Mask Maker に含まれる要素と外部製品の扱いがわかります。

## 同梱サードパーティコード

Mask Maker のエディタースクリプトは Unity 標準 API のみで記述されており、外部 C# ライブラリやランタイム依存はありません。

| 項目 | 状態 |
|---|---|
| 外部 C# ライブラリ | なし |
| ランタイム依存 | なし（エディター専用） |
| 必須の前提パッケージ | なし |

### Oklab 色空間（MIT）

色補間には Björn Ottosson 氏の Oklab 式（<https://bottosson.github.io/posts/oklab/>、MIT License、全文は `Oklab-LICENSE.txt`）を使用しています。

## 内蔵プリセットおよびスクリーンショットモデル表記

- **MatCapグロス 標準プリセット**: 2.1.1 同梱の 5 種プリセット（`ソフト`・`天使の輪`・`シャープ`・`トップ光`・`リム光沢`）は StudioRaming 制作のオリジナルアセットです。
- **ドキュメント画像モデル表記**: `Avatar : Chocolate rice` (MAYO)

## 参照するシェーダーについて

Mask Maker は以下のシェーダーのプロパティ名とスロット構成を参照して接続します。各シェーダーのコードやアセットは同梱されておらず、それぞれ別製品です。

| シェーダー | 関係 |
|---|---|
| lilToon | 接続対象・コード未同梱 |
| Poiyomi Toon | 接続対象・コード未同梱 |
| MingToon | 接続対象・コード未同梱（StudioRaming 別製品） |
| NiloToon | 接続対象・コード未同梱 |

各シェーダーの商標・著作権はそれぞれの権利者に帰属します。これらが未導入のプロジェクトでも Mask Maker は導入・コンパイル可能です。

## ドキュメントサイト

[Docusaurus](https://docusaurus.io/)（MIT License, Meta Platforms, Inc.）と [@easyops-cn/docusaurus-search-local](https://github.com/easyops-cn/docusaurus-search-local)（MIT License）によりオフライン検索付きで構築されています。

## お問い合わせ

studioraming@gmail.com
