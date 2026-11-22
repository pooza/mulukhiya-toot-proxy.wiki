## 対象メディアファイル

- メディアタイプが `image` で始まる。
- 但し、以下を除く。
  - `image/gif`
  - アニメーションを含む画像
  - 変換後と同一のメディアタイプ
- [[MastodonController]]では、動画のサムネイルも対象に含まれる。
- 対象メディアファイルであっても、同一のメディアファイルへの変換は行わない。

## 機能

- [[/:controller/attachment/types/image|メディアファイルに関する設定項目#controllerattachmenttypesimage]]で設定したメディアタイプに変換。**デフォルトは `image/webp`**（[[MastodonController]] / [[MisskeyController]] とも）。
- ⚠ **アルファチャンネルの有無は判定していません。**かつて `/handler/image_format_convert/alpha` という設定がありましたが、判定ごと廃止されています。
- 内部的にlibvipsを使用して変換している。この為、インスタンスで本来扱えないメディアタイプも変換され、扱えるようになる。
- ⚠⚠ **ただし 5.37.1 以降、libvips に渡せるフォーマットは許可リストで絞られています**（JPEG / PNG / WebP / GIF）。許可リストの外にあるものは変換されず、そのままインスタンス本体へ渡ります。

## HEIF（`.heic` / `.heif`）は libheif 1.23.7 以上のときだけ受け付けます（5.47.1 以降）

**libheif の脆弱性**（[GHSA-x8r2-mggj-j6wr](https://github.com/strukturag/libheif/security/advisories/GHSA-x8r2-mggj-j6wr) ほか。修正は libheif 1.23.4 以降）に追随し、5.37.1 から HEIF の取り込みを止めていました。
**5.47.0 からは、起動時に libheif の版を読み、基準の版以上なら HEIF を開きます**（WebP へ変換して通す）。それより古いサーバーでは、これまでどおり受け付けません。
基準は 5.47.0 では 1.23.4 でしたが、その後も勧告が続いたため（1.23.7 で high 13 件）、**5.47.1 で 1.23.7 へ上げました。**
**nginx が `POST /api/v[0-9]+/media` を既定でモロヘイヤへ回す構成では、利用者が上げた HEIC を最初にデコードするのはモロヘイヤ**なので、インスタンス本体側の措置だけでは塞がりません。

受け付けないサーバーでアップロードすると、モロヘイヤが **HTTP 422** と次の本文を返します。

```json
{"error":"HEIF 形式（.heic / .heif）の画像は、セキュリティ上の理由で現在受け付けていません。JPEG・PNG・WebP のいずれかで保存し直してからお試しください。"}
```

- 判定の結果は、起動時に 1 回だけログへ出ます（例: `{"libheif":{"version":"1.23.6","loader":true,"safe_version":"1.23.7","enabled":false}}`）。`enabled` が false なら HEIF は閉じています。`safe_version` はそのとき使った基準の版です（5.48.0 から）。
- 5.48.0 からは、新しい勧告が出たときにリリースを待たずに、設定 `/media/heif/safe_version` で基準の版を上げられます（例: `media: {heif: {safe_version: 1.23.8}}`）。**コードの基準（1.23.7）より下げることはできません。**下げる値を書いても、コードの基準が使われます。
- 開くには、libheif 1.23.7 以上を入れてモロヘイヤを再起動してください。設定の変更は要りません。⚠ 2026-11-18 時点では、FreeBSD の quarterly の pkg は 1.23.6、Ubuntu 26.04 LTS は 1.21.2 です（LTS は修正を版の番号を変えずに取り込むので、版の判定では開きません）。
- ⚠ 判定は**マジックバイト**で行っています（拡張子や `Content-Type` ではありません）。

## アンダースコア名

`image_format_convert`

## 対象イベント

- [[イベント]] `pre_upload`
- [[イベント]] `pre_thumbnail`

## 関連する設定項目

- [[/:controller/attachment/types/image|メディアファイルに関する設定項目#controllerattachmenttypesimage]]
