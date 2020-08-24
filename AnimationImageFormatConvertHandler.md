## 対象メディアファイル
- animated WebP等、アニメーションを含む画像。
- メディアタイプが `image/png` または `image/webp` 。

## 機能
- アニメーションgifに変換。

## アンダースコア名
`animation_image_format_convert`

## 実験的機能
デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。
```
handler:
  animation_image_format_convert:
    disable: false
```

## 対象イベント
- `pre_upload`
- `pre_thumbnail`
