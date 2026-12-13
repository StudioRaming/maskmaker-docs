---
id: installation
title: インストール
sidebar_position: 1
---

# インストール

**このページを読むと** Mask Maker 2.1.1 を Unity プロジェクトへ導入し、ウィンドウを開いて動作確認する手順がわかります。

## 手順

1. Unity プロジェクトに **Atelier Manager** を導入し、購入アカウントでログインします。
2. **Atelier Manager** の一覧から **Mask Maker**（`2.1.1`）の **Install / Update** を押します。ファイルは `Assets/StudioRaming/MaskMaker` の単一フォルダーに配置されます。
3. `.unitypackage` を手動でインポートする場合（`Assets → Import Package → Custom Package...`）も全項目を含めて取り込みます。
4. コンパイル完了後、上部メニュー **StudioRaming → Mask Maker** からウィンドウを開きます。

:::tip[手動インポート時は項目を外さないでください]
一部のスクリプトやエディターリソースを外して取り込むと参照エラーになります。すべてチェックしたままインポートし、不要になった場合は `Assets/StudioRaming/MaskMaker` フォルダーごと削除してください。
:::

## インストール確認

| 確認項目 | 正常な状態 |
|---|---|
| フォルダー | `Assets/StudioRaming/MaskMaker` が存在する |
| メニュー | **StudioRaming → Mask Maker** が表示される |
| コンソール | Mask Maker 関連のコンパイルエラーがない |
| ヘッダー | 右上に `ドキュメント`・`パッチノート`・言語切替（`한국어` / `English` / `日本語`）がある |

## 対応環境

| 項目 | 内容 |
|---|---|
| Unity | 2019.4 ~ Unity 6 (6000.0, 6000.3 LTS) |
| レンダーパイプライン | Built-in RP · URP |
| 動作環境 | エディター専用（ビルドには含まれません） |

Mask Maker は **エディター専用ツール** です。書き出したマスク PNG や分割メッシュのみがプロジェクトに残り、ツール本体はランタイムビルドに含まれません。

## 言語切り替え

ウィンドウ右上のドロップダウンから **한국어 / English / 日本語** を選びます。設定は EditorPrefs に保存され、他の StudioRaming ツールと共有されます。

## 1.x・2.0 からのアップグレード {#update-from-1x}

1. 作業中のプロジェクトを事前にバックアップします。
2. BOOTH で 1.x・2.0 を購入済みの方は、Atelier の **マイページ → ライセンス一覧** の他サイト連携から追加費用なしで Atelier ライセンスを取得できます。
3. 過去にソース（`.cs`）版を導入していたプロジェクトでは、2.1.1 の DLL とクラス名が重複しないよう **古いソースフォルダーを先に削除** してください。
4. **Atelier Manager** から Mask Maker 2.1.1 をインストールします。1.x・2.0 で保存済みのマスク PNG やマテリアル接続はそのまま使えます。

## データの保存先

| データ | 保存場所 | 更新時 |
|---|---|---|
| カスタムシェーダープロファイル（コンバイナー） | `<Project>/MaskMakerProfiles/*.json` | 保持 |
| 復旧データ・キャッシュ | `<Project>/Library/StudioRaming/MaskMaker/` | 保持（キャッシュ領域） |

→ [設定とプリセット](/reference/settings-and-presets)

## アンインストール

`Assets/StudioRaming/MaskMaker` フォルダーを削除するだけです。保存済みのマスク画像や分割済みメッシュは元のアバターフォルダーにそのまま残ります。

## 次のステップ

→ [最初のマスクを作る](/getting-started/first-mask)
