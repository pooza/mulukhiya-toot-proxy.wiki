## 対象とする投稿

- 本文中にiTunes Store / Apple Musicのトラック（またはアルバム）URLがある投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- トラック（またはアルバム）の画像を添付。

## 実験的機能

デフォルトでは無効。有効にするには、\[[設定ファイル]]に以下を記述。

```yaml
handler:
  itunes_image:
    disable: false
```

## コントローラーによる制約

- [[MisskeyController]]対応は未実装
- [[MeisskeyController]]対応は未実装

## アンダースコア名

`itunes_image`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/itunes/country|iTunesの設定項目#itunescountry]]
- [[/itunes/lang|iTunesの設定項目#ituneslang]]
