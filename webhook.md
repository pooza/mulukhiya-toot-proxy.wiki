## 概要

- 拙作[tomato-shrieker](https://github.com/pooza/tomato-shrieker)からの移植。
- webhookのURLに短文のPOSTを行うと、その短文を投稿することができる。Slack Incoming Webhooksと下位互換。
- また、[[GROWI]]や[[GitHub]]に宛先として設定することも可能。

## 利用を始める

[[モロヘイヤHOME]]から「トークンの登録」を行い、利用開始する。

## URLを調べる

webhookのURLは、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/webhook`で確認する。
webhookのURLは公開せず、パスワード同様の厳重な管理をすること。

## 投稿を行う

JSONのペイロードは、Slack Incoming Webhooksのサブセット。curlを例にすると、以下の様なPOSTで実際に投稿出来る。
いずれも、実在しないフックダイジェスト（ID）には`404`を、JSONに適切な投稿本文が含まれていない場合等は`422`を返す。

### テキストのみの投稿

```sh
curl -H 'Content-Type: application/json' -X POST -d '{"text":"敵が増えてきた時に仕掛けてくるフラッシュ攻撃には気をつけろ！"}' https://mstdn.example.com/mulukhiya/webhook/xxxx
```

### 添付画像を含む投稿

attachments要素に注目。

```sh
curl -H 'Content-Type: application/json' -X POST -d '{"text":"つかみ男につかまれると、体力ゲージが減少していく。","attachments":[{"image_url": "https://image.example.com/image.png"}]}' https://mstdn.example.com/mulukhiya/webhook/xxxx
```

## ペイロード詳細

### 通常形式

```json
{
  "spoiler_text": "ネタバレ注意",
  "visibility": "unlisted",
  "text": "つかみ男につかまれると、体力ゲージが減少していく。",
  "attachments": [
    {
      "image_url": "https://image.example.com/image.png"
    }
  ]
}
```

- 通常用途には通常形式を推奨。
- `visibility` `attachments` `spoiler_text` は省略可能。

#### 公開範囲（`visibility`）

- 省略すると、WebUI「Slack互換webhook」セクションで設定した**アカウントの既定**が使われる。
- **5.34.0 から blocks 形式でも指定できる**（従来は通常形式のみ）。blocks と併記する。
- 指定できるのは次の 4 つ。Mastodon / Misskey のどちらでも同じ語で書ける。

| 指定 | Mastodon | Misskey |
|------|----------|---------|
| `public` | 公開 | パブリック |
| `unlisted` | ひかえめな公開 | ホーム |
| `private` | フォロワー | フォロワー |
| `direct` | 非公開の返信 | 指名 |

- **表に無い値を書いた場合は、アカウントの既定へ倒れる**（5.34.0 から。それ以前は
  **公開になっていた**ので、`private` のつもりが公開されることがあった）。綴りを誤ると
  意図した公開範囲にならないので、syslog に `unknown visibility` が出ていないか確認するとよい。
- `direct` は宛先を指定できないため、実質「自分だけが見える投稿」になる。

### Slack Incoming Webhooksのblocks形式

- Slack Incoming Webhooksとの互換性の為に、通常形式とは別に利用可能な形式。
- [元々の仕様](https://api.slack.com/reference/messaging/payload)
- 以下の様に、モロヘイヤではSlack Incoming Webhooksの一部の必須項目を省略してよい。
- **5.34.0 から `visibility` を併記できる**（`blocks` と同じ階層に置く）。

```json
{
  "blocks": [
    {
      "type": "header",
      "text": {
        "text": "ネタバレ注意"
      }
    },
    {
      "type": "section",
      "text": {
        "text": "つかみ男につかまれると、体力ゲージが減少していく。"
      }
    },
    {
      "type": "image",
      "image_url": "https://image.example.com/image.png"
    }
  ]
}
```

## 応答（5.36.0〜）

応答は**上流（Mastodon / Misskey）が返した投稿そのまま**だが、**落ちた添付があるときだけ** `mulukhiya` キーが足される。

```json
{
  "id": "114514",
  "content": "<p>ほげ</p>",
  "media_attachments": [],

  "mulukhiya": {
    "attachment_errors": [
      {
        "url": "https://image.example.com/big.png",
        "message": "Too large content"
      }
    ],
    "missing_attachments": 1
  }
}
```

| キー | 型 | 説明 |
| --- | --- | --- |
| `mulukhiya.attachment_errors[].url` | string | 落ちた添付の `image_url`（送信側が送った URL そのまま）。⚠ **`image_url` を持たない添付では、このキーごと付かない**（5.37.0〜。それ以前は `null` が入りうる） |
| `mulukhiya.attachment_errors[].message` | string | 落ちた理由。⚠ **人間向けの文言で、機械判定用の安定した識別子ではない**。⚠ 5.37.0〜 モロヘイヤ内部の例外は `attachment could not be processed` に丸める（サーバー内のパスや内部ホストを返さないため。原文は syslog に残る） |
| `mulukhiya.missing_attachments` | integer | 上流へ渡したのに、返ってきた投稿に載っていない添付の本数 |

- ⚠ **どちらのキーも、該当が無ければ付かない。**`mulukhiya` キー自体も同様なので、**`mulukhiya` の有無だけで「全部通った / 何かおかしい」を判定できる。**
- ⚠⚠ **`mulukhiya` 以外のキーは上流の応答そのままで、1 バイトも変えていない。**未知のキーを無視するクライアントは従来どおり動く。
- 🔴 **`missing_attachments` は主に `Idempotency-Key` の再送で出る。**添付の取得に失敗した投稿を**同じ `Idempotency-Key`** で送り直しても、上流は最初の投稿を返すだけで添付は増えない。⚠ **`missing_attachments` が付いていたら `Idempotency-Key` を変えて送り直すこと。**
- ⚠ 上流が JSON オブジェクト以外（配列・エラーページの HTML など）を返した場合は素通しするので、その形では `mulukhiya` キーは付かない。
- ⚠ **突き合わせを `attachments` の要素数でしないこと。**モロヘイヤが取り込むのは**画像 URL の本数**で、`attachments` の要素数とは一致しない。

詳細は [docs/api.md](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/docs/api.md) を参照。
