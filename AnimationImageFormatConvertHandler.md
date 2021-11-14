## 対象メディアファイル

- animated WebP等、アニメーションを含む画像。
- メディアタイプが `image/png` または `image/webp` 。

## 機能

- アニメーションgifに変換。
- [[MastodonController]]でのみ有効。

## 実験的機能

デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。

```yaml
handler:
  animation_image_format_convert:
    disable: false
```

## アンダースコア名

`animation_image_format_convert`

## 対象イベント

- [[イベント]] `pre_upload`
- [[イベント]] `pre_thumbnail`

## 関連する設定項目

- [[/handler/animation_image_format_convert/webp|メディアファイルに関する設定項目#handleranimation_image_format_convertwebp]]
