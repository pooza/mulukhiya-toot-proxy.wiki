# PieFedの設定項目

⚠⚠ **PieFed は `service:` 配下ではなく、トップレベルの `piefed:` です。**5.0 で他のサービスが `service/` 配下へ移った際も、PieFed は移動していません（`ginseng-piefed` が `config['/piefed/...']` を読むため）。

⚠ **接続先そのものはサーバー設定ではなく[[ユーザー設定]]です。**PieFed の URL・ユーザー・パスワード・コミュニティは**利用者ごと**に持ちます。ここで説明するのはサーバー全体の既定だけです。

## 設定例

```yaml
piefed:
  api:
    version: alpha
  hosts:
    default: piefed.social
  communities:
    limit: 100
  subject:
    max_length: 200
```

⚠ **いずれも `config/application.yaml` に既定値を持ちません**（スキーマだけ `config/schema/base.yaml` にあります）。必要なときに `local.yaml` へ書く形です。

## 詳細

### /piefed/api/version

- PieFed の API バージョン。通常は変更不要。

### /piefed/hosts/default

- 既定の PieFed サーバーの**ホスト名**。⚠ **URL ではなくホスト名**（スキーマの `format` が `hostname`）。例: `piefed.social`

### /piefed/communities/limit

- コミュニティ一覧の取得件数の上限。

### /piefed/subject/max_length

- 投稿タイトル（subject）の最大長。超えた分は省略される。

## ⚠ ユーザーごとの設定（こちらが本体）

[[モロヘイヤHOME]]の設定画面（`/mulukhiya/app/config`）から、利用者が自分で設定します。設定ファイルには書きません。

| 項目 | 内容 |
| --- | --- |
| URL | PieFed サーバーの URL |
| ユーザー | PieFed のユーザー ID |
| パスワード | PieFed のパスワード |
| コミュニティ | ブックマークの保存先コミュニティ |

⚠ **URL / ユーザー / パスワードが 3 つとも揃っていないと連携は有効になりません。**

⚠⚠ **OAuth のクライアント ID / シークレットは使いません。**かつてこのページに `oauth/client/id` などの記載がありましたが、**実装に存在しない設定**でした。認証は上記のユーザー ID とパスワードで行います。

## 関連項目

- [[PieFed]]
- [[PieFedBookmarkHandler]]
- [[PieFedClippingCommandHandler]]
- [[ユーザー設定]]

## Lemmy対応からの移行について

モロヘイヤ v4.40.0 以降、Lemmy 対応は廃止されました。Lemmy を使用していた場合は PieFed への移行を推奨します。
