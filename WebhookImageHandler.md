## 対象とする投稿

- [[webhook]]からの投稿のみ対象。
- `attachments`要素を含む。以下、JSONペイロード例。

```json
{
  "text": "つかみ男につかまれると、体力ゲージが減少していく。",
  "attachments": [
    {
      "image_url": "https://image.example.com/image.png"
    }
  ]
}
```

## 機能

- 投稿本文と共にPOSTされたURLが指す画像ファイルを、投稿に添付する。
- 投稿先頭のものだけ。

## アンダースコア名

`webhook_image`

## 対象イベント

- [[イベント]] `pre_webhook`
