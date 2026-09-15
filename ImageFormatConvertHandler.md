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

## 🔴 HEIF（`.heic` / `.heif`）は受け付けません（5.37.1 以降）

**libheif の未修正の脆弱性**（[GHSA-x8r2-mggj-j6wr](https://github.com/strukturag/libheif/security/advisories/GHSA-x8r2-mggj-j6wr) ほか。修正は libheif 1.23.4 以降）に追随し、**HEIF の取り込みを一時停止しています。**Mastodon 4.7.2 が Security として入れた措置と同じ理由ですが、**nginx が `POST /api/v[0-9]+/media` を既定でモロヘイヤへ回す構成では、利用者が上げた HEIC を最初にデコードするのはモロヘイヤ**なので、インスタンス本体側の措置だけでは塞がりません。

アップロードすると、モロヘイヤが **HTTP 422** と次の本文を返します。

```json
{"error":"HEIF 形式（.heic / .heif）の画像は、セキュリティ上の理由で現在受け付けていません。JPEG・PNG・WebP のいずれかで保存し直してからお試しください。"}
```

- ⚠ **5.37.0 までは HEIC も WebP に変換して通していました。**利用者から見ると「これまで上げられたものが上げられなくなる」変更なので、**サーバー管理者は周知を検討してください**（とくに iPhone から `.heic` のまま上げている利用者）。
- ⚠ 判定は**マジックバイト**で行っています（拡張子や `Content-Type` ではありません）。
- **解除条件**: `libheif >= 1.23.4` が利用できるようになったら、`Mulukhiya::VIPS_ALLOWED_OPERATIONS` と `Mulukhiya::Controller::BLOCKED_UPLOAD_TYPES` を元に戻してください。

## アンダースコア名

`image_format_convert`

## 対象イベント

- [[イベント]] `pre_upload`
- [[イベント]] `pre_thumbnail`

## 関連する設定項目

- [[/:controller/attachment/types/image|メディアファイルに関する設定項目#controllerattachmenttypesimage]]
