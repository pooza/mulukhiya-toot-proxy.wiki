## 対象とする投稿
- 本文中にYouTube Musicの楽曲URLがある投稿。
- 現状は楽曲のみ対象。通常動画は対象に含まない。
  - 通常動画に対しては、適切なプレビューカードが表示される為。
- [[コマンドトゥート]]は対象外。

## 機能
- サムネイルを添付。4サイズあるうち、大きなものから順に添付可能かを試す。
- YouTubeが返す画像を直接使うと妙な余白がつく為、トリミングを行なっている。

## 実験的機能

デフォルトでは無効。有効にするには、\[[設定ファイル]]に以下を記述。

```yaml
handler:
  you_tuge_image:
    disable: false
```

## コントローラーによる制約
- [[MisskeyController]]対応は未実装
- [[MeisskeyController]]対応は未実装

## アンダースコア名

`you_tube_image`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/google/api/key|YouTubeの設定項目|googleapikey]]
